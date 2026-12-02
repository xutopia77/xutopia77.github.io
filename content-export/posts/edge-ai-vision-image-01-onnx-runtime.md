---
title: "\U0001F4E6端侧图像 AI 系列（二）：ONNX 与 ONNX Runtime——为什么部署要换格式"
published: '2026-11-29'
description: ''
tags:
  - ai
category: ai
---
# ONNX 与 ONNX Runtime：为什么部署要换格式

> 在训练框架里跑得好好的模型，为什么一上用户机器就「水土不服」？本篇讲清楚部署环节的第一次换轨：PyTorch → ONNX → ONNX Runtime，以及顺路完成的「减脂手术」——FP16 / INT8 量化。

## 一、痛点：模型在实验室很好，出了实验室就翻车

假设你已经训练好（或拿到了一个预训练的）图像模型，现在要把它塞进一个本地桌面应用。最直觉的做法是：在用户电脑上装一个 Python，再 `pip install torch`，加载模型跑推理。

听起来可行，实际全是坑：

**1. PyTorch 运行时太重了。** 一个完整的 PyTorch CPU 环境（`torch` + 一堆依赖）装下来轻松超过 1.5GB；如果还要 GPU 推理，CUDA 相关库再添几个 GB。你的应用本体可能只有 20MB，却背着 1.5GB 的「行李」——用户第一次安装要下载多久？硬盘还剩多少空间？

**2. 部署环境强耦合。** 跑 PyTorch 模型意味着目标机器必须有完整 Python 环境、版本完全对齐的依赖（`torch 2.x` 与 `numpy` 的兼容性）、可能还有 CUDA/cuDNN。任何一环版本对不上都可能直接报错——典型的「在我机器上能跑」（works on my machine）问题。

**3. 训练框架的推理路径未经优化。** PyTorch 的看家本领是**动态图**（dynamic graph）和**自动求导**（autograd）——为了让研究者随时改网络结构、随时算梯度，它牺牲了不少推理性能。而推理根本用不上梯度，却还在为这些能力持续买单。

打个比方：**PyTorch 模型像一份「菜谱 + 实验笔记」，而部署需要的是「标准化预制菜 + 微波炉」**——用户家里不需要整个实验室。

解决思路分两步走：

1. 把模型从训练框架里「翻译」成一种**通用中间表示**——这就是 ONNX；
2. 用一个轻量、专为推理优化的引擎来执行它——这就是 ONNX Runtime。

## 二、ONNX 是什么：模型的「通用普通话」

**ONNX（Open Neural Network Exchange，开放神经网络交换格式）** 是一种开放的模型文件格式，由微软和 Facebook（现 Meta）于 2017 年联合推出。它把神经网络表达为一张**标准化的计算图**（computational graph）：

- **节点（Node）**：一个算子（Operator，简称 Op），比如卷积（Conv）、矩阵乘法（Gemm）、激活函数（Relu）；
- **边（Edge）**：张量（Tensor）的流动——上一个节点的输出，就是下一个节点的输入；
- **出入口**：整张图的输入（如图像张量）和输出（如 1000 维分类 logits）。

一个分类模型在 ONNX 眼里大致长这样：

```
输入 image: float32[1,3,224,224]
   │
   ▼
┌──────┐   ┌──────┐   ┌─────────┐
│ Conv │──→│ Relu │──→│ MaxPool │──→ ……（主干网络重复若干层）
└──────┘   └──────┘   └─────────┘
                                   │
                          ┌────────┐
                          │  Gemm  │───→ 输出 logits: float32[1,1000]
                          └────────┘    （1000 类得分）
```

（Gemm = General Matrix Multiplication，通用矩阵乘算子，通常对应全连接层。）

**算子标准化是 ONNX 的核心价值。** 不同框架对「卷积」的实现细节各不相同（参数命名、内存布局、默认值都有差异），但 ONNX 规定了一套与框架无关的标准算子集——任何框架只要能把自己的图翻译成这套标准算子，任何支持 ONNX 的引擎就都能执行。这就是「一次转换，处处运行」。

**opset 版本：算子集的「版本号」。** 算子集在持续演进，新版本会引入新算子、修订旧算子语义。**opset（operator set version）** 就是给这套算子集打的版本号：opset 13 和 opset 17 的模型，可用算子与语义不完全一样。转换与推理要遵守一条铁律：**引擎支持的 opset ≥ 模型声明的 opset**。它是本篇「常见坑」里的常客。

