---
title: "\U0001F5FA️端侧图像 AI 系列（一）：总览——从模型到本地应用的完整地图"
published: '2026-11-29'
description: ''
tags:
  - ai
category: ai
---
# 端侧图像 AI 系列：总览

> 本系列从 AI 相册项目中提炼而来，与具体项目解耦，系统讲解**如何把深度学习模型塞进一个本地桌面应用，让它离线、快速、体积可控地跑起来**。

## 系列目录

| 篇                                                           | 主题                                     | 一句话概括        |
| ----------------------------------------------------------- | -------------------------------------- | ------------ |
| [总览（本文）](/blog/edge-ai-vision-image-index)                               | 全景地图                                   | 四个角色、一条流水线   |
| [02 · ONNX 与推理引擎](/blog/edge-ai-vision-image-01-onnx-runtime)            | PyTorch → ONNX → ONNX Runtime          | 为什么部署要换格式    |
| [03 · 图像分类与目标检测](/blog/edge-ai-vision-image-02-classification-detection) | ImageNet / MobileNet / ResNet / YOLOv8 | 「是什么」与「在哪里」  |
| [04 · 人脸识别与 OCR](/blog/edge-ai-vision-image-03-face-ocr)                 | InsightFace / ArcFace / PaddleOCR      | 「这是谁」与「写了什么」 |
| [05 · CLIP 与向量检索](/blog/edge-ai-vision-image-04-clip-vector-search)      | CLIP / embedding / FAISS / sqlite-vss  | 用自然语言搜图的原理   |
| [06 · 工程化落地](/blog/edge-ai-vision-image-05-engineering-deploy)           | 量化 / PyInstaller / 可选 AI 包             | 从「能跑」到「能分发」  |

## 一、全景图：一条工业流水线

```
训练阶段（Python 实验室）          部署阶段（本地应用）
┌──────────────┐   转换   ┌──────────┐   推理   ┌──────────────┐
│  PyTorch     │ ──────→ │  ONNX    │ ──────→ │ ONNX Runtime │
│  (训练框架)   │  export  │ (中间表示) │ session  │ (推理引擎)    │
└──────────────┘          └──────────┘          └──────┬───────┘
                                                        │ 打包
                                                 ┌──────┴───────┐
                                                 │ PyInstaller  │
                                                 │ (可分发软件)  │
                                                 └──────────────┘
```

四个角色各司其职：

| 角色 | 定位 | 关键词 |
|---|---|---|
| **PyTorch** | 训练框架，实验室里的主角 | 动态图、autograd、研究者生态 |
| **ONNX** | 模型交换格式，通用中间表示 | 计算图、算子标准化、跨框架 |
| **ONNX Runtime** | 推理引擎，生产环境跑模型 | 跨平台、CPU/GPU、多语言绑定 |
| **PyInstaller** | Python 程序打包工具 | 单 exe、免安装 Python 环境 |

## 二、ONNX：为什么部署要换格式

**ONNX（Open Neural Network Exchange）** 是一种开放的模型文件格式，把神经网络表达为标准化的计算图（节点=算子，边=张量流动）。

**为什么 PyTorch 模型不能直接用？**

| 问题 | 说明 |
|---|---|
| 体积 | PyTorch 运行时本身 1.5GB+，依赖复杂 |
| 耦合 | 要求部署环境装完整 Python + PyTorch |
| 速度 | 训练框架的推理路径未经优化 |

**转换一行代码**：

```python
import torch
model.eval()  # 切换推理模式
dummy = torch.randn(1, 3, 224, 224)  # 示例输入
torch.onnx.export(model, dummy, "model.onnx",
                  opset_version=17,
                  half=True)  # FP16 体积减半
```

**转换收益实例**（同一模型两种格式的体积对比）：

| 模型 | PyTorch 格式 | ONNX FP16 |
|---|---|---|
| MobileCLIP-S2 | 64MB | 32MB |
| SigLIP-B/16 | 560MB | 280MB |
| YOLOv8n-face | 12MB | 6MB |
| PaddleOCRv3 | 50MB | 25MB |

