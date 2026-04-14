# 逐步
## preparation
### 环境
要求 cuda大于等于12.4，小于等于13.0
## simple_trainer.py
bash benchmarks/compression/final_exp/mcmc_tt_sim.sh
### pro1
执行bash benchmarks/compression/final_exp/mcmc_tt_sim.sh出现bash不可用的情况，之后改为直接在命令行中瞧，方便更改参数
### pro2
~~~python
(E:\E_Users\E_Public\E_Documents\conda_envs\gscodec_Studio) PS E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples> python simple_trainer.py mcmc --eval_steps -1 --disable_viewer --data_factor 1 --strategy.cap-max 1000000 --data_dir data/tandt/train --result_dir results/Ours_TT ...     
Current working directory: E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples
sys.path: ['E:\\E_Users\\E_Public\\E_Documents\\PyCharmProjects\\gscodec_studio\\examples', 'E:\\E_Users\\E_Public\\E_Documents\\conda_envs\\gscodec_Studio\\python310.zip', 'E:\\E_Users\\E_Public\\E_D
ocuments\\conda_envs\\gscodec_Studio\\DLLs', 'E:\\E_Users\\E_Public\\E_Documents\\conda_envs\\gscodec_Studio\\lib', 'E:\\E_Users\\E_Public\\E_Documents\\conda_envs\\gscodec_Studio', 'E:\\E_Users\\E_Pu
blic\\E_Documents\\conda_envs\\gscodec_Studio\\lib\\site-packages', 'E:\\E_Users\\E_Public\\E_Documents\\conda_envs\\gscodec_Studio\\lib\\site-packages\\win32', 'E:\\E_Users\\E_Public\\E_Documents\\conda_envs\\gscodec_Studio\\lib\\site-packages\\win32\\lib', 'E:\\E_Users\\E_Public\\E_Documents\\conda_envs\\gscodec_Studio\\lib\\site-packages\\Pythonwin']
Traceback (most recent call last):
  File "E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples\simple_trainer.py", line 24, in <module>
    from datasets.colmap import Dataset, GSCDataset, Parser
ModuleNotFoundError: No module named 'datasets.colmap'
~~~
原因是安装的datasets包重名了，删去之后可以
### pro3
~~~python
(E:\E_Users\E_Public\E_Documents\conda_envs\gscodec_Studio) PS E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples> python simple_trainer.py mcmc --eval_steps -1 --disable_viewer --data_factor 1 --strategy.cap-max 1000000 --data_dir data/tandt/train/ --result_dir results/Ours_TT/train/ --compression_sim --entropy_model_opt --rd_lambda 0.01 --shN_ada_mask_opt --compression png  
E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\gsplat\compression_simulation\gaussian_distribution_model.py:59: FutureWarning: `torch.cuda.amp.custom_fwd(args...)` is deprecated. Please use `torch.amp.custom_fwd(args..., device_type='cuda')` instead.
  def forward(ctx, inputs, embeddings, offsets_list, resolutions_list, calc_grad_inputs=False, min_level_id=None, n_levels_calc=1, binary_vxl=None, PV=0):
E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\gsplat\compression_simulation\gaussian_distribution_model.py:137: FutureWarning: `torch.cuda.amp.custom_bwd(args...)` is deprecated. Please use `torch.amp.custom_bwd(args..., device_type='cuda')` instead.
  def backward(ctx, grad):
Traceback (most recent call last):
  File "E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples\simple_trainer.py", line 1590, in <module>
    cli(main, cfg, verbose=True)
  File "E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\gsplat\distributed.py", line 360, in cli
    return _distributed_worker(0, 1, fn=fn, args=args)
  File "E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\gsplat\distributed.py", line 295, in _distributed_worker
    fn(local_rank, world_rank, world_size, args)
  File "E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples\simple_trainer.py", line 1516, in main
    runner = Runner(local_rank, world_rank, world_size, cfg)
  File "E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples\simple_trainer.py", line 541, in __init__
    self.parser = Parser(
  File "E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples\datasets\colmap.py", line 54, in __init__
    manager.load_cameras()
  File "E:\E_Users\E_Public\E_Documents\conda_envs\gscodec_Studio\lib\site-packages\pycolmap\scene_manager.py", line 90, in load_cameras
    self._load_cameras_bin(input_file)
  File "E:\E_Users\E_Public\E_Documents\conda_envs\gscodec_Studio\lib\site-packages\pycolmap\scene_manager.py", line 102, in _load_cameras_bin
    num_cameras = struct.unpack('L', f.read(8))[0]
struct.error: unpack requires a buffer of 4 bytes
~~~
属于win的兼容问题  
到E:\E_Users\E_Public\E_Documents\conda_envs\gscodec_studio\Lib\site-packages\pycolmap\scene_manager.py文件中，更改102行为num_cameras = struct.unpack('Q', f.read(8))[0]
### pro4
E:\E_Users\E_Public\E_Documents\PyCharmProjects\gscodec_studio\examples\fused_ssim\fused_ssim\__init__.py
在23,25行有错误fused_ssim，fused_ssim3d书写有错误
###