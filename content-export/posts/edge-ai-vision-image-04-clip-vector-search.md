---
title: "\U0001F50D端侧图像 AI 系列（五）：CLIP 与向量检索——用自然语言搜图的原理"
published: '2026-11-29'
description: ''
tags:
  - ai
category: ai
---
# 端侧图像 AI 系列（五）：CLIP 与向量检索——用自然语言搜图的原理

> 前几篇里，模型学会了回答「这是什么」（分类）、「在哪里」（检测）、「这是谁」（人脸）、「写了什么」（OCR）。但相册应用里用户最真实的诉求往往是一句话：**「找去年在海边拍的日落照片」**。这一篇讲清楚这句话背后的两块基石：**CLIP**（把图和话翻译进同一个向量空间）与**向量检索**（在海量向量里找出最相似的几条）。

## 一、痛点：传统标签搜图为什么做不到

想象你在做一个本地相册应用，用户输入查询：

> 「找去年在海边拍的日落」

### 1.1 传统方案的三种挣扎

**方案 A：文件夹 / 文件名。** 依赖用户自己建相册、改文件名。现实是用户从来不整理——这正是我们做 AI 相册的原因。

**方案 B：分类标签。** 前几篇的套路：MobileNet 给每张图打标签（`beach` / `sunset`），用户点标签筛选。问题在于：

| 缺陷 | 例子 |
|---|---|
| 标签是封闭集合 | 打了「海滩」就搜不到「海边」「seaside」这些同义说法 |
| 无法表达组合 | 「海边 **+** 日落 **+** 黄昏」需要多标签 AND，组合数爆炸 |
| 无法表达程度与修辞 | 「夕阳西下」「暮色四合」语义相近，标签却各不相同 |
| 无法表达关系 | 「两个人拥抱」「狗追飞盘」——标签体系只擅长名词，不擅长场景 |

**方案 C：堆更多标签。** 请标注团队给每张图写 50 个标签？成本爆炸，而且永远覆盖不全人类会想到的说法。

### 1.2 根因：图和话不在同一个空间里

分类模型的世界里，图像被压成一堆**离散类别**；文本则属于另一套系统（关键词匹配）。两者之间没有任何可计算的桥梁——「海边」这个词和某张海滩照片，在数学上毫无关系。

语义搜图（Semantic Search）的思路则完全不同：**把图像和文本都翻译成同一种语言（向量），然后比距离。** 说「海边日落」时，这句话被翻译成一个向量，它天然就落在所有海滩日落照片的附近。

```
        图像 ──→ 图像编码器 ──→ 512维向量 ─┐
                                          ├── 余弦相似度 = 匹配度
   "海边日落" ──→ 文本编码器 ──→ 512维向量 ─┘

  同一个向量空间 → 直接比距离 → 不需要任何标签
```

实现这套魔法的就是 **CLIP**。

## 二、CLIP 原理深讲

**CLIP（Contrastive Language-Image Pre-training，对比式语言-图像预训练）** 是 OpenAI 在 2021 年发布的图文跨模态模型，也是「自然语言搜图」从论文走进产品的起点。

### 2.1 对比学习：4 亿图文对的「连连看」

CLIP 的训练数据不是人工标注的类别，而是从互联网收集的 **4 亿对图文**（WIT-400M）——图片配上它周围的文字（网页标题、alt 描述等）。

训练玩法像连连看：

1. 取一批（batch）配好对的图文，把 N 张图和 N 句话全部打乱
2. 让模型判断「哪张图配哪句话」
3. 配对了 → 奖励；配错了 → 惩罚

这种「靠配对关系自学」的范式叫**对比学习（Contrastive Learning）**。它的精妙之处：**监督信号来自数据本身**（图和文天然成对），不需要人工标注一个类别——所以模型学到的「分类体系」就是整个人类语言，而不是某个固定标签集。

### 2.2 双塔结构：两个编码器，一种语言

CLIP 采用**双塔结构（Two-Tower / Dual Encoder）**：两座独立的塔，把两种模态翻译成同一种语言。

