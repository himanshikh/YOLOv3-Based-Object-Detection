# YOLOv3-Based-Object-Detection

## Overview
This project implements an image-based object detection system using a pre-trained YOLOv3 model. The application detects multiple objects in a given image, filters overlapping detections using Non-Max Suppression (NMS), and visualizes the final results with bounding boxes and class labels.

YOLOv3 is a fast and accurate single-stage object detector trained on the COCO dataset, making it suitable for real-world object detection tasks.

## Features
- Object detection using pre-trained YOLOv3 model
- Image preprocessing using blob conversion
- Detection of multiple object classes from the COCO dataset
- Confidence thresholding and Non-Max Suppression (NMS)
- Visualization of bounding boxes and class labels on images

## Tech Stack
- Python
- OpenCV (DNN module)
- YOLOv3
- COCO Dataset
- Computer Vision

## Install Dependencies
pip install opencv-python numpy

## How It Works
- Loads the pre-trained YOLOv3 network using OpenCV’s DNN module.
- Loads class labels from the COCO dataset.
- Reads an input image and converts it into a blob compatible with YOLOv3.
- Performs a forward pass through the network to obtain detections.
- Extracts bounding boxes, confidence scores, and class IDs.
- Applies Non-Max Suppression (NMS) to remove overlapping and weak detections.
- Draws final bounding boxes and class labels on the image.

## Output
- Input image with:
- Detected object bounding boxes
- Class labels
- Confidence scores

## Applications
- Image-based object recognition
- Traffic and pedestrian analysis
- Surveillance systems
- Smart city applications
- Computer vision learning and experimentation

## Future Enhancements
- Support for real-time video detection
- Integration with webcam or video files
- Model upgrade to YOLOv4/YOLOv8
- Custom dataset training
