# WPI LiDAR - Camera calibration toolbox

This toolbox is developed by Yecheng Lyu who is at WPI [Embedded Computing Lab](http://computing.wpi.edu/) to calibrate the LiDAR to camera transformation. This MATLAB based toolbox searches for corner points in the LiDAR frame sequence, request for annotation in the corresponding images and then estimates the transformation parameters using the generic algorithm. 

#### Features:
* It does need any checkerboard or a special object, the only thing needed is a piece of cardboard ( Amazon box is good enough ). 
* With a simple threshold filter typed in, the toolbox automatically detects the upper corner of the cardboard and search for the corresponding image. 
* To label the corner for each image you can simply click on the image and press Enter, that's it. 
* Calibration result is extracted in a common format. You can use the projection function in the toolbox or load it to other places.

The source code is released under an [MIT license](https://github.com/YechengLyu/WPI-LiDAR-Camera-Calibration-Toolbox/blob/master/LICENSE).

![WPI Embedded Computing Lab](http://computing.wpi.edu/public/images/chip.jpg)

# How to use
#### Before using the toolbox
Before applying the toolbox you need to record a rosbag containing the LiDAR and camera frames. Though a professional checkerboard is not in need, you still need a piece of cardboard with a distinguishable upper corner. In our test we rotated the checkerboard by 45&deg so that one of the corner is up to the sky.
