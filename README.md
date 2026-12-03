# MSBA503-Computer-Vision
Comparative analysis of deep learning algorithms for object detection and image feature extraction.
# MSBA503-Computer-Vision

## Project Overview

This project compares two deep learning models for object detection using 10 images collected from Pexels.

## Models Used

- YOLOv8
- Faster R-CNN

Both models use a 50% confidence threshold and run on the CPU.

## Libraries Used

- Ultralytics
- PyTorch
- Torchvision
- OpenCV
- NumPy
- Pandas
- Pillow

## Image Requirements

Download 10 JPG images from https://www.pexels.com/.

The images should contain recognizable objects such as animals, people, vehicles, furniture, food, and household items.

## Instructions

1. Open MSBA503_Object_Detection.ipynb in Google Colab.
2. Run the cells to install the required libraries and load the models.
3. Upload the 10 images when prompted.
4. Run the remaining cells to perform object detection and feature extraction.
5. Review the comparison and feature tables.

## Performance Comparison

The models are compared based on processing time, number of objects detected, and confidence scores.

## Additional Image Features

OpenCV and NumPy are used to calculate average brightness, average RGB values, and edge density.

## Output Files

- comparison.csv: Object detection comparison results.
- features.csv: Additional image feature extraction results.
