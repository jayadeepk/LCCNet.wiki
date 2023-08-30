### Experiment 1 : Train 10 epochs with initial extrinsics range of 50 cm and 5 degrees.

[Training](https://github.com/jayadeepk/LCCNet/commit/1eaa75d82f60a29a5bb3cdd6e399478d0db862dd) took 8 hours for 13 epochs. Least validation loss is after 13th epoch. Total translation error: 6.458 cm. Total rotation error: 1.148 degrees.

Training loss per iteration (500 iterations per epoch):

![Screenshot from 2023-08-30 22-49-33](https://github.com/jayadeepk/LCCNet/assets/5885220/dc5a1c28-20ac-4a13-b27e-86b35f97529d)

Validation loss per iteration (84 iterations per epoch):

![Screenshot from 2023-08-30 22-50-58](https://github.com/jayadeepk/LCCNet/assets/5885220/3f2aea39-00af-45ab-a35f-55efe8978e99)

Validation example:

![Screenshot from 2023-08-30 22-52-23](https://github.com/jayadeepk/LCCNet/assets/5885220/48a1d51d-c2d5-4b70-a688-6a2429d9f2a5)


<details><summary>Logs</summary>

```python
python train_with_sacred.py
WARNING - LCCNet - No observers have been added to this run
INFO - LCCNet - Running command 'main'
INFO - LCCNet - Started
Loss Function Choice: combined
Val Sequence:  54
Ground truth poses are not avaialble for sequence 56.
Ground truth poses are not avaialble for sequence 50.
Ground truth poses are not avaialble for sequence 51.
Ground truth poses are not avaialble for sequence 53.
Ground truth poses are not avaialble for sequence 52.
Ground truth poses are not avaialble for sequence 55.
Ground truth poses are not avaialble for sequence 54.
Ground truth poses are not avaialble for sequence 56.
Ground truth poses are not avaialble for sequence 50.
Ground truth poses are not avaialble for sequence 51.
Ground truth poses are not avaialble for sequence 53.
Ground truth poses are not avaialble for sequence 52.
Ground truth poses are not avaialble for sequence 55.
Ground truth poses are not avaialble for sequence 54.
VAL SET: Using this file: /home/jay/datasets/KITTI-CARLA-KITTI-format/sequences/val_RT_left_seq54_5.00_0.50.csv
Number of the train dataset: 30000
Number of the val dataset: 5000
500
84
Number of model parameters: 69987887
This is -1-th epoch
Init worker 0 with seed 473599510
Init worker 1 with seed 473599511
Init worker 2 with seed 473599512
Init worker 3 with seed 473599513
Init worker 4 with seed 473599514
Init worker 5 with seed 473599515
/home/jay/mambaforge/envs/lcc/lib/python3.6/site-packages/torch/nn/functional.py:2423: UserWarning: Default upsampling behavior when mode=bilinear is changed to align_corners=False since 0.4.0. Please specify align_corners=True if the old behavior is desired. See the documentation of nn.Upsample for details.
  "See the documentation of nn.Upsample for details.".format(mode))
THCudaCheck FAIL file=/pytorch/aten/src/THC/THCGeneral.cpp line=405 error=11 : invalid argument
Iter 50/500 training loss = 1.747, time = 0.0834, time for 50 iter: 199.1685
Iter 100/500 training loss = 0.636, time = 0.0832, time for 50 iter: 167.7228
Iter 150/500 training loss = 0.573, time = 0.0883, time for 50 iter: 167.1595
Iter 200/500 training loss = 0.484, time = 0.0802, time for 50 iter: 166.7311
Iter 250/500 training loss = 0.428, time = 0.0938, time for 50 iter: 170.4454
Iter 300/500 training loss = 0.395, time = 0.0740, time for 50 iter: 167.2507
Iter 350/500 training loss = 0.354, time = 0.0758, time for 50 iter: 169.6818
Iter 400/500 training loss = 0.353, time = 0.0960, time for 50 iter: 168.8101
Iter 450/500 training loss = 0.350, time = 0.0759, time for 50 iter: 169.2211
------------------------------------
epoch -1 total training loss = 0.566
Total epoch time = 1690.21
------------------------------------
Init worker 0 with seed 473599510
Init worker 1 with seed 473599511
Init worker 2 with seed 473599512
Init worker 3 with seed 473599513
Init worker 4 with seed 473599514
Init worker 5 with seed 473599515
Iter 50 val loss = 0.299 , time = 0.08
------------------------------------
total val loss = 0.305
total traslation error: 15.753470861816407 cm
total rotation error: 2.192538814544678 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e-1_0.305.tar
This is 0-th epoch
Init worker 0 with seed 473599610
Init worker 1 with seed 473599611
Init worker 2 with seed 473599612
Init worker 3 with seed 473599613
Init worker 4 with seed 473599614
Init worker 5 with seed 473599615
Iter 50/500 training loss = 0.328, time = 0.0780, time for 50 iter: 198.6306
Iter 100/500 training loss = 0.308, time = 0.0804, time for 50 iter: 169.3877
Iter 150/500 training loss = 0.314, time = 0.0752, time for 50 iter: 167.2357
Iter 200/500 training loss = 0.288, time = 0.0809, time for 50 iter: 168.0563
Iter 250/500 training loss = 0.294, time = 0.0884, time for 50 iter: 167.1404
Iter 300/500 training loss = 0.299, time = 0.0772, time for 50 iter: 168.2918
Iter 350/500 training loss = 0.287, time = 0.0823, time for 50 iter: 168.5072
Iter 400/500 training loss = 0.278, time = 0.0723, time for 50 iter: 168.9959
Iter 450/500 training loss = 0.272, time = 0.0993, time for 50 iter: 170.5347
------------------------------------
epoch 0 total training loss = 0.293
Total epoch time = 1692.06
------------------------------------
Init worker 0 with seed 473599610
Init worker 1 with seed 473599611
Init worker 2 with seed 473599612
Init worker 3 with seed 473599613
Init worker 4 with seed 473599614
Init worker 5 with seed 473599615
Iter 50 val loss = 0.291 , time = 0.08
------------------------------------
total val loss = 0.302
total traslation error: 11.198219647216797 cm
total rotation error: 2.265090419769287 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e0_0.302.tar
This is 1-th epoch
Init worker 0 with seed 473599710
Init worker 1 with seed 473599711
Init worker 2 with seed 473599712
Init worker 3 with seed 473599713
Init worker 4 with seed 473599714
Init worker 5 with seed 473599715
Iter 50/500 training loss = 0.276, time = 0.0849, time for 50 iter: 203.6799
Iter 100/500 training loss = 0.266, time = 0.0769, time for 50 iter: 169.4160
Iter 150/500 training loss = 0.271, time = 0.0799, time for 50 iter: 168.9876
Iter 200/500 training loss = 0.266, time = 0.0797, time for 50 iter: 169.4800
Iter 250/500 training loss = 0.257, time = 0.0882, time for 50 iter: 171.0923
Iter 300/500 training loss = 0.260, time = 0.0855, time for 50 iter: 169.7596
Iter 350/500 training loss = 0.257, time = 0.0836, time for 50 iter: 169.1344
Iter 400/500 training loss = 0.247, time = 0.0761, time for 50 iter: 169.5442
Iter 450/500 training loss = 0.244, time = 0.0840, time for 50 iter: 170.4757
------------------------------------
epoch 1 total training loss = 0.259
Total epoch time = 1705.44
------------------------------------
Init worker 0 with seed 473599710
Init worker 1 with seed 473599711
Init worker 2 with seed 473599712
Init worker 3 with seed 473599713
Init worker 4 with seed 473599714
Init worker 5 with seed 473599715
Iter 50 val loss = 0.307 , time = 0.06
------------------------------------
total val loss = 0.332
total traslation error: 12.577969848632813 cm
total rotation error: 2.496341128540039 °
------------------------------------
This is 2-th epoch
Init worker 0 with seed 473599810
Init worker 1 with seed 473599811
Init worker 2 with seed 473599812
Init worker 3 with seed 473599813
Init worker 4 with seed 473599814
Init worker 5 with seed 473599815
Iter 50/500 training loss = 0.239, time = 0.0809, time for 50 iter: 198.8663
Iter 100/500 training loss = 0.236, time = 0.0879, time for 50 iter: 169.4908
Iter 150/500 training loss = 0.243, time = 0.0845, time for 50 iter: 172.9000
Iter 200/500 training loss = 0.241, time = 0.0792, time for 50 iter: 170.3064
Iter 250/500 training loss = 0.235, time = 0.0793, time for 50 iter: 171.1576
Iter 300/500 training loss = 0.232, time = 0.0855, time for 50 iter: 169.1961
Iter 350/500 training loss = 0.240, time = 0.0858, time for 50 iter: 169.0243
Iter 400/500 training loss = 0.225, time = 0.0829, time for 50 iter: 170.2820
Iter 450/500 training loss = 0.230, time = 0.0791, time for 50 iter: 170.5481
------------------------------------
epoch 2 total training loss = 0.235
Total epoch time = 1707.35
------------------------------------
Init worker 0 with seed 473599810
Init worker 1 with seed 473599811
Init worker 2 with seed 473599812
Init worker 3 with seed 473599813
Init worker 4 with seed 473599814
Init worker 5 with seed 473599815
Iter 50 val loss = 0.276 , time = 0.07
------------------------------------
total val loss = 0.303
total traslation error: 9.879787615966796 cm
total rotation error: 2.327701682281494 °
------------------------------------
This is 3-th epoch
Init worker 0 with seed 473599910
Init worker 1 with seed 473599911
Init worker 2 with seed 473599912
Init worker 3 with seed 473599913
Init worker 4 with seed 473599914
Init worker 5 with seed 473599915
Iter 50/500 training loss = 0.228, time = 0.0838, time for 50 iter: 198.5863
Iter 100/500 training loss = 0.219, time = 0.0802, time for 50 iter: 169.2415
Iter 150/500 training loss = 0.218, time = 0.0725, time for 50 iter: 169.3766
Iter 200/500 training loss = 0.214, time = 0.0735, time for 50 iter: 170.8736
Iter 250/500 training loss = 0.210, time = 0.0941, time for 50 iter: 170.8638
Iter 300/500 training loss = 0.221, time = 0.0771, time for 50 iter: 170.4438
Iter 350/500 training loss = 0.215, time = 0.0819, time for 50 iter: 168.7724
Iter 400/500 training loss = 0.210, time = 0.0815, time for 50 iter: 168.6716
Iter 450/500 training loss = 0.209, time = 0.0794, time for 50 iter: 170.0081
------------------------------------
epoch 3 total training loss = 0.214
Total epoch time = 1701.01
------------------------------------
Init worker 0 with seed 473599910
Init worker 1 with seed 473599911
Init worker 2 with seed 473599912
Init worker 3 with seed 473599913
Init worker 4 with seed 473599914
Init worker 5 with seed 473599915
Iter 50 val loss = 0.265 , time = 0.07
------------------------------------
total val loss = 0.280
total traslation error: 8.583672344970703 cm
total rotation error: 2.157404608154297 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e3_0.280.tar
This is 4-th epoch
Init worker 0 with seed 473600010
Init worker 1 with seed 473600011
Init worker 2 with seed 473600012
Init worker 3 with seed 473600013
Init worker 4 with seed 473600014
Init worker 5 with seed 473600015
Iter 50/500 training loss = 0.210, time = 0.0783, time for 50 iter: 199.0244
Iter 100/500 training loss = 0.195, time = 0.0805, time for 50 iter: 167.3087
Iter 150/500 training loss = 0.195, time = 0.0826, time for 50 iter: 171.1125
Iter 200/500 training loss = 0.203, time = 0.0828, time for 50 iter: 169.2215
Iter 250/500 training loss = 0.203, time = 0.0708, time for 50 iter: 169.9609
Iter 300/500 training loss = 0.199, time = 0.0841, time for 50 iter: 171.6177
Iter 350/500 training loss = 0.196, time = 0.0756, time for 50 iter: 171.5824
Iter 400/500 training loss = 0.198, time = 0.0841, time for 50 iter: 169.9601
Iter 450/500 training loss = 0.190, time = 0.0919, time for 50 iter: 170.5116
------------------------------------
epoch 4 total training loss = 0.198
Total epoch time = 1705.01
------------------------------------
Init worker 0 with seed 473600010
Init worker 1 with seed 473600011
Init worker 2 with seed 473600012
Init worker 3 with seed 473600013
Init worker 4 with seed 473600014
Init worker 5 with seed 473600015
Iter 50 val loss = 0.243 , time = 0.08
------------------------------------
total val loss = 0.263
total traslation error: 9.288529443359375 cm
total rotation error: 2.000977370452881 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e4_0.263.tar
This is 5-th epoch
Init worker 0 with seed 473600110
Init worker 1 with seed 473600111
Init worker 2 with seed 473600112
Init worker 3 with seed 473600113
Init worker 4 with seed 473600114
Init worker 5 with seed 473600115
Iter 50/500 training loss = 0.197, time = 0.0756, time for 50 iter: 197.7204
Iter 100/500 training loss = 0.191, time = 0.0873, time for 50 iter: 167.7220
Iter 150/500 training loss = 0.184, time = 0.0818, time for 50 iter: 167.8442
Iter 200/500 training loss = 0.189, time = 0.0819, time for 50 iter: 168.7251
Iter 250/500 training loss = 0.183, time = 0.0789, time for 50 iter: 170.6801
Iter 300/500 training loss = 0.186, time = 0.0892, time for 50 iter: 169.1350
Iter 350/500 training loss = 0.185, time = 0.0794, time for 50 iter: 167.5725
Iter 400/500 training loss = 0.179, time = 0.0824, time for 50 iter: 167.8623
Iter 450/500 training loss = 0.184, time = 0.0785, time for 50 iter: 169.8682
------------------------------------
epoch 5 total training loss = 0.185
Total epoch time = 1693.51
------------------------------------
Init worker 0 with seed 473600110
Init worker 1 with seed 473600111
Init worker 2 with seed 473600112
Init worker 3 with seed 473600113
Init worker 4 with seed 473600114
Init worker 5 with seed 473600115
Iter 50 val loss = 0.237 , time = 0.07
------------------------------------
total val loss = 0.256
total traslation error: 8.156616888427735 cm
total rotation error: 1.9683987014770508 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e5_0.256.tar
This is 6-th epoch
Init worker 0 with seed 473600210
Init worker 1 with seed 473600211
Init worker 2 with seed 473600212
Init worker 3 with seed 473600213
Init worker 4 with seed 473600214
Init worker 5 with seed 473600215
Iter 50/500 training loss = 0.183, time = 0.0958, time for 50 iter: 198.7437
Iter 100/500 training loss = 0.174, time = 0.0851, time for 50 iter: 171.4105
Iter 150/500 training loss = 0.171, time = 0.0837, time for 50 iter: 168.9644
Iter 200/500 training loss = 0.172, time = 0.0756, time for 50 iter: 168.5503
Iter 250/500 training loss = 0.172, time = 0.0821, time for 50 iter: 169.1017
Iter 300/500 training loss = 0.175, time = 0.0806, time for 50 iter: 169.3709
Iter 350/500 training loss = 0.173, time = 0.0802, time for 50 iter: 169.8961
Iter 400/500 training loss = 0.170, time = 0.0823, time for 50 iter: 168.7646
Iter 450/500 training loss = 0.169, time = 0.0796, time for 50 iter: 167.7028
------------------------------------
epoch 6 total training loss = 0.172
Total epoch time = 1698.46
------------------------------------
Init worker 0 with seed 473600210
Init worker 1 with seed 473600211
Init worker 2 with seed 473600212
Init worker 3 with seed 473600213
Init worker 4 with seed 473600214
Init worker 5 with seed 473600215
Iter 50 val loss = 0.260 , time = 0.09
------------------------------------
total val loss = 0.278
total traslation error: 8.969186444091797 cm
total rotation error: 2.1435550834655763 °
------------------------------------
This is 7-th epoch
Init worker 0 with seed 473600310
Init worker 1 with seed 473600311
Init worker 2 with seed 473600312
Init worker 3 with seed 473600313
Init worker 4 with seed 473600314
Init worker 5 with seed 473600315
Iter 50/500 training loss = 0.167, time = 0.0745, time for 50 iter: 200.6107
Iter 100/500 training loss = 0.158, time = 0.0816, time for 50 iter: 170.9561
Iter 150/500 training loss = 0.162, time = 0.0878, time for 50 iter: 170.7358
Iter 200/500 training loss = 0.161, time = 0.0837, time for 50 iter: 168.9485
Iter 250/500 training loss = 0.166, time = 0.0826, time for 50 iter: 169.1728
Iter 300/500 training loss = 0.159, time = 0.0825, time for 50 iter: 171.7608
Iter 350/500 training loss = 0.159, time = 0.0810, time for 50 iter: 170.4023
Iter 400/500 training loss = 0.164, time = 0.0815, time for 50 iter: 169.9377
Iter 450/500 training loss = 0.160, time = 0.0923, time for 50 iter: 169.7999
------------------------------------
epoch 7 total training loss = 0.161
Total epoch time = 1706.61
------------------------------------
Init worker 0 with seed 473600310
Init worker 1 with seed 473600311
Init worker 2 with seed 473600312
Init worker 3 with seed 473600313
Init worker 4 with seed 473600314
Init worker 5 with seed 473600315
Iter 50 val loss = 0.217 , time = 0.07
------------------------------------
total val loss = 0.245
total traslation error: 9.223411486816406 cm
total rotation error: 1.8483501220703125 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e7_0.245.tar
This is 8-th epoch
Init worker 0 with seed 473600410
Init worker 1 with seed 473600411
Init worker 2 with seed 473600412
Init worker 3 with seed 473600413
Init worker 4 with seed 473600414
Init worker 5 with seed 473600415
Iter 50/500 training loss = 0.154, time = 0.0789, time for 50 iter: 198.6711
Iter 100/500 training loss = 0.148, time = 0.0805, time for 50 iter: 170.5089
Iter 150/500 training loss = 0.153, time = 0.0731, time for 50 iter: 169.0068
Iter 200/500 training loss = 0.151, time = 0.0825, time for 50 iter: 168.0957
Iter 250/500 training loss = 0.148, time = 0.0709, time for 50 iter: 171.9560
Iter 300/500 training loss = 0.141, time = 0.0733, time for 50 iter: 167.6758
Iter 350/500 training loss = 0.146, time = 0.0825, time for 50 iter: 169.7885
Iter 400/500 training loss = 0.152, time = 0.0843, time for 50 iter: 171.2606
Iter 450/500 training loss = 0.142, time = 0.0786, time for 50 iter: 169.8654
------------------------------------
epoch 8 total training loss = 0.148
Total epoch time = 1702.95
------------------------------------
Init worker 0 with seed 473600410
Init worker 1 with seed 473600411
Init worker 2 with seed 473600412
Init worker 3 with seed 473600413
Init worker 4 with seed 473600414
Init worker 5 with seed 473600415
Iter 50 val loss = 0.217 , time = 0.07
------------------------------------
total val loss = 0.230
total traslation error: 8.77969931640625 cm
total rotation error: 1.7504227100372314 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e8_0.230.tar
This is 9-th epoch
Init worker 0 with seed 473600510
Init worker 1 with seed 473600511
Init worker 2 with seed 473600512
Init worker 3 with seed 473600513
Init worker 4 with seed 473600514
Init worker 5 with seed 473600515
Iter 50/500 training loss = 0.144, time = 0.0717, time for 50 iter: 198.3460
Iter 100/500 training loss = 0.140, time = 0.0779, time for 50 iter: 168.1016
Iter 150/500 training loss = 0.138, time = 0.0774, time for 50 iter: 169.5736
Iter 200/500 training loss = 0.134, time = 0.0895, time for 50 iter: 169.7382
Iter 250/500 training loss = 0.141, time = 0.0855, time for 50 iter: 168.0928
Iter 300/500 training loss = 0.128, time = 0.0831, time for 50 iter: 168.1239
Iter 350/500 training loss = 0.134, time = 0.0782, time for 50 iter: 168.1958
Iter 400/500 training loss = 0.127, time = 0.0762, time for 50 iter: 167.0477
Iter 450/500 training loss = 0.135, time = 0.0883, time for 50 iter: 170.2078
------------------------------------
epoch 9 total training loss = 0.135
Total epoch time = 1692.26
------------------------------------
Init worker 0 with seed 473600510
Init worker 1 with seed 473600511
Init worker 2 with seed 473600512
Init worker 3 with seed 473600513
Init worker 4 with seed 473600514
Init worker 5 with seed 473600515
Iter 50 val loss = 0.215 , time = 0.08
------------------------------------
total val loss = 0.225
total traslation error: 9.060395455932618 cm
total rotation error: 1.6942999938964844 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e9_0.225.tar
This is 10-th epoch
Init worker 0 with seed 473600610
Init worker 1 with seed 473600611
Init worker 2 with seed 473600612
Init worker 3 with seed 473600613
Init worker 4 with seed 473600614
Init worker 5 with seed 473600615
Iter 50/500 training loss = 0.133, time = 0.0813, time for 50 iter: 197.6031
Iter 100/500 training loss = 0.127, time = 0.0869, time for 50 iter: 168.5423
Iter 150/500 training loss = 0.121, time = 0.0803, time for 50 iter: 170.5257
Iter 200/500 training loss = 0.125, time = 0.0747, time for 50 iter: 170.3401
Iter 250/500 training loss = 0.128, time = 0.0811, time for 50 iter: 169.2756
Iter 300/500 training loss = 0.123, time = 0.0833, time for 50 iter: 169.8760
Iter 350/500 training loss = 0.121, time = 0.0823, time for 50 iter: 170.8864
Iter 400/500 training loss = 0.123, time = 0.0824, time for 50 iter: 168.6379
Iter 450/500 training loss = 0.118, time = 0.0748, time for 50 iter: 169.2392
------------------------------------
epoch 10 total training loss = 0.124
Total epoch time = 1699.64
------------------------------------
Init worker 0 with seed 473600610
Init worker 1 with seed 473600611
Init worker 2 with seed 473600612
Init worker 3 with seed 473600613
Init worker 4 with seed 473600614
Init worker 5 with seed 473600615
Iter 50 val loss = 0.205 , time = 0.08
------------------------------------
total val loss = 0.219
total traslation error: 8.283078152465821 cm
total rotation error: 1.6705151374816896 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e10_0.219.tar
This is 11-th epoch
Init worker 0 with seed 473600710
Init worker 1 with seed 473600711
Init worker 2 with seed 473600712
Init worker 3 with seed 473600713
Init worker 4 with seed 473600714
Init worker 5 with seed 473600715
Iter 50/500 training loss = 0.117, time = 0.0776, time for 50 iter: 196.5879
Iter 100/500 training loss = 0.114, time = 0.0766, time for 50 iter: 167.1262
Iter 150/500 training loss = 0.114, time = 0.0869, time for 50 iter: 169.1764
Iter 200/500 training loss = 0.116, time = 0.0818, time for 50 iter: 170.3181
Iter 250/500 training loss = 0.116, time = 0.0979, time for 50 iter: 169.8199
Iter 300/500 training loss = 0.112, time = 0.0732, time for 50 iter: 169.6948
Iter 350/500 training loss = 0.114, time = 0.0901, time for 50 iter: 169.8197
Iter 400/500 training loss = 0.113, time = 0.0850, time for 50 iter: 169.7523
Iter 450/500 training loss = 0.109, time = 0.0737, time for 50 iter: 168.6678
------------------------------------
epoch 11 total training loss = 0.113
Total epoch time = 1696.06
------------------------------------
Init worker 0 with seed 473600710
Init worker 1 with seed 473600711
Init worker 2 with seed 473600712
Init worker 3 with seed 473600713
Init worker 4 with seed 473600714
Init worker 5 with seed 473600715
Iter 50 val loss = 0.159 , time = 0.08
------------------------------------
total val loss = 0.162
total traslation error: 7.818414877319336 cm
total rotation error: 1.1987394687652588 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e11_0.162.tar
This is 12-th epoch
Init worker 0 with seed 473600810
Init worker 1 with seed 473600811
Init worker 2 with seed 473600812
Init worker 3 with seed 473600813
Init worker 4 with seed 473600814
Init worker 5 with seed 473600815
Iter 50/500 training loss = 0.109, time = 0.0797, time for 50 iter: 196.8678
Iter 100/500 training loss = 0.102, time = 0.0949, time for 50 iter: 169.4639
Iter 150/500 training loss = 0.104, time = 0.0811, time for 50 iter: 169.5556
Iter 200/500 training loss = 0.098, time = 0.0745, time for 50 iter: 169.6406
Iter 250/500 training loss = 0.105, time = 0.0817, time for 50 iter: 168.1305
Iter 300/500 training loss = 0.100, time = 0.0837, time for 50 iter: 168.9843
Iter 350/500 training loss = 0.102, time = 0.0869, time for 50 iter: 168.2758
Iter 400/500 training loss = 0.100, time = 0.0814, time for 50 iter: 169.0126
Iter 450/500 training loss = 0.097, time = 0.0866, time for 50 iter: 170.5624
------------------------------------
epoch 12 total training loss = 0.101
Total epoch time = 1697.58
------------------------------------
Init worker 0 with seed 473600810
Init worker 1 with seed 473600811
Init worker 2 with seed 473600812
Init worker 3 with seed 473600813
Init worker 4 with seed 473600814
Init worker 5 with seed 473600815
Iter 50 val loss = 0.180 , time = 0.08
------------------------------------
total val loss = 0.184
total traslation error: 6.180310234069824 cm
total rotation error: 1.4204925193786622 °
------------------------------------
This is 13-th epoch
Init worker 0 with seed 473600910
Init worker 1 with seed 473600911
Init worker 2 with seed 473600912
Init worker 3 with seed 473600913
Init worker 4 with seed 473600914
Init worker 5 with seed 473600915
Iter 50/500 training loss = 0.101, time = 0.0763, time for 50 iter: 199.4352
Iter 100/500 training loss = 0.092, time = 0.0722, time for 50 iter: 169.4119
Iter 150/500 training loss = 0.095, time = 0.0867, time for 50 iter: 168.8112
Iter 200/500 training loss = 0.092, time = 0.0941, time for 50 iter: 170.2274
Iter 250/500 training loss = 0.098, time = 0.0824, time for 50 iter: 168.5601
Iter 300/500 training loss = 0.094, time = 0.0837, time for 50 iter: 172.0079
Iter 350/500 training loss = 0.093, time = 0.0850, time for 50 iter: 170.2122
Iter 400/500 training loss = 0.093, time = 0.0879, time for 50 iter: 168.2759
Iter 450/500 training loss = 0.090, time = 0.0789, time for 50 iter: 168.9053
------------------------------------
epoch 13 total training loss = 0.094
Total epoch time = 1702.98
------------------------------------
Init worker 0 with seed 473600910
Init worker 1 with seed 473600911
Init worker 2 with seed 473600912
Init worker 3 with seed 473600913
Init worker 4 with seed 473600914
Init worker 5 with seed 473600915
Iter 50 val loss = 0.165 , time = 0.09
------------------------------------
total val loss = 0.152
total traslation error: 6.457623918151856 cm
total rotation error: 1.1478382831573486 °
------------------------------------
Model saved as ./checkpoints/kitti/odom/val_seq_54/models/checkpoint_r5.00_t0.50_e13_0.152.tar
full training time = 8.09 HR
INFO - LCCNet - Result: 6.457623918151856
INFO - LCCNet - Completed after 8:05:11
```

</details>