```
                    ┌──────────────┐
  图片 beach.jpg ──→│ 图像编码器     │──→ 图像向量 I（512 维）
                    │ Image Encoder │
                    └──────────────┘
                                                  ┌────────────────┐
                                                  │ 余弦相似度       │
                                                  │ （同一向量空间） │ = 匹配分
                    ┌──────────────┐              └────────────────┘
  文本 "海边日落" ──→│ 文本编码器     │──→ 文本向量 T（512 维）
                    │ Text Encoder │
                    └──────────────┘

  关键：I 与 T 落在同一个 512 维空间，可以直接比距离
```

- **图像编码器**：可以是 ViT 或 ResNet（原版两种都有，ViT-B/16 是常用规格）
- **文本编码器**：一个 Transformer，把一句话压成 512 维向量
- 两塔各自独立推理，输出**同维度**的向量——这是「能比距离」的前提

双塔还有个部署上的大优势：**图像侧和文本侧可以分开跑**。图片的向量可以提前离线编码好存起来，用户查询时只需要跑一次轻量的文本编码 + 一场相似度计算——这正是端侧实时交互能成立的原因。

### 2.3 InfoNCE 损失：一场 N 选 1 的考试

训练的目标函数是 **InfoNCE**（Info Noise Contrastive Estimation，信息噪声对比估计）。名字唬人，本质是一场 N 选 1 的考试：

对 batch 里的每张图来说，「N 句话里哪句才是它的描述」就是一道 N 选 1 的分类题。损失函数写作：

```
Loss = -log( exp(sim(I, T正确) / τ) / Σⱼ exp(sim(I, Tⱼ) / τ) )
              ─────────────          ─────────────────────
                  分子：正确配对的相似度        分母：它和所有 N 句话的相似度总和
```

用通俗的话拆解：

- **最大化正确答案的占比**：正确配对的相似度在「全部 N 个相似度」里占的比重越大，损失越小
- **τ（temperature，温度系数）**：除在相似度上的一个小系数（原版约 0.07，且可学习）。温度越低，分布越尖锐——模型会被逼着把错误配对压得更狠
- **双向考试**：不仅「图找文」算一遍，「文找图」也要算一遍，两个方向的损失取平均

看一个 batch 里实际发生的事：

```
一个训练 batch（N = 4）：图像 [狗] [日落] [城市] [猫] × 文本「两只狗在草地上」「海边日落」「城市夜景」「一只猫在睡觉」，训练时计算全部 N×N 余弦相似度：

              T狗      T日落     T城市     T猫
        狗   ▓0.9░     0.02      0.01     0.03
        日落  0.01    ▓0.9░     0.02     0.01
        城市  0.02     0.01     ▓0.9░     0.02
        猫    0.03     0.01      0.02    ▓0.9░

        对角线 = 正确配对 → 相似度拉高
        其余   = 错误配对 → 相似度压低
```

训练数万步之后，模型就「悟」了：要让对角线赢，必须把语义真正对应的图文放到向量空间里相近的位置。于是**语义对齐**就这样从 4 亿道连连看里涌现出来。

## 三、为什么 CLIP 能零标签搜图

把 CLIP 和前几篇的分类模型放在一起，本质区别一目了然：

| | 分类模型（MobileNet 等） | CLIP |
|---|---|---|
| 类别 | 训练时固定（如 ImageNet 1000 类） | **开放**，任意自然语言 |
| 输出 | 1000 维概率分布 | 512 维语义向量 |
| 新增类别 | 需要重新收集数据、重新训练 | **改一下查询文本即可** |
| 「海边 + 日落」组合查询 | 做不到 | 天然支持 |
| 搜索 | 不支持 | **本质就是搜索** |

数学上讲：分类模型是 `f(图像) → P(固定 1000 类)`，输出的每一维都被训练时的人工标签定义死了；CLIP 是 `f(图像) → 向量 ∈ ℝ⁵¹²`，这个向量没有被任何固定类别绑架——**「类别」由查询文本即时定义**。

这带来一个隐藏彩蛋——**零样本分类（Zero-shot Classification）**：不训练任何参数，把候选类别写成句子，就能做分类：

```python
# 零样本分类：CLIP 的隐藏彩蛋
labels = ["a photo of a beach", "a photo of a city", "a photo of food"]
image_vec = encode_image("photo.jpg")
label_vecs = encode_text(labels)          # (3, 512)
sims = cosine_similarity(image_vec, label_vecs)
print(labels[np.argmax(sims)])            # 直接输出分类结果
```

