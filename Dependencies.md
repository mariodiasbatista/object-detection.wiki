# YOLO Dependencies
Yolo has some dependencies that are required for optimal results:
* System with GPU is essential to train and to optimal inference, strongly recommend  NVIDIA GPU(check this info about GPU) because is fully supported by PyTorch another dependency of this project
* We can use CPU just for inference but the response time will take more time. 
* Python the programming language with easy access to several libraries like PyTorch, TensorFlow, OpenCV, Ultralytics 
 (this demo will be using python to the training and inference, but we could use the bash script to direct access to YOLO command )
 * Ultralytics package is an all-in-one Python library developed by Ultralytics that provides tools for training, validating, and deploying YOLO
 * PyTorch, a popular deep learning library
 * CUDA is a parallel computing platform and programming model developed by NVIDIA that lets you run code on NVIDIA GPUs providing the full power of the 
   GPU for what is intended, this is important for training and inference

# Dependencies Installation
With this script you will check if we have all dependencies installed.
[https://github.com/mariodiasbatista/object-detection/blob/main/dependency_check.sh](https://github.com/mariodiasbatista/object-detection/blob/main/dependency_check.sh)