一个 `.onnx` 文件本质上是 protobuf 序列化的计算图：图结构（节点连接关系）+ 算子参数（权重张量直接存在文件里）+ 输入输出定义（名字、shape、dtype）。**它不依赖 Python，也不依赖 PyTorch**——这正是它能被 C++/Go/C# 引擎直接加载的根本原因。

## 三、torch.onnx.export：一行代码完成「换轨」

从 PyTorch 导出 ONNX，核心 API 只有一个：`torch.onnx.export`。完整示例如下：

```python
import torch
import torchvision.models as models

# 1. 准备一个预训练模型（以 MobileNetV3-Small 为例）
model = models.mobilenet_v3_small(weights="DEFAULT")

# 2. 切换到推理模式 —— 关键！
model.eval()

# 3. 构造 dummy input（示例输入，shape 即导出模型的输入 shape）
dummy = torch.randn(1, 3, 224, 224)

# 4. 导出
torch.onnx.export(
    model,
    dummy,
    "mobilenetv3.onnx",
    opset_version=17,     # 算子集版本
    half=True,            # 权重转 FP16，体积减半
    input_names=["image"],
    output_names=["logits"],
)
```

逐个拆解关键点：

**① `model.eval()`——必须调用，否则结果会随机。** 模型里有两类「训练/推理行为不同」的层：Dropout（训练时随机丢弃神经元，推理时不丢）和 BatchNorm（训练时用当前 batch 的统计量，推理时用全局滑动平均）。`eval()` 负责把它们切到推理行为。忘了这步，导出的模型每次推理输出都不一样——Dropout 还在随机丢神经元，这是新手第一大坑。

**② dummy input——用「假输入」描出计算轨迹。** PyTorch 是动态图框架，计算图只有在真实跑一遍数据时才构建出来。`export` 的原理就是：把 dummy 喂给模型，一边跑一边记录经过的算子序列，把动态图「描」成静态图。由此推出两个推论：

- dummy 的 shape 决定了导出模型的输入 shape。`randn(1, 3, 224, 224)` 意味着导出模型只接受 batch=1、224×224 的输入（想支持动态维度见后文「常见坑」）；
- 只需要随机数——导出只关心计算路径，不关心数值，所以不必准备真实图片。

**③ `opset_version=17`——指定算子集版本。** 模型里每个算子都按对应 opset 的语义写入文件。版本太低，新算子可能表达不了；版本太高，旧引擎可能不认识。17 是目前兼容性较好的选择。

**④ `half=True`——权重转 FP16。** 导出时把权重从 FP32（32 位浮点）转成 FP16（16 位浮点），体积直接减半，精度损失在绝大多数视觉任务里可以忽略。原理见下一节。

**⑤ `input_names` / `output_names`——给图的出入口起名。** 推理引擎按名字喂数据、按名字取结果。名字也可以事后用 `session.get_inputs()[0].name` 查询，但起个可读的名字对调试友好得多。

## 四、量化：FP32 → FP16 → INT8 的「减脂手术」

### 1. 浮点数是怎么存数字的

计算机里的浮点数由三段二进制拼成：**符号位**（正负）、**指数位**（决定数量级）、**尾数位**（决定精度）：

| 类型 | 总位数 | 符号 | 指数 | 尾数 | 每参数字节数 |
|---|---|---|---|---|---|
| FP32（单精度） | 32 | 1 | 8 | 23 | 4 字节 |
| FP16（半精度） | 16 | 1 | 5 | 10 | 2 字节 |
| INT8（8 位整数） | 8 | — | — | — | 1 字节 |

**体积减半的数学原因非常直白**：模型的参数量是固定的（比如 1 亿个参数），每个参数占的字节数从 4 字节降到 2 字节，总体积自然从 400MB 降到 200MB。FP16 不是压缩算法，只是「每个数字少存一半的位」。

### 2. 为什么 FP16 精度几乎无损

FP16 相比 FP32 砍掉的是**动态范围**（dynamic range，能表示的数值上下限）和精度位数。但神经网络权重的分布有个特点：绝大多数权重挤在 0 附近的小区间里（比如 ±0.1），离 0 很远的权重极少。FP16 的表示范围虽然小了，但 0 附近的小数依然表达得足够准。所以权重换成 FP16，模型行为几乎不变——这就是 **FP16 量化成为部署首选**的原因。

### 3. INT8：把浮点「压」成整数

INT8 更激进：只用 256 个整数（-128 ~ 127）表示浮点数。做法是先统计一组校准数据（calibration data）中数值的最小/最大值，然后做线性映射：

```
量化（quantize）:     q = round(x / scale) + zero_point
反量化（dequantize）:  x ≈ scale × (q - zero_point)

其中 scale = (x_max - x_min) / 255
zero_point 是「浮点 0 对应的整数偏移」
```

