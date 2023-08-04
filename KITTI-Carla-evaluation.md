1. Converted KITTI-CARLA dataset into KITTI format using [this script](https://github.com/jayadeepk/kitti_carla_simulator/blob/dfcea7daa4e3e9071e068cd1fad98839437841d3/kitti_carla_to_kitti_format.py)
2. Ran [this version](https://github.com/jayadeepk/LCCNet/tree/2470b9ba5fcb5a0fee1003dcae4efb98235aba09) of LCCNet on the converted simulation dataset.

```python
Executing task: cd /home/jay/LCCNet && python evaluate_calib.py 

WARNING - LCCNet-evaluate-iterative - No observers have been added to this run
INFO - LCCNet-evaluate-iterative - Running command 'main'
INFO - LCCNet-evaluate-iterative - Started
Ground truth poses are not avaialble for sequence 00.
VAL SET: Using this file: /home/jay/datasets/KITTI-CARLA-KITTI-format/sequences/val_RT_left_seq00_20.00_1.50.csv
5000
  0%|                                                                                                                            | 0/5000 [00:00<?, ?it/s]Init worker 0 with seed 134410049
Init worker 1 with seed 134410050
Init worker 2 with seed 134410051
Init worker 3 with seed 134410052
Init worker 4 with seed 134410053
Init worker 5 with seed 134410054
 17%|███████████████████▍                                                                                              | 850/5000 [02:55<14:15,  4.85it/s]/home/jay/mambaforge/envs/lcc/lib/python3.6/site-packages/torch/nn/functional.py:2423: UserWarning: Default upsampling behavior when mode=bilinear is changed to align_corners=False since 0.4.0. Please specify align_corners=True if the old behavior is desired. See the documentation of nn.Upsample for details.
  "See the documentation of nn.Upsample for details.".format(mode))
THCudaCheck FAIL file=/pytorch/aten/src/THC/THCGeneral.cpp line=405 error=11 : invalid argument
100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 5000/5000 [17:06<00:00,  4.87it/s]
Iterative refinement: 
Iteration 0:    Mean Translation Error: 208.6760 cm      Mean Rotation Error: 24.7035 °
Iteration 0:    Median Translation Error: 208.6760 cm      Median Rotation Error: 24.7035 °
Iteration 0:    Std. Translation Error: nan cm      Std. Rotation Error: nan °

Iteration 0:    Mean Translation X Error: 119.9736 cm      Median Translation X Error: 127.7005 cm      Std. Translation X Error: 13.5035 cm 
ERROR - LCCNet-evaluate-iterative - Failed after 0:17:12!
Traceback (most recent calls WITHOUT Sacred internals):
  File "evaluate_calib.py", line 564, in main
    print(f"Iteration {i}: \tMean Translation Y Error: {errors_t2[i][1].mean():.4f} cm "
IndexError: list index out of range
```

Instead of generated all overlappings of images and point clouds with predicted extrinsics, it only generated one: 0850.png.

![0850](https://github.com/jayadeepk/LCCNet/assets/5885220/ff686b0c-ac42-4d68-969c-6375181e9bab)

