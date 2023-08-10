
[Training](https://github.com/jayadeepk/LCCNet/commit/6c534f21a1707e25c282195369efe62a480f3d7b#diff-5fd34992684785ec25b8b94dcde8c3771fe7ff14279c913b25a59e1016086eb8) took 37 minutes for first epoch with a batch size of 60. So for 120 epochs of the first iteration it should take 3 days. For the next four iterations the paper runs LCCNet for 50 epochs each. So it is 320 epochs in total for the five iterations which should take 8 days.

Batch size of 120 was not used as it requires more than 12 GB VRAM.



<details><summary>Logs</summary>

```python
python train_with_sacred.py 

WARNING - LCCNet - No observers have been added to this run
INFO - LCCNet - Running command 'main'
INFO - LCCNet - Started
Loss Function Choice: combined
Val Sequence:  00
Ground truth poses are not avaialble for sequence 11.
Ground truth poses are not avaialble for sequence 12.
Ground truth poses are not avaialble for sequence 13.
Ground truth poses are not avaialble for sequence 14.
Ground truth poses are not avaialble for sequence 15.
Ground truth poses are not avaialble for sequence 16.
Ground truth poses are not avaialble for sequence 17.
Ground truth poses are not avaialble for sequence 18.
Ground truth poses are not avaialble for sequence 19.
Ground truth poses are not avaialble for sequence 20.
Ground truth poses are not avaialble for sequence 21.
Ground truth poses are not avaialble for sequence 11.
Ground truth poses are not avaialble for sequence 12.
Ground truth poses are not avaialble for sequence 13.
Ground truth poses are not avaialble for sequence 14.
Ground truth poses are not avaialble for sequence 15.
Ground truth poses are not avaialble for sequence 16.
Ground truth poses are not avaialble for sequence 17.
Ground truth poses are not avaialble for sequence 18.
Ground truth poses are not avaialble for sequence 19.
Ground truth poses are not avaialble for sequence 20.
Ground truth poses are not avaialble for sequence 21.
VAL SET: Using this file: /home/jay/datasets/KITTI/odometry_color/sequences/val_RT_left_seq00_20.00_1.50.csv
Number of the train dataset: 39011
Number of the val dataset: 4541
651
76
Number of model parameters: 69987887
This is -1-th epoch
Init worker 0 with seed 746881877
Init worker 1 with seed 746881878
Init worker 2 with seed 746881879
Init worker 3 with seed 746881880
Init worker 4 with seed 746881881
Init worker 5 with seed 746881882
/home/jay/mambaforge/envs/lcc/lib/python3.6/site-packages/torch/nn/functional.py:2423: UserWarning: Default upsampling behavior when mode=bilinear is changed to align_corners=False since 0.4.0. Please specify align_corners=True if the old behavior is desired. See the documentation of nn.Upsample for details.
  "See the documentation of nn.Upsample for details.".format(mode))
THCudaCheck FAIL file=/pytorch/aten/src/THC/THCGeneral.cpp line=405 error=11 : invalid argument
Iter 50/651 training loss = 3.922, time = 0.0649, time for 50 iter: 191.9447
Iter 100/651 training loss = 2.347, time = 0.0892, time for 50 iter: 165.8744
Iter 150/651 training loss = 2.043, time = 0.0810, time for 50 iter: 165.8079
Iter 200/651 training loss = 1.863, time = 0.0919, time for 50 iter: 169.8028
Iter 250/651 training loss = 1.690, time = 0.0942, time for 50 iter: 170.6948
Iter 300/651 training loss = 1.602, time = 0.0788, time for 50 iter: 168.4231
Iter 350/651 training loss = 1.447, time = 0.0775, time for 50 iter: 167.1476
Iter 400/651 training loss = 1.401, time = 0.0878, time for 50 iter: 170.6031
Iter 450/651 training loss = 1.322, time = 0.0905, time for 50 iter: 169.9958
Iter 500/651 training loss = 1.287, time = 0.0820, time for 50 iter: 170.5932
Iter 550/651 training loss = 1.221, time = 0.0705, time for 50 iter: 168.3159
Iter 600/651 training loss = 1.189, time = 0.0765, time for 50 iter: 169.4320
Iter 650/651 training loss = 1.183, time = 0.0991, time for 50 iter: 147.9759
------------------------------------
epoch -1 total training loss = 1.730
Total epoch time = 2196.74
------------------------------------
``

</details>