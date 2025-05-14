# Script
For the installation of YOLO first check if all dependencies are ok [here](https://github.com/mariodiasbatista/object-detection/wiki/Dependencies) .

After all dependencies installed run the python script 
https://github.com/mariodiasbatista/object-detection/blob/main/yolo_install.py
this will install official library maintained by Ultralytics for running YOLO models.

After the installation is finished we are good to go. 

# Detection Test
A good way to check if its all ok to inference is to execute this python script 
https://github.com/mariodiasbatista/object-detection/blob/main/test_yolo_detection.py
this will run YOLO on the image https://github.com/mariodiasbatista/object-detection/blob/main/test_detector.jpg 
and the expectation is to detect the men and the dog on the image, if the output of the detection is as expected the detection is working.