类比：把一条连续数轴「刻度化」——原本无限密的刻度，现在只剩 256 格，格与格之间的数四舍五入到最近的格。信息有损，但神经网络普遍有「容错性」，精度损失通常在 1% 以内。注意是**通常**而非绝对，所以 INT8 必须拿自己的任务实测验证。

### 4. 体积对比实例

同一批模型，PyTorch FP32 → ONNX FP16 的实测体积：

| 模型 | PyTorch（FP32） | ONNX（FP16） | 缩减 |
|---|---|---|---|
| MobileCLIP-S2 | 64MB | 32MB | 50% |
| SigLIP-B/16 | 560MB | 280MB | 50% |
| YOLOv8n-face | 12MB | 6MB | 50% |
| PaddleOCRv3 | 50MB | 25MB | 50% |

规律一目了然：**量化是「免费」的体积减半**——不改结构、不砍功能，只换数字表示。INT8 还能再砍一半（32MB → 16MB 级别），但需要逐模型评估精度，适合对体积极度敏感的场景。

## 五、ONNX Runtime：让模型跑起来的引擎

**ONNX Runtime（ORT）** 是微软开源的跨平台推理引擎：一个针对 ONNX 计算图高度优化的 C++ 内核，外面套了 Python / C# / Java / C / Go 等多语言绑定。它只做推理（不需要 autograd），所以运行时只有几十 MB，还能按硬件自动选择执行后端（CPU / CUDA / DirectML 等，称为 Execution Provider）。

### 1. Python 完整推理示例

以 ImageNet 分类为例，走完「加载 → 预处理 → 推理 → 后处理」四步：

```python
import numpy as np
import onnxruntime as ort
from PIL import Image

# ──────────────────────────────────────────────────────────
# 第 1 步：加载 session —— 全局只做一次，之后终身复用
# ──────────────────────────────────────────────────────────
session = ort.InferenceSession(
    "mobilenetv3.onnx",
    providers=["CPUExecutionProvider"],   # GPU 场景换 "CUDAExecutionProvider"
)
input_name = session.get_inputs()[0].name     # 导出时起的 "image"
input_shape = session.get_inputs()[0].shape   # 例如 [1, 3, 224, 224]

# ──────────────────────────────────────────────────────────
# 第 2 步：预处理 —— 参数必须与训练时完全一致！
# ──────────────────────────────────────────────────────────
IMAGENET_MEAN = np.array([0.485, 0.456, 0.406], dtype=np.float32)
IMAGENET_STD  = np.array([0.229, 0.224, 0.225], dtype=np.float32)

def preprocess(path: str) -> np.ndarray:
    img = Image.open(path).convert("RGB")
    img = img.resize((224, 224))                      # ① 尺寸对齐模型输入
    arr = np.asarray(img, dtype=np.float32) / 255.0   # ② 像素归一化到 [0,1]
    arr = (arr - IMAGENET_MEAN) / IMAGENET_STD        # ③ 减均值、除方差
    arr = arr.transpose(2, 0, 1)                      # ④ HWC → CHW
    return arr[np.newaxis, ...]                       # ⑤ 增加 batch 维 → [1,3,224,224]

blob = preprocess("cat.jpg")

# ──────────────────────────────────────────────────────────
# 第 3 步：推理 —— 按名字喂数据，返回输出列表
# ──────────────────────────────────────────────────────────
logits = session.run(None, {input_name: blob})[0]     # 输出 [1, 1000]

# ──────────────────────────────────────────────────────────
# 第 4 步：后处理 —— 取 Top-K
# ──────────────────────────────────────────────────────────
def softmax(x):
    e = np.exp(x - x.max())          # 减去最大值防止指数溢出（数值稳定技巧）
    return e / e.sum()

probs = softmax(logits)
top5 = np.argsort(probs)[::-1][:5]   # 概率最大的 5 个类别下标
for idx in top5:
    print(f"{IMAGENET_LABELS[idx]}: {probs[idx]:.2%}")
```

几个值得注意的细节：

- **session 是「重资产」**：加载模型要做图解析、内存分配、图优化（算子融合等），耗时数百毫秒到数秒；而 `session.run()` 是轻操作，毫秒级。千万不要每张图新建 session。
- **预处理五件套**（resize → /255 → 减均值除方差 → HWC 转 CHW → 加 batch 维）是视觉模型的通用套路，不同模型的差别只在输入尺寸和 mean/std 的数值。
- `session.run(None, {...})` 第一个参数 `None` 表示取全部输出；只要某个输出就传名字列表。

### 2. 其他语言：API 形状完全一致

ONNX Runtime 的多语言绑定刻意保持了**「加载 session → 构造输入张量 → run → 读输出」**的一致形状，换语言只是换语法：

```go
// Go（github.com/yalue/onnxruntime_go）
session, _ := onnxruntime.NewSession("mobilenetv3.onnx", inputMeta, outputMeta)
output, _ := session.Run([]onnxruntime.Value{inputTensor})   // 喂张量 → 取张量
```

```csharp
// C#（NuGet 包 Microsoft.ML.OnnxRuntime）
using var session = new InferenceSession("mobilenetv3.onnx");
var results = session.Run(new[]
    { NamedOnnxValue.CreateFromTensor("image", tensor) });
```

这意味着：**核心推理逻辑一旦在 Python 里调通，迁到 Go/C# 只是「翻译」工作，没有算法层面的风险。** 这也是后续工程化篇「Go 主程序 + Python AI 包」架构可行的技术基础之一。

## 六、常见坑：三个高频翻车点

### 坑 1：动态 shape 被固定住了

**现象**：导出的模型只接受 224×224 或 batch=1 的输入，换尺寸直接报错。

**原因**：dummy input 的 shape 就是导出模型的输入 shape——PyTorch 描图时只见过这一种形状。

**解决**：导出时用 `dynamic_axes` 显式声明哪些维度是动态的：

```python
torch.onnx.export(
    model, dummy, "model.onnx",
    opset_version=17,
    dynamic_axes={                 # 声明动态维度
        "image":  {0: "batch", 2: "height", 3: "width"},
        "logits": {0: "batch"},
    },
)
```

**但注意取舍**：固定 shape 让引擎做更激进的内存规划和图优化，推理更快。输入尺寸固定的模型（大多数视觉模型如此）建议保持固定 shape，只在确实需要变长/变 batch 时才开动态轴。

### 坑 2：预处理归一化参数与训练不一致

**现象**：模型能跑、不报错，但精度莫名下降——分类全歪、CLIP 检索质量差，很难排查。

**原因**：每个模型的 mean/std 是训练时确定的，不同模型家族数值不同。比如 ImageNet 系模型用 `mean=[0.485, 0.456, 0.406]`，CLIP 系用 `mean=[0.481, 0.457, 0.408]`——肉眼几乎看不出差别，结果却会漂移。此外还有「减均值除方差」vs「缩放到 [-1,1]」、RGB vs BGR 通道顺序等差异。

**解决**：**以训练代码（或模型官方文档）的预处理为准，一字不差地复刻**。推荐在导出模型的同时，把预处理参数写进 README 或代码注释，让「模型文件 + 预处理参数」始终成对出现。

### 坑 3：opset 不兼容报错

**现象**：导出成功，加载时炸出 `Unsupported operator` 或 `onnxruntime ... opset X is not supported`。

**原因**：模型声明的 opset 超出了引擎支持范围（引擎太旧），或导出时 opset 太低、某些算子降级失败。

**解决**（按优先级）：

1. 升级 `onnxruntime` 到最新版（支持 opset 范围最宽）；
2. 把 `opset_version` 降到引擎支持的版本重新导出；
3. 仍不行再用 `onnx` 包的版本转换工具升降算子集（较少用）。

**经验法则**：导出和推理两端的 opset 对齐，是避免此类报错最省心的方式。

## 七、小结

- **PyTorch 是训练框架，不是部署工具**：运行时 1.5GB+、环境强耦合、推理路径未经优化，三个痛点决定了部署必须换格式。
- **ONNX = 标准化计算图**：节点是算子、边是张量，opset 是算子集版本号；一次导出，任何引擎可用。
- **`torch.onnx.export` 五要素**：`model.eval()`（关闭 Dropout/BatchNorm 的训练行为）、dummy input（描轨迹 + 定 shape）、`opset_version`（算子集版本）、`half=True`（FP16 体积减半）、输入输出命名。
- **量化是免费的减脂手术**：FP32 → FP16 体积减半、精度几乎无损（部署首选）；INT8 再减半但需逐模型验证精度。
- **ONNX Runtime 四步走**：加载 session（一次复用）→ 预处理（与训练严格一致）→ `run()` → 后处理（Top-K）；多语言绑定 API 形状一致，迁移只是翻译。
- **三大坑**：动态 shape 要么固定要么声明 `dynamic_axes`；预处理参数必须与训练一致；opset 版本两端对齐。

下一篇，我们用这套流水线跑起真正的视觉任务：图像分类、目标检测、人脸识别与 OCR。
