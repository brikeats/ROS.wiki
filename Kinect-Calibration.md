Start kinect with `roslaunch openni_launch openni.launch` and `rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.029 image:=/camera/rgb/image_raw camera:=/camera/rgb/` where the `--size` is the number of inside corners in the grid, and `--square` is in meters.

Mine currently reads

```
# oST version 5.0 parameters


[image]

width
640

height
480

[narrow_stereo]

camera matrix
521.668320 0.000000 317.104249
0.000000 522.456474 249.426353
0.000000 0.000000 1.000000

distortion
0.164568 -0.313605 0.001264 0.000671 0.000000

rectification
1.000000 0.000000 0.000000
0.000000 1.000000 0.000000
0.000000 0.000000 1.000000

projection
530.417358 0.000000 316.870829 0.000000
0.000000 532.708130 249.372112 0.000000
0.000000 0.000000 1.000000 0.000000
```