# Compile own OpenCV Library
Reference from [here](https://github.com/opencv/opencv_contrib)

1. start cmake-gui  
![step1](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step1.png)
2. select the opencv source code folder and the folder where binaries will be built (the 2 upper forms of the interface)  
![step2](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step2.png)
3. select your compile environment  
![step3](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step3.png)
4. press the configure button. you will see all the opencv build parameters in the central interface

5. browse the parameters and look for the form called OPENCV_EXTRA_MODULES_PATH (use the search form to focus rapidly on it)
6. complete this OPENCV_EXTRA_MODULES_PATH by the proper pathname to the <opencv_contrib>/modules value using its browse button.  
![step6](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step6.png)

7. press the configure button again  
![step7](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step7.png)

8. check `Build_opencv_tracking`,the project need this module
9. Generate & Open Project  
![step9](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step9.png)

10. Build **INSTALL** ,and change Debug->Release,then build **INSTALL** again  
![step10](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step10.png)

11. Add New Environment Variable   
![step11](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step11.png)
12. Edit environment variable **Path**  
`...;C:\opencv\build\x64\vc14\bin`   
![step12](https://raw.githubusercontent.com/Austinsuyoyo/ObjectTrackingInMFC/master/image/step12.png)

13. Done!