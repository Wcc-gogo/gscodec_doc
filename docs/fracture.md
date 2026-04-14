#ai总结理解步骤  
## 记录文件
~~~
docs/
├── index.md                    # 项目概述和快速开始
├── understanding/
│   ├── architecture.md         # 框架架构（对应论文图2）
│   ├── paper-code-mapping.md   # 论文-代码对应关系表
│   └── key-concepts.md         # 高斯泼溅压缩核心概念
├── setup/
│   ├── installation.md         # 环境安装（包含PLAS修改版）
│   ├── dependencies.md         # 依赖项说明
│   └── mpeg-tools.md           # MPEG GSC工具安装
├── guides/
│   ├── video-anchor-guide.md   # 视频锚点压缩完整指南
│   ├── compression-simulation.md # 训练时压缩模拟
│   ├── static-compression.md   # 静态GS压缩实验
│   └── dynamic-compression.md  # 动态GS压缩实验
├── api-reference/
│   ├── compression-modules.md  # 压缩模块API
│   ├── simulation-api.md       # 压缩模拟API
│   └── rendering-api.md        # 渲染模块API
├── experiments/
│   ├── mpeg-1f-vid.md          # MPEG 1f-vid实验流程
│   ├── mpeg-main-track.md      # MPEG主赛道实验
│   └── evaluation-protocol.md  # 评估协议和指标
├── research-notes/
│   ├── gs-video-transmission.md # GS视频传输研究切入点
│   ├── optimization-ideas.md   # 优化思路和TODO
│   └── references.md           # 相关文献汇总
└── appendix/
    ├── faq.md                  # 常见问题
    ├── troubleshooting.md      # 故障排除
    └── glossary.md             # 术语表
~~~
## 2.实验记录：视频锚点QP参数调优
~~~
## 实验记录：视频锚点QP参数调优

### 目标
探索不同QP值对GS视频压缩率失真的影响

### 环境
- 数据集：bartender
- 编码器：HM-18.0
- 配置：全帧内模式

### 参数设置
| QP值 | 预期码率 | 测试命令 |
|------|----------|----------|
| 22   | ~5 Mbps  | `--qp 22` |
| 27   | ~3 Mbps  | `--qp 27` |
| 32   | ~1.5 Mbps| `--qp 32` |

### 结果记录
| QP值 | 文件大小 | PSNR | SSIM | LPIPS | 运行时间 |
|------|----------|------|------|-------|----------|
| 22   |          |      |      |       |          |
~~~

~~~
输入: 追踪的高斯溅射序列 (.ply files)
  ↓
【预处理】 gs_ply_process.py --preprocess
  - 四元数归一化
  - 定点量化 (16-bit for means, 8-bit for others)
  - 生成metadata.json
  ↓
【排序】 使用PLAS排序算法
  - 将3D高斯点按空间结构排序
  - 提高压缩效率
  ↓
【属性分离】 将高斯参数组织成"视频"
  - means (位置)
  - scales (尺度)
  - quats (旋转四元数)
  - opacities (不透明度)
  - sh0, shN (球谐系数)
  ↓
【视频编码】 使用HM/VTM等视频编码器
  - 将属性序列当作YUV视频
  - 利用时间和空间相关性压缩
  ↓
【解码】
  ↓
【后处理】 gs_ply_process.py --postprocess
  - 反量化
  - 恢复到I-3DGS域
  ↓
【质量评估】 MPEG GSC Metrics
  - PSNR, SSIM, LPIPS
  - 渲染质量评估
  ↓
输出: Rate-Distortion结果 (CSV格式)
~~~
## 3.GSCodec Studio 技术文档
~~~
# GSCodec Studio 技术文档

## 1. 项目背景
## 2. 系统架构
## 3. Video-based Anchor详解
   3.1 预处理流程
   3.2 PLAS排序
   3.3 属性视频化
   3.4 视频编码
   3.5 后处理
   3.6 质量评估
## 4. 关键代码解析
## 5. 实验复现指南
## 6. 参数调优建议
## 7. 遇到的问题和解决方案
~~~