搜图是同一件事的逆用：拿「一句话」当查询，所有图片当候选。**分类和检索，在 CLIP 这里是同一种运算——算距离。**

## 四、CLIP 家族：原版、SigLIP 与 MobileCLIP

### 4.1 SigLIP：sigmoid 替代 softmax 的改进

**SigLIP（Sigmoid Loss for Language-Image Pre-training）** 是 Google 对 CLIP 训练目标的改进版，核心一招：用 **sigmoid 替代 softmax**。

- CLIP 的 InfoNCE 要求对整个 batch 做全局归一化（softmax），batch 必须极大（原版 32768）才效果好
- SigLIP 改成对每一对图文**独立判断「是否匹配」**（sigmoid），不再需要全局归一化
- 收益：小 batch 也能训好、训练更省显存，且同尺寸下精度普遍更高

对端侧开发者来说，SigLIP 的意义是「同体积精度更高」：模型可以直接拿预训练 ONNX 用，训练技巧不需要复现，但选型时值得优先考虑。

### 4.2 MobileCLIP：苹果的端侧轻量化版本

**MobileCLIP** 是苹果 2024 年发布的轻量化 CLIP 家族（S0 / S1 / S2 / B 四档），通过轻量网络设计与「多模态强化训练」（用大模型当老师蒸馏 + 数据增强）做到小而准。

| 模型 | 作者 | ONNX FP16 体积 | 精度水平 | 适用场景 |
|---|---|---|---|---|
| CLIP ViT-B/16 | OpenAI | ~170MB | 基准 | 研究、服务端 |
| SigLIP-B/16 | Google | ~280MB | 同尺寸更高 | 精度优先、服务器 |
| **MobileCLIP-S2** | 苹果 | **~32MB** | 接近 CLIP-B/16 量级 | **端侧首选** |

MobileCLIP-S2 的 32MB 是什么概念：不到 SigLIP-B/16 的 1/8，却保住了可用的语义检索精度——个人相册场景（万级图库、CPU 推理）的最优解。

### 4.3 选型建议

- **端侧 / 本地应用**：MobileCLIP-S2（体积、速度、精度的甜点）；**服务端精度优先**：SigLIP-B/16 或更大规格
- **中文场景**：上述模型以英文语料为主，可换 Chinese-CLIP（阿里开源）等中文图文模型，原理完全一致

## 五、另一条路线：生成式多模态（BLIP / LLaVA）

CLIP 是「判别式」路线——输出一个向量，回答「像不像」。多模态还有另一条「生成式」路线——**直接生成文字**：

- **BLIP**（Salesforce）：能同时做图文理解与**图像描述生成（Image Captioning）**，输入一张图，输出「A dog running on the beach at sunset」这样的完整句子；BLIP-2 进一步接上大语言模型
- **LLaVA**：视觉指令微调路线，图像经投影层送入 LLM，可对图片做多轮对话问答（「这张照片里几个人？」「他们在做什么？」）

### 判别式 vs 生成式

| | CLIP（判别式） | BLIP / LLaVA（生成式） |
|---|---|---|
| 输出 | 一个向量（512 维） | 一段自然语言 |
| 单张耗时 | 毫秒级 | 秒级起 |
| 模型体积 | 32 ~ 300MB | GB 级 |
| 擅长 | 检索、相似度、零样本分类 | 描述、问答、对话 |
| 交互形态 | **实时**（输入即查） | **离线批处理**（后台慢慢跑） |

两者不是替代而是互补：一个常见组合是**离线阶段用 BLIP 给每张图生成一句描述存下来**——描述既可直接展示，又能再编码成向量参与检索；**交互阶段用 CLIP 做毫秒级响应**。端侧内存和算力有限时，CLIP 这条判别式路线永远是第一优先级。

## 六、embedding：把一切放进同一张语义地图

前面反复出现「向量」，现在正式讲清这个概念。

### 6.1 什么是向量表示

**embedding（嵌入 / 向量化）**：把一个东西——一张图、一句话、一个人脸、一件商品——映射成一串浮点数组成的向量，并且满足一条黄金性质：

> **语义相近的东西，在向量空间里距离近。**

