Make own OpenCV with CMAKE
![](https://i.imgur.com/5ZnXQlc.png)
CMakeLists.txt
![](https://i.imgur.com/yXGMKIF.png)
![](https://i.imgur.com/vXn9fe8.png)
opencv_contrib source code
https://github.com/opencv/opencv_contrib
1.start cmake-gui
2.select the opencv source code folder and the folder where binaries will be built (the 2 upper forms of the interface)
3.press the configure button. you will see all the opencv build parameters in the central interface
4.browse the parameters and look for the form called OPENCV_EXTRA_MODULES_PATH (use the search form to focus rapidly on it)
5.complete this OPENCV_EXTRA_MODULES_PATH by the proper pathname to the <opencv_contrib>/modules value using its browse button.
![](https://i.imgur.com/2bcsh84.png)

6.press the configure button followed by the generate button (the first time, you will be asked which makefile style to use)
![](https://i.imgur.com/jpyo31v.png)

7.build the opencv core with the method you chose (make and make install if you chose Unix makfile at step 6)
8.to run, linker flags to contrib modules will need to be added to use them in your code/IDE. For example to use the aruco module, "-lopencv_aruco" flag will be added.
9.![](https://i.imgur.com/1CfuNlQ.png)
![](https://i.imgur.com/8Wvf1uo.jpg)
https://github.com/lenlen/opencv/blob/tracking_api/samples/cpp/tracker.cpp
![](https://i.imgur.com/1zwuCCb.png)
我建的
![](https://i.imgur.com/nuzBEf5.png)
原本的
![](https://i.imgur.com/lKh7L3P.png)
![](https://i.imgur.com/g1wjEFW.png)
![](https://i.imgur.com/eHk8lEu.png)
