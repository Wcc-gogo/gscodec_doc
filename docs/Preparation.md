# 代码功能解析
## _get_rel_path 1
得到相对路径的列表  
## 对象**Parser**
### 主要过程 [位置](https://github.com/JasonLSC/GSCodec_Studio/blob/main/examples/datasets/colmap.py"https://github.com/JasonLSC/GSCodec_Studio/blob/main/examples/datasets/colmap.py")
1.加载colmap参数  
2.图像路径处理  
3.加载掩码  
4.场景归一化  
5.图像尺寸和内参归一化  
6.图像去畸变  
7.场景尺度估算  
### 主要属性
image_names：按文件名排序的图像名列表（List[str]）  
image_paths：对应的图像完整路径（List[str]）  
camtoworlds：相机到世界的变换矩阵，形状 (N, 4, 4)，N 为图像数  
camera_ids：每个图像对应的 COLMAP 相机 ID（List[int]）  
Ks_dict：相机内参矩阵字典，键为相机 ID，值为 3x3 矩阵  
params_dict：畸变参数字典  
imsize_dict：图像尺寸字典，键为相机 ID，值为 (width, height)  
mask_dict：掩码字典（本版本中可能未使用，初始化为 None）  
points：点云坐标，形状 (P, 3)  
points_err：点云重投影误差，形状 (P,)  
points_rgb：点云颜色，形状 (P, 3)  
point_indices：字典，键为图像名，值为该图像观测到的点云索引数组  
transform：若 normalize=True，则为应用的总变换矩阵 (4,4)，否则为单位矩阵  
object_mask_paths：若提供了 mask_dir，则为掩码文件路径列表，否则为 None  
scene_scale：场景尺度（最大相机距离）  
## 与[原项目对比](https://github.com/nerfstudio-project/gsplat/blob/main/examples/datasets/colmap.py"https://github.com/nerfstudio-project/gsplat/blob/main/examples/datasets/colmap.py")
引入object_mask_paths属性支持物体级掩膜  
## main函数
**用于验证Paraser类，Dateset类的功能，生成点云投影视频**  
argparse 解析参数  
    ↓  
Parser 加载 COLMAP 稀疏重建数据  
    ↓  
Dataset 构建训练集（启用深度加载）  
    ↓  
遍历每张图，把 3D 点投影到图上画红点  
    ↓  
用 imageio 写成 points.mp4 视频  

~~~python
def __init__(
    self,
    data_dir: str,
    factor: int = 1,
    normalize: bool = False,
    test_every: int = 8,
    mask_dir: Optional[str] = None
):
~~~
- **data_dir**: 数据集所在的目录路径。
- **factor**: 缩放因子。
- **normalize**: 是否进行归一化。
- **test_every**: 每隔多少个样本进行一次测试。
- **mask_dir**: 掩码所在的目录路径。