类比：把所有照片钉在一张巨大的语义地图上——猫的照片自动聚在东北角，日落聚在西南角，「狗追飞盘」正好落在狗和飞盘之间。这张地图不是人画的，是模型从数据里学出来的。

### 6.2 维度的含义

MobileCLIP-S2 输出 512 维，即每个向量由 512 个坐标组成。可以理解为 512 个坐标轴，每根轴是模型学到的某个「语义因子」。

两点务实认知：

1. **单维度不可读**：第 137 维不代表「颜色」或「形状」这种人类概念，语义分散编码在整组数字里。别试图解释单个维度
2. **维度是表达力与成本的权衡**：维度越高表达越细，但存储、计算成本越高。512 维是端侧图文检索的常见甜点；人脸识别（上一篇的 ArcFace）同样输出 512 维

### 6.3 「一切皆向量」

 embedding 是现代 AI 的通用接口，值得把视野拉宽：

| 对象 | 向量化技术 | 用来做什么 |
|---|---|---|
| 单词 | word2vec / BERT | 语义搜索、翻译 |
| 人脸 | ArcFace（上一篇） | 人脸识别、聚类相册 |
| 图像 | CLIP / MobileCLIP | 自然语言搜图 |
| 文章 / 商品 | 各类文本 embedding | 推荐、去重 |
| 代码片段 | code embedding | 代码检索 |

一旦万物皆向量，**检索、分类、聚类、推荐本质上全是「算距离」的变体**——这就是为什么向量检索值得单独一章。

## 七、余弦相似度：只看方向，不看长度

向量有了，怎么算「远近」？检索场景的标准答案是**余弦相似度（Cosine Similarity）**。

### 7.1 公式与几何直觉

```
        ↑ A（某张照片的图像向量）
        │＼
        │  ＼   夹角 θ 越小 → 相似度越高
        │    ＼
        │      ＼────→ B（查询文本的向量）
        └──────────────────→

              A · B
   cos θ = ─────────────
             ‖A‖ × ‖B‖
```

直觉：两个向量的**夹角**决定相似度，与向量长度无关——「说了什么」比「说得多用力」更重要。θ ≈ 0°（cos ≈ 1）方向一致、语义吻合；θ ≈ 90°（cos ≈ 0）垂直、毫无关系；θ ≈ 180°（cos ≈ -1）方向相反、语义对立。

### 7.2 代码实现（numpy 三行）

```python
import numpy as np

def cosine(a: np.ndarray, b: np.ndarray) -> float:
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))
```

一个让性能起飞的工程技巧：**先把所有向量归一化（除以自己的模长），之后点积就是余弦相似度**——检索一场 N 张图的查询退化成一次矩阵乘法：

```python
feats = feats / np.linalg.norm(feats, axis=1, keepdims=True)  # (N,512) 归一化
q = query / np.linalg.norm(query)                             # (512,)
sims = feats @ q                                              # 一次乘法 = 全库相似度
```

## 八、向量检索三方案：暴力扫描、sqlite-vss、FAISS

编码出的向量要**存起来、查得快**。三种方案按规模选择，每种都值得说透。

### 8.1 暴力扫描（Brute Force）：先问「真的需要索引吗」

原理朴素到不需要解释：查询向量与库里**每一个**向量算相似度，排序取前 K。

它比你想象的快得多：1 万条 × 512 维 = 一次 `(10000×512) @ (512,)` 矩阵乘，约 512 万次乘加，现代 CPU 上 **< 10ms**。核心就两行（向量已归一化）：

```python
sims = feats @ query               # (N,) 全库余弦相似度
top  = np.argsort(-sims)[:top_k]   # 相似度降序取前 K 下标
```

**结论：< 1 万条向量，直接暴力扫描，到此为止。** 个人相册、原型验证，这个方案就是最优解。

### 8.2 sqlite-vss：让向量成为 SQL 的一等公民

规模到 1 万 ~ 100 万时，向量该进库了。**sqlite-vss** 是 SQLite 的向量检索扩展（底层基于 Faiss 构建），把向量做成虚拟表，SQL 直接做 KNN（K-Nearest Neighbors，K 近邻）查询：

