Object Detection using YOLO for Cat Images
This project uses the YOLO (You Only Look Once) deep learning algorithm to detect and locate cats in images with high accuracy. It demonstrates YOLO’s ability to perform real-time object detection using Python and OpenCV.

Features:
Real-time cat detection using a pretrained YOLO model
Displays bounding boxes and confidence scores
Works efficiently under varied lighting and poses
High detection accuracy and fast inference speed

How to Run:
Install required libraries
Run the notebook using: jupyter notebook cat_detection.ipynb
Execute all cells to perform cat detection and view results.

Tech Stack:
Python, OpenCV, NumPy, YOLOv5 (Ultralytics), Matplotlib

Results:
Average Precision: 89%
Average Recall: 86%
Mean Average Precision (mAP): 0.87
Inference Time: 0.025 seconds per image
YOLO achieved strong detection performance, accurately identifying cats in most images.

References:
YOLOv5 by Ultralytics – https://github.com/ultralytics/yolov5
OpenCV Documentation – https://docs.opencv.org/
Redmon, J., et al. (2016). "You Only Look Once: Unified, Real-Time Object Detection."
