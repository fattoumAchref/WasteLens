# WasteVision – Real-time Waste Detection & Classification

**WasteLens** is an AI-powered smart waste management system. It is trained to detect and classify **7 types of waste** in real-time, track objects across frames, and suggest potential products from each waste type. The system can integrate with drones to generate **heatmaps** highlighting nearby waste for environmental monitoring.

---

## Features

- ✅ Real-time waste detection and classification  
- ✅ Tracking of multiple waste objects with unique IDs  
- ✅ Heatmap visualization for nearby waste (drone support)  
- ✅ Suggests potential products from detected waste types  
- ✅ Trained on YOLOv11 (640x640) for accurate detection  
- ✅ Compatible with images, videos, and webcam input  

---

## Waste Categories

The model recognizes **7 waste types**:

1. Plastic  
2. Glass  
3. Paper  
4. aluminium
5. cardboard  
6. Wood  
7. waste  

---

## Demo

![WasteLens Demo](demo/demo_image.jpg)  
*Example of real-time detection with bounding boxes and heatmap overlay*

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/fattoumAchref/WasteLens
cd WasteLens

2. Create a conda environment:

conda create -n wastevision python=3.10 -y
conda activate wastevision

3. Install required packages:
pip install -r requirements.txt