```sql
-- 1. 建虚拟表：embedding(512) 声明向量维度
CREATE VIRTUAL TABLE photo_vectors USING vss0(
  embedding(512)
);

-- 2. 语义搜图：一条 SQL 完成向量 KNN
SELECT rowid, distance
FROM photo_vectors
WHERE embedding MATCH :query_embedding   -- 查询向量
  AND k = 10;                            -- Top-10 相似
```

真正的杀手锏是**与业务数据同库**：相册的元数据（路径、拍摄时间、地点、标签）本来就在 SQLite 里，向量表与元数据表 JOIN 即可完成「语义 + 条件」混合查询——

```sql
-- 「2025 年在海边拍的，语义最像『日落』的前 10 张」
SELECT p.path, v.distance
FROM photo_vectors v
JOIN photos p ON p.id = v.rowid
WHERE v.embedding MATCH :query_embedding AND v.k = 10
  AND p.taken_at BETWEEN '2025-01-01' AND '2025-12-31';
```

如果条件过滤先行（先筛出 2025 年的行，再在其中做 KNN），查询延迟依然可控——这种「结构化过滤 + 语义排序」的组合是本地应用的高频需求。

> 备注：sqlite-vss 的作者后来推出了继任项目 sqlite-vec，目标更轻量、纯 C 无依赖，思路一脉相承。本系列沿总览以 sqlite-vss 为例，落地时两者二选一即可。

### 8.3 FAISS：百万级以上的索引算法库

**FAISS（Facebook AI Similarity Search）** 是 Meta 出品的向量相似度搜索库，C++ 内核 + Python 绑定，支持 GPU。百万级以上数据时的标配。两个核心概念值得通俗理解：

**IVF（Inverted File，倒排文件）**——「图书馆按主题分区」：

1. 先用 k-means 把全库向量聚成 `nlist` 个分区（比如 100 个区）
2. 查询时只扫「离查询向量最近的 `nprobe` 个分区」——1 亿条数据实际只扫几千条，用一点召回率换百倍速度

**HNSW（Hierarchical Navigable Small World，分层可导航小世界图）**——「先高铁后打车」：

1. 把向量组织成多层图：顶层稀疏（长边多），底层稠密（短边多）
2. 查询从顶层大步「跳」到目标附近，再逐层精细逼近——快且准，代价是内存占用与建图时间

```python
import faiss
import numpy as np

d = 512
feats = np.load("feats.npy").astype("float32")   # (N,512)，注意 FAISS 要 float32

# ---- IVF：先聚类分区，查询只扫最近的几个区 ----
nlist = 100
quantizer = faiss.IndexFlatIP(d)                 # 内层用内积（归一化后即余弦）
index = faiss.IndexIVFFlat(quantizer, d, nlist)
index.train(feats)                               # 训练聚类中心
index.add(feats)
index.nprobe = 10                                # 查询时探查 10 个分区

# ---- 或 HNSW（免训练建图）：index = faiss.IndexHNSWFlat(d, 32) ----

D, I = index.search(query[None, :], 10)          # 返回相似度与下标
```

注意权衡：这类**近似最近邻（ANN, Approximate Nearest Neighbor）**索引的召回率不是 100%，`nprobe` 调小了快而漏、调大了慢而全——工程上需要按业务拍板。

### 8.4 三方案对比与选型决策

| 方案 | 规模 | 依赖 | 查询方式 | 延迟量级 | 特点 |
|---|---|---|---|---|---|
| **暴力扫描** | < 1 万 | numpy | 十行代码 | < 10ms | 零依赖、精确 100%、够用 |
| **sqlite-vss** | 1 万 ~ 100 万 | SQLite 扩展 | SQL KNN | 毫秒 ~ 几十毫秒 | 与业务元数据同库、条件过滤友好 |
| **FAISS** | > 100 万 | C++ 库 / GPU | Python API | 亚毫秒 ~ 毫秒 | IVF/HNSW 索引丰富、近似换取速度 |

```
向量有多少条？
│
├─ < 1 万        → numpy 暴力扫描：今天就能写完，到此为止
│
├─ 1 万 ~ 100 万  → sqlite-vss：向量入库，SQL 完成「语义 + 条件」混合查询
│
└─ > 100 万       → FAISS：IVF / HNSW 近似索引，必要时上 GPU
```

## 九、工程启示：先暴力，后索引