**ONNX Runtime 推理的最小流程**：加载 session（一次）→ 预处理输入（resize 到模型要求尺寸、归一化）→ `session.run()` → 后处理（如取 Top-K）。各语言（Python/Go/C#/C++）API 形状一致，只是绑定不同。

## 三、视觉四大基础任务与代表模型

### 1. 图像分类（Classification）——「这张图是什么」

**ImageNet** 是分类领域的基石：1000 类、130 万张图的数据集，ILSVRC 竞赛催生了现代 CNN 的进化史。预训练模型默认输出 ImageNet 1000 类标签（如 `golden_retriever`），实际应用需要一层**标签映射**（英文类名 → 用户友好标签）。

主流模型三角权衡（精度 ↔ 速度 ↔ 体积）：

| 模型                  | 大小     | 精度  | 速度  | 适用       |
| ------------------- | ------ | --- | --- | -------- |
| **MobileNetV3**     | ~15MB  | 中   | 快   | 轻量部署、移动端 |
| **EfficientNet-B0** | ~20MB  | 高   | 中   | 平衡之选     |
| **ResNet50**        | ~100MB | 高   | 慢   | 精度优先、服务器 |

> 记忆锚点：MobileNet 用深度可分离卷积省算力；EfficientNet 用复合缩放（深度/宽度/分辨率一起缩）找甜点；ResNet 用残差连接解决深层网络退化，是「精度基准线」。

### 2. 目标检测（Detection）——「哪里有什么」

分类只回答「是什么」，检测还要回答「在哪里」：输出边界框 + 类别 + 置信度。

**YOLO 系列**（You Only Look Once）是单阶段检测的代名词——一次前向传播同时出框和类别，速度远超两阶段方案（Faster R-CNN）。**YOLOv8** 按 n/s/m/l/x 五档规模递增（n=nano 约 6MB），另有变体 `yolov8n-face` 专做人脸检测。轻量场景选 nano 档即可。

### 3. 人脸识别（Face Recognition）——「这是谁」

典型流水线是**两段式**：

```
人脸检测（找出框）          人脸识别（认出人）
┌─────────────┐          ┌──────────────────┐
│ RetinaFace / │  crop   │ InsightFace      │
│ YOLOv8-face  │ ──────→ │ ArcFace 特征提取  │
└─────────────┘          │ → 512 维向量      │
                          └────────┬─────────┘
                                   │ 余弦相似度
                          ┌────────┴─────────┐
                          │ 相似度 > 阈值 = 同一人 │
                          │ → 聚类分组成"人物相册" │
                          └──────────────────┘
```

- **ArcFace** 是识别阶段的损失函数创新（Additive Angular Margin），把「区分不同人」变成角度间隔问题，是工业界事实标准
- **InsightFace** 是实现 ArcFace 等算法的开源工具箱，提供预训练模型
- 识别的本质：把每张人脸映射成 512 维特征向量，**同人的向量距离近、不同人的远**——这正是「度量学习」思想

### 4. OCR 文字识别——「图里写了什么」

两阶段架构：先检测文字区域（DBNet），再逐区域识别文字（CRNN/SVTR）。**PaddleOCR**（百度开源）是该领域最流行的落地方案，PP-OCRv3 版本模型仅 ~25MB（ONNX FP16），支持 80+ 语言，中文效果好。

## 四、多模态：CLIP 与语义搜索

**CLIP（Contrastive Language-Image Pre-training）** 是图文跨模态的里程碑：用 4 亿图文对对比学习训练，把**图像和文本编码到同一个向量空间**。

```
        图像 ──→ 图像编码器 ──→ 512维向量 ─┐
                                          ├── 余弦相似度 = 匹配度
   "海边日落" ──→ 文本编码器 ──→ 512维向量 ─┘
```

这个「同空间」性质直接解锁了**自然语言搜图**：把查询文本编码成向量，与所有图片向量算相似度，Top-K 即结果——不需要任何标签！这是它与分类模型（只能输出固定类别）的本质区别。

**CLIP 家族谱系**：

