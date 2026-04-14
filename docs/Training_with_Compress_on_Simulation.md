# 训练压缩模拟
## Differentiable Quantization
两种近似微分的方法：
### uniform noise approximation
`fake_quantize()` 的逻辑是：

- 先根据上下界和 bitwidth 算量化步长 `q_step`
- 再把输入 clamp 到合法区间
- 映射到量化 level
- round 到离散 level
- 再反量化回连续值 `fq_value`
- 最关键的是：
  `output_value = (fq_value - input).detach() + input`  
因此执行前向操作，按照原来的operation，反向时切断，只反向为1对input进行grid

### STE
## 熵约束 Entropy constraint
scale，quaternion，SH0  
### Entropy_factorized
Entropy_factorized类以及优化的Entropy_factorized_optimized，Entropy_factorized_optimized_refactor  
将高斯参数分布更紧凑（map更光滑）  
softplus激活权重，bias，tanh残差连接  
三个参数共享通道分布
Static GSCodec 和 Dynamic GSCodec 都默认使用 Factorized
### Per-point Gaussian Distribution Model  
每个参数单独通道分布，每个点独立的 Normal 分布  
~~~python
means, scales = self.param_regressor(pos)  
从pos提取特征，回归得到mean，scale
~~~
## 自适应掩码 Adaptive masking
~~~
static：主要掩膜高阶sh  
dynamic：  
时间可见性 / 生命周期参数
运动参数
时间特征
动态外观特征
~~~
## code
### config.py
### ops.py
### entropy_model.py
~~~python
        half_Q = 0.5 * Q.detach()
        x_lower = x - half_Q
        x_upper = x + half_Q
        对应得到的量化概率
~~~
### mask.py