把上面三方案的结论拧成一条工程原则：**先暴力后索引，避免过早优化**。

- **索引的收益是查询延迟，成本是复杂度**：引入 FAISS 意味着要处理索引构建、训练数据、`nprobe` 召回率调参、float32 精度对齐……而 1 万条数据的暴力扫描本来就 < 10ms，索引收益为零
- **过早优化的典型症状**：原型阶段就上 FAISS，结果两周时间花在「为什么召回率掉到 90%」的玄学调试上，而产品还没一个用户
- **真正值得提前设计的只有一件事：embedding 的存储格式**（`.npy` / `.npz` 文件或库表结构）。把「编码」和「检索」解耦——将来从 numpy 换到 sqlite-vss 再换到 FAISS，换的只是存储与检索那一层，几十万张图的向量**不需要重新编码**
- **心里有杆秤**：512 维向量，numpy 全量扫描 1 万条 ≈ 10ms、10 万条 ≈ 50~100ms——多数桌面应用根本走不到需要索引的那一档

一句话：**让数据规模来触发架构升级，而不是让技术热情来触发。**

## 十、实战：MobileCLIP 语义搜图完整脚本

把本篇所有知识拼成一个可运行的最小闭环：**MobileCLIP-S2（ONNX FP16）编码 100 张图 + 文本查询 + Top-K 返回**。

```python
"""
semsearch.py —— 语义搜图最小可用版本
MobileCLIP-S2 (ONNX FP16) 编码 + numpy 暴力检索
依赖：pip install onnxruntime numpy pillow open_clip_torch（仅用其 tokenize）
模型：models/mobileclip_s2_image.onnx + mobileclip_s2_text.onnx（可从 apple/ml-mobileclip 导出）
"""
import glob
import os

import numpy as np
import onnxruntime as ort
from PIL import Image

# ---------- 0. 常量 ----------
IMG_DIR = "photos"            # 图片目录（示例：100 张 jpg）
EMB_FILE = "embeddings.npz"   # 向量缓存：只编码新增图片
TOP_K = 10

# ---------- 1. 预处理：CLIP 家族通用流程 ----------
MEAN = np.array([0.48145466, 0.4578275, 0.40821073], dtype=np.float32)
STD  = np.array([0.26862954, 0.26130258, 0.27577711], dtype=np.float32)

def preprocess(path: str) -> np.ndarray:
    """短边 resize 256 → 中心裁剪 224 → 归一化 → (1, 3, 224, 224)"""
    img = Image.open(path).convert("RGB")
    w, h = img.size
    scale = 256 / min(w, h)
    img = img.resize((round(w * scale), round(h * scale)), Image.BICUBIC)
    l, t = (img.width - 224) // 2, (img.height - 224) // 2
    img = img.crop((l, t, l + 224, t + 224))
    x = (np.asarray(img, np.float32) / 255.0 - MEAN) / STD
    return x.transpose(2, 0, 1)[None]          # HWC → CHW，加 batch 维

def l2norm(x: np.ndarray) -> np.ndarray:
    """归一化：之后点积 == 余弦相似度"""
    return x / np.linalg.norm(x, axis=-1, keepdims=True)

# ---------- 2. 编码器：模型启动时加载一次，全程复用 ----------
sess_img = ort.InferenceSession(
    "models/mobileclip_s2_image.onnx", providers=["CPUExecutionProvider"])
sess_txt = ort.InferenceSession(
    "models/mobileclip_s2_text.onnx", providers=["CPUExecutionProvider"])

def encode_images(paths: list) -> np.ndarray:
    """图片路径列表 → (N, 512) 归一化向量"""
    batch = np.concatenate([preprocess(p) for p in paths])   # (N,3,224,224)
    out = sess_img.run(None, {sess_img.get_inputs()[0].name: batch})[0]
    return l2norm(out.astype(np.float32))

def encode_text(texts: list) -> np.ndarray:
    """文本列表 → (N, 512)。MobileCLIP 与 CLIP 共用 BPE tokenizer，
    open_clip.tokenize() 产出 (N, 77) 的 int32 token 序列（最大 77 token）。"""
    from open_clip import tokenize
    tokens = tokenize(texts).numpy()           # (N, 77)
    out = sess_txt.run(None, {sess_txt.get_inputs()[0].name: tokens})[0]
    return l2norm(out.astype(np.float32))

# ---------- 3. 建索引：向量缓存 + 增量入库 ----------
def build_index() -> tuple:
    paths = sorted(glob.glob(os.path.join(IMG_DIR, "**", "*.jpg"), recursive=True))
    cache = np.load(EMB_FILE, allow_pickle=True) if os.path.exists(EMB_FILE) else None
    if cache is not None and list(cache["paths"]) == paths:   # 无新增 → 直接用缓存
        return paths, cache["feats"]
    print(f"编码 {len(paths)} 张图片（CPU 上 100 张约数秒）...")
    feats = encode_images(paths)                              # (N, 512)
    np.savez(EMB_FILE, paths=np.array(paths, dtype=object), feats=feats)
    return paths, feats

# ---------- 4. 检索：一次矩阵乘法完成全库余弦 ----------
def search(query: str, paths: list, feats: np.ndarray, top_k: int = TOP_K):
    q = encode_text([query])[0]                # (512,)
    sims = feats @ q                           # (N,)，归一化后点积即余弦
    top = np.argsort(-sims)[:top_k]
    return [(paths[i], float(sims[i])) for i in top]

# ---------- 5. 主流程 ----------
if __name__ == "__main__":
    paths, feats = build_index()               # 100 张图 → (100, 512)
    print(f"索引就绪：{len(paths)} 张图 × {feats.shape[1]} 维")

    while True:
        query = input("\n🔍 输入搜索词（回车退出）：").strip()
        if not query:
            break
        for path, score in search(query, paths, feats):
            print(f"  {score:.4f}  {os.path.basename(path)}")
```

