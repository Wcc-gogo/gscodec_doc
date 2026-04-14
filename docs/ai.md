#ai解答
## GSCodec Studio 完整流程与文件全梳理

整个框架分为四个核心阶段：训练数据准备（Preparation）、带压缩模拟的训练（Training with Compression Simulation）、训练后压缩（Post-Training Compression）、渲染查看（Viewing）。[[1]](https://arxiv.org/html/2506.01822v1)下面按这四个阶段逐一展开。

---

### 阶段零：原始输入数据（你下载的东西）

```
data/360_v2/garden/
├── images/              ← 原始照片，几百张 .jpg
├── images_4/            ← 1/4 分辨率，训练最常用
└── sparse/0/
    ├── cameras.bin      ← 相机内参（焦距、主点）
    ├── images.bin       ← 相机外参（每张图的位姿 R, t）
    └── points3D.bin     ← COLMAP 稀疏点云，3D 空间中的初始点位置+颜色
```

**注意**：`points3D.bin` 就是稀疏点云，它不是 3DGS，只是几万个带颜色的空间点，是 3DGS 训练的初始化种子，由 `colmap.py` 的 `Parser` 类读取后变成 `self.points`。

---

### 阶段一：带压缩模拟的训练

运行命令（以静态场景为例）：
```bash
bash benchmarks/compression/final_exp/mcmc_tt_sim.sh
```

训练过程用 `Parser` 读取 COLMAP 数据，用 `Dataset` 喂图，用 gsplat 渲染并优化每个 Gaussian 的参数。训练结束后在 `result_dir` 下生成：

```
results/garden/
├── ckpt/
│   └── ckpt_29999_rank0.pt       ← PyTorch checkpoint
│                                    包含：所有 Gaussian 参数的张量
│                                    （means/位置, scales/大小, quats/旋转,
│                                     opacities/不透明度, sh0+shN/球谐颜色）
│                                    以及 optimizer 状态、训练步数等
│
├── renders/                       ← 训练过程中渲染的测试视图图片（.png）
│   ├── 00000.png                    用于人眼直观确认训练质量
│   └── ...
│
├── stats/
│   └── train_step29999.json      ← 训练统计，包含 PSNR/SSIM/LPIPS 数值
│
└── splats.pt （或直接导出）       ← 训练完的 Gaussian 参数字典（纯张量）
```

**`.pt` checkpoint 包含什么**：所有 Gaussian 的属性，是浮点精度（float32）的"未压缩原版"，文件通常有几百 MB。这是后续压缩的起点。

---

### 阶段二：训练后压缩（Post-Training Compression）

这是框架的核心贡献。训练后压缩技术包括剪枝（pruning）、标量量化（scalar quantization）、3D 到 2D 映射（3D-to-2D mapping）、图像编码（image coding）和学习型熵编码（learned entropy coding）。[[2]](https://www.themoonlight.io/en/review/gscodec-studio-a-modular-framework-for-gaussian-splat-compression)

每一步的输入输出文件如下：

**Step 1 — 剪枝（Pruning）**
- 输入：`splats.pt`
- 操作：去掉不透明度低、贡献小的 Gaussian
- 输出：`splats_pruned.pt`，Gaussian 数量变少（如从 300 万减到 100 万）

**Step 2 — 量化（Quantization）**
- 输入：`splats_pruned.pt`
- 操作：将 float32 参数量化为 int8 或 int5/6
- 输出：量化后的参数文件（int 格式），体积大幅缩小

**Step 3 — 3D→2D 映射 + 图像编码**

先用 PLAS 排序算法对 Gaussian 进行空间重排，将 3D 空间中的 Gaussian 属性排列成一张 2D 图像（attribute map），再用视频/图像编解码器（如 HEVC/x265）对这张 2D 属性图进行压缩。[[3]](https://www.arxiv.org/pdf/2512.11186)

生成的文件：
```
compressed/
├── means.bin          ← 压缩后的位置属性
├── features.mp4       ← 用视频编解码器压缩的属性图（颜色/球谐系数）
│                        这就是为什么叫"GS视频传输"的原因之一
├── opacities.bin      ← 压缩后的不透明度
├── scales.bin         ← 压缩后的尺度
└── quats.bin          ← 压缩后的旋转四元数
```

这里的 `.mp4` 不是渲染视频，而是把 Gaussian 属性"伪装成"视频帧来利用视频编解码器的高效压缩能力。**这正是你师兄说的 GS 传输的核心思路**。

---

### 阶段三：解压 + 渲染评估

**解压**：从 `.bin`/`.mp4` 文件还原出 Gaussian 参数

**渲染评估**：对测试集视角逐一渲染，对比渲染图与真实照片，生成：

```
eval/
├── renders/
│   ├── 00000.png      ← 压缩后重建的渲染图（解压的 GS 渲染出来的）
│   └── ...
├── gt/
│   ├── 00000.png      ← 对应的真实照片（ground truth）
│   └── ...
└── metrics.json       ← 最终评估结果，核心内容：
                          {
                            "psnr": 27.5,    ← 峰值信噪比（越高越好）
                            "ssim": 0.82,    ← 结构相似度（0~1，越高越好）
                            "lpips": 0.18,   ← 感知相似度（越低越好）
                            "size_mb": 8.3   ← 压缩后文件大小
                          }
```

最终实验评估的是在 PSNR、SSIM、LPIPS 指标对压缩大小（静态场景单位 MB，动态场景单位 Mbps）的率失真（Rate-Distortion）曲线。[[4]](https://www.themoonlight.io/en/review/gscodec-studio-a-modular-framework-for-gaussian-splat-compression)

---

### 完整数据流一张图

```
points3D.bin（稀疏点云，初始化用）
        ↓  Parser 读取
images/*.jpg + cameras.bin（训练监督信号）
        ↓  3DGS 训练 30000 步
ckpt_29999.pt（float32，未压缩，几百MB）
        ↓  剪枝
splats_pruned.pt（Gaussian 数量减少）
        ↓  量化（int8/5/6）
量化参数（体积大幅缩小）
        ↓  PLAS 排序 → 排列成 2D 属性图
attribute_map（2D 图像/视频帧形式）
        ↓  HEVC/x265 视频编解码压缩
compressed/（means.bin + features.mp4 等，最终 ~8MB）
        ↓  解压 → 重建 Gaussian → 渲染测试视角
metrics.json（PSNR / SSIM / LPIPS vs 压缩大小）
```

---

### 你师兄说的"统一评判标准"在哪里体现？

就在最后的 `metrics.json` 和率失真曲线这一步。此前各家 GS 压缩方法独立开发，缺乏统一的评测平台进行全面对比。GSCodec Studio 的价值正是提供了这样一个模块化平台，不同压缩方法可以插入同一套流程，在相同数据集上用相同指标进行公平比较。[[5]](https://arxiv.org/html/2506.01822v1)你要做的就是把这套流程完整跑通，理解每个环节产生什么、消耗什么。

---

## 📎 参考来源

`1` `5` [GSCodec Studio: A Modular Framework for Gaussian Splat Compression](https://arxiv.org/html/2506.01822v1)
`2` `4` [[Literature Review\] GSCodec Studio: A Modular Framework for Gaussian Splat Compression](https://www.themoonlight.io/en/review/gscodec-studio-a-modular-framework-for-gaussian-splat-compression)
`3` [Lightweight 3D Gaussian Splatting Compression via Video Codec](https://www.arxiv.org/pdf/2512.11186)

## `download_dataset.py` 完整解析

### 一、这个文件的定位

它是整个项目的**数据准备入口**，放在 `examples/datasets/` 下。按照项目 README 的指引，这是你搭建实验环境的**第一步**：

```bash
cd examples
pip install -r requirements.txt
python datasets/download_dataset.py  # ← 就是这个文件
```

---

### 二、它下载的是什么？

文件里定义了 5 个数据集，**核心是用于 3DGS 静态场景评测的标准 benchmark**：

| 数据集名 | 实际内容 | 存储路径 |
|---|---|---|
| `mipnerf360` | 9 个室内外 360° 环绕场景（garden、kitchen 等） | `data/360_v2/` |
| `mipnerf360_extra` | 额外补充场景 | `data/360_v2/` |
| `bilarf_data` | 带光照变化的场景 | `data/bilarf/` |
| `zipnerf` | 4 个大规模城市场景（berlin、nyc 等） | `data/zipnerf/` |
| `zipnerf_undistorted` | 同上但已去畸变 | `data/zipnerf_undistorted/` |

默认不传参数时下载的是 `mipnerf360`，也就是最常用的那个。

---

### 三、下载后的数据长什么样？

解压后每个场景的目录结构是这样的：

```
data/360_v2/garden/
├── images/          # 原始拍摄照片（几百张 .jpg）
├── images_2/        # 1/2 分辨率降采样版本
├── images_4/        # 1/4 分辨率（训练最常用）
├── images_8/        # 1/8 分辨率
├── sparse/
│   └── 0/           # COLMAP 稀疏重建结果
│       ├── cameras.bin   # 相机内参
│       ├── images.bin    # 相机外参（位姿）
│       └── points3D.bin  # 稀疏 3D 点云
└── poses_bounds.npy # 相机位姿和场景范围（可选）
```

**这不是直接的点云或 3DGS 文件**，而是原始图像 + COLMAP 重建的稀疏结果。

---

### 四、数据如何变成点云和 3DGS？

这里有两个阶段，数据流如下：

```
原始照片 (images/)
    ↓ COLMAP 已经跑完（sparse/0/ 就是结果）
稀疏点云 points3D.bin  ←── 这就是初始点云
    ↓ 由 colmap.py 中的 Parser 类读取
camtoworlds, Ks_dict, points...
    ↓ 作为初始化传入 3DGS 训练
3D Gaussian Splats（.ply 文件）
    ↓ 由 GSCodec_Studio 的压缩流程处理
压缩后的 GS 文件（评测对象）
```

具体来说：

- **`sparse/0/points3D.bin`** 就是稀疏点云，它被 `Parser` 类读取为 `self.points`（numpy 数组），用来初始化 3DGS 训练时每个 Gaussian 的初始位置
- **不需要你手动跑 COLMAP**，mipnerf360 数据集本身已经包含了 COLMAP 的重建结果
- 训练完成后会输出 `.ply` 格式的 3DGS 文件，这才是 GSCodec Studio 真正要压缩和评测的对象

---

### 五、在整个 GSCodec_Studio 框架中的位置

GSCodec Studio 的框架分为四个主要阶段：Preparation（准备）、Training with Compression Simulation（带压缩模拟的训练）、Post-Training Compression（训练后压缩）和 Viewing（渲染查看）。[[1]](https://www.themoonlight.io/en/review/gscodec-studio-a-modular-framework-for-gaussian-splat-compression)

`download_dataset.py` 处于第一阶段（Preparation），它为后续整个流程提供输入数据。你博士师兄说的"统一评判标准"，就是基于这些共同的 benchmark 数据集，让不同压缩方法在同样的场景上比较 PSNR/SSIM/LPIPS 等指标，才能公平对比。

---

## 📎 参考来源

`1` [[Literature Review\] GSCodec Studio: A Modular Framework for Gaussian Splat Compression](https://www.themoonlight.io/en/review/gscodec-studio-a-modular-framework-for-gaussian-splat-compression)
## 可添加内容   
### prepareation  
在 GSCodec Studio 的准备阶段，除了解析 COLMAP 输出的相机参数、图像路径和稀疏点云外，代码还支持读取 object-centric 的 2D mask。与 gsplat 中主要用于 fisheye 去畸变有效区域的几何 mask 不同，GSCodec Studio 中的 mask_dir 用于加载目标物体的前景掩膜。数据集读取阶段会将输入图像与掩膜逐像素相乘，从而抑制背景区域，仅保留目标物体内容作为后续训练输入。这说明该 mask 并非用于 COLMAP 稀疏重建本身，而是用于后续 3DGS 训练的数据约束，使模型更倾向于学习物体级表示。  