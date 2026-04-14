# code Debug
## 初始化数据，执行cli（）执行main  
## 初始化Runner，初始化文件夹  
### 初始化点云数据self.parser = Parser（clomap.py）    
1.图片索引点云坐标   
2.相机，点云变换坐标系  
3.整理参数
~~~python
self.image_names = image_names
self.image_paths = image_paths
self.camtoworlds = camtoworlds
self.camera_ids = camera_ids
self.Ks_dict = Ks_dict
self.params_dict = params_dict
self.imsize_dict = imsize_dict
self.mask_dict = mask_dict
self.points = points
self.points_err = points_err
self.points_rgb = points_rgb
self.point_indices = point_indices
self.transform = transform
~~~
4.相机去畸变
### 按照每8张加入valset，创建训练集trainset和测试集valset，用于PSNR/SSIM/LPIPS
## 创建gaussion splats，以及optimizer优化器
1.从点云的points，rgbs初始化
2.knn决定splats的尺度，疏密
3.根据GPU分配训练切片
4.指定训练参数
~~~python
params = [
    ("means", torch.nn.Parameter(points), 1.6e-4 * scene_scale),
    ("scales", torch.nn.Parameter(scales), 5e-3),
    ("quats", torch.nn.Parameter(quats), 1e-3),
    ("opacities", torch.nn.Parameter(opacities), 5e-2),
]
~~~
5.创建optimizer。torch.optim.Adam
共182686个gsplat
## gs约束
对gs进行增删，重新部署。self.strategy_state = self.cfg.strategy.initialize_state()  
## 压缩模拟初始化
1.选择压缩参数  
config中默认的是entropy_model_type: Literal["factorized_model", "gaussian_model"] = "factorized_model"  
因此熵模型均为Entropy_factorized_optimized_refactor  
2.熵约束的参数混合步数  
{'means': -1, 'opacities': 10000, 'quats': 10000, 'scales': 10000, 'sh0': 20000, 'shN': 10000}//为什么设置这样的数据@@  
3.scales，quants，sh0设置概率估计器，Entropy_gaussian为学习率5e-3,其他三个是1e-4  
对应两种**[概率估计器]   
4.设置schedulers  
gaussian 熵模型有 ExponentialLR对学习率进行调整，衰减系数gamma=0.01 ** (1.0 / (30000 - entropy_steps[k]))  
factorized暂五    
5.设置mask，也需要更新。我设置gs上限是1000_000  
项目中只设置了可学习掩码，gradient没有，pass了
## 是否选择学习相机位姿微调，给相机加随机扰动，颜色代偿，给双边网格做修正  
## 设置ssim，psnr，lpips（net_type="alex"）
## Train
### 1.记录cfg到.yml
### 2.获取数据并去，外参，内参，mask等
### 3.压缩模拟得到splats，估计bit值（用于熵约束）
~~~
1.依次对opacities，means，scales，sh0，shN，使用fake_quantize_ste进行量化
~~~
### 4.rasterize_splats前向渲染
~~~
1.取压缩模拟后参数  
2.将scales进行指数转化，opacities 变至0-1
3.rasterization进行渲染
~~~
### 5.step_pre_backward空操作
### 6.loss
渲染的colors和原始pixels
ssim结构性损失
~~~python
                l1loss = F.l1_loss(colors, pixels)
                ssimloss = 1.0 - fused_ssim(
                    colors.permute(0, 3, 1, 2), pixels.permute(0, 3, 1, 2), padding="valid"
                )
                loss = l1loss * (1.0 - cfg.ssim_lambda) + ssimloss * cfg.ssim_lambda
~~~
### 写监控日志，计算backward
### 更新参数
optimizers.values的6个
更新学习率schedulers
### 熵约束
缩放，quents，sh0
### 对高阶sh掩膜