几个值得注意的设计点：

- **编码与检索解耦**：`encode_*` 只依赖 ONNX 模型，`build_index` / `search` 只管存储与算距离。将来图库涨到十万级，只需把后两者换成 sqlite-vss 或 FAISS，编码层一行不改
- **增量入库**：用 `.npz` 缓存向量并对比文件列表，新图才重新编码——相册应用每天都在加图，这一条从第一天就要想好
- **查询模板与阈值**：查询可套 CLIP 风格模板（如 `"a photo of " + query`）提升匹配质量；加相似度阈值（如 > 0.25 才返回）可挡掉无关结果

## 十一、小结

- **传统标签搜图的死穴**在于图与话不在同一空间；CLIP 用 4 亿图文对的对比学习，把图像和文本编码进**同一个 512 维向量空间**，距离即语义
- **双塔结构**让图像侧可以离线预编码、文本侧实时响应——这是端侧实时搜图能成立的结构基础
- **CLIP vs 分类模型**：固定类别 vs 开放语义；换查询文本就等于临时造一个新分类器（零样本分类）
- **选型**：端侧首选 **MobileCLIP-S2**（32MB ONNX FP16），精度优先上 SigLIP，中文场景看 Chinese-CLIP
- **生成式多模态**（BLIP/LLaVA）擅长出文字而非算距离，适合离线批处理，与 CLIP 互补而非互替
- **embedding 是通用接口**：万物皆向量后，检索 / 分类 / 聚类 / 推荐全是「算距离」的变体
- **余弦相似度**只看方向不看长度；向量归一化后，检索退化成一次矩阵乘法
- **向量检索按规模选型**：< 1 万 numpy 暴力；1 万 ~ 100 万 sqlite-vss（SQL 混合查询是真优势）；> 100 万 FAISS（IVF 分区 / HNSW 图跳转）
- **工程原则**：先暴力后索引，只提前设计 embedding 的存储格式，让数据规模触发架构升级

至此，本系列的四大感知能力（分类、检测、人脸、OCR）加上语义检索已经齐了——模型侧的拼图完整。下一篇[《工程化落地》](/blog/edge-ai-05-engineering-deploy)解决另一半问题：量化、打包、分发，让这一切从「能跑」变成「能装到用户电脑上」。

| 上一篇 | 目录 | 下一篇 |
|---|---|---|
| [04 · 人脸识别与 OCR](/blog/edge-ai-03-face-ocr) | [系列总览](/blog/edge-ai-index) | [06 · 工程化落地](/blog/edge-ai-05-engineering-deploy) |