| 模型 | 定位 |
|---|---|
| CLIP (OpenAI) | 原版，ViT-B/16 等规格 |
| SigLIP | Google 改进（sigmoid 替代 softmax），精度更高 |
| MobileCLIP | 苹果轻量化，S2 版本仅 32MB（ONNX FP16），端侧首选 |

**生成式多模态**（另一条路线）：BLIP、LLaVA 这类模型能**生成**图片的文字描述（captioning），代价是模型大、速度慢，适合离线批处理而非实时交互。

## 五、向量存储与检索（Vector Search）

图像/文本编码后的向量（embedding）需要存起来、查相似。三种方案按规模选择：

| 方案 | 规模 | 特点 |
|---|---|---|
| **暴力扫描** | < 1 万条 | 全量余弦相似度，Go/Python 十行代码，够用 |
| **sqlite-vss** | 1 万 ~ 100 万 | SQLite 扩展，SQL 直接查向量，与业务数据同库 |
| **FAISS** | > 100 万 | Meta 出品，索引算法丰富（IVF/HNSW），独立 C++ 库 |

**工程启示**：向量检索不一定需要专门引擎。小规模场景，「全部装进内存 + numpy/手写余弦」往往是最优解——先暴力后索引，避免过早优化。

```sql
-- sqlite-vss：向量直接作为 SQL 一等公民
SELECT id FROM photos
WHERE vss_photos.embedding MATCH :query_embedding
  AND k = 10;  -- Top-10 相似
```

## 六、工程化：从「能跑」到「能分发」

本地 AI 应用的四道工程关卡：

**1. 体积控制**
- FP16 量化：体积减半，精度几乎无损（首选）
- INT8 量化：再减半，精度损失需评估
- 模型分级：基础包（轻量模型）/ 完整包（高精度模型）让用户按需安装

**2. 推理与训练解耦**
- 应用只依赖 ONNX Runtime（几十 MB），绝不打包 PyTorch（1.5GB+）
- AI 服务作为可选插件，与主程序进程解耦（或独立 Python 子进程）

**3. Python 打包：PyInstaller**
- 把 Python 解释器 + 依赖 + 代码打成一个独立可执行文件/目录
- AI 服务的常见架构：Go 主程序 ↔ 子进程/HTTP ↔ PyInstaller 打包的 Python 推理服务

**4. 异步任务设计**
- 模型启动时加载一次（session 复用），推理跑在后台任务队列
- 批量推理 + 进度上报，别阻塞 UI

## 七、知识地图（一张表总览）

| 知识点 | 解决什么问题 | 代表技术 |
|---|---|---|
| 训练框架 | 模型怎么来 | PyTorch |
| 模型交换格式 | 训练→部署的桥梁 | ONNX |
| 推理引擎 | 本地高效跑模型 | ONNX Runtime |
| 图像分类 | 这是什么 | MobileNetV3 / EfficientNet / ResNet（ImageNet） |
| 目标检测 | 在哪里、是什么 | YOLOv8 |
| 人脸识别 | 这是谁 | InsightFace / ArcFace |
| OCR | 图里写的什么字 | PaddleOCR |
| 图文对齐 | 用自然语言搜图 | CLIP / SigLIP / MobileCLIP |
| 图像描述 | 生成图片的描述 | BLIP / LLaVA |
| 向量检索 | 相似度搜索 | 余弦相似度 / sqlite-vss / FAISS |
| 打包分发 | 变成可安装软件 | PyInstaller / 量化 / 分级包 |

## 学习路径建议

1. **先跑通分类**：拿 MobileNetV3 的 ONNX 模型 + onnxruntime（Python），10 行代码对一张图分类——建立「预处理→推理→后处理」的肌肉记忆
2. **理解向量**：用 CLIP 把两张图和一个文本都编码成向量，手算余弦相似度——理解「一切皆向量」
3. **进阶任务**：按需深入 YOLO（检测）/ InsightFace（人脸）/ PaddleOCR（文字）的流水线细节
4. **工程收尾**：FP16 转换 + PyInstaller 打包 + 任务队列，做出能分发的东西
