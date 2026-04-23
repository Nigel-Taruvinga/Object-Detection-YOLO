# Object Detection with YOLOv8

Real-time object detection using YOLOv8n (Ultralytics) with image upload and live webcam streaming. Includes confidence thresholding, class filtering, performance benchmarking, and a Gradio web interface.

## Live Demo

https://huggingface.co/spaces/NigelTaruvinga/yolo-object-detection

## Results

| Metric | Value |
|---|---|
| Model | YOLOv8n (nano) |
| Classes | 80 COCO classes |
| Mean latency (CPU) | ~131ms |
| Throughput (CPU) | ~7.6 FPS |
| Confidence range tested | 0.25 - 0.75 |

## Features

- Object detection on uploaded images with bounding boxes and confidence scores
- Real-time webcam detection streaming at 0.5 second intervals
- Confidence threshold slider to control detection sensitivity
- Class filtering to detect only specific object types
- Performance benchmarking across 20 inference runs
- Detection summary with class counts and latency
- Gradio web interface with image upload and live webcam tabs

## Tech Stack

Python, Ultralytics YOLOv8, OpenCV, Gradio, NumPy, Matplotlib, Pillow

## How to Run

1. Install dependencies:
   pip install ultralytics opencv-python gradio numpy matplotlib Pillow

2. Run all cells in Object_Detection.ipynb

3. Test images download automatically from Ultralytics

## Notebook Structure

1. Imports and model loading
2. Test image download
3. Detection with visualisation
4. Confidence threshold comparison
5. Performance benchmarking
6. Class filtering
7. Detection summary and analytics
8. Gradio app with image upload and webcam live streaming
9. Real-time webcam detection via OpenCV window

## Key Findings

- YOLOv8n achieves 7.6 FPS on CPU -- suitable for near real-time applications
- Lower confidence thresholds (0.25) work better for webcam due to lower image quality
- Class filtering significantly reduces false positives in specific use cases
- Mean latency of 131ms is consistent with CCTV and surveillance system requirements

## COCO Classes Supported

person, car, truck, bus, bicycle, motorcycle, dog, cat, chair, laptop, phone, bottle, and 68 more
