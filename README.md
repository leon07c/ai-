# AI Future Directions --- Pioneering Tomorrow's AI Innovations

This repository contains the full submission for the AI Future
Directions assignment, including theoretical analysis, an Edge AI
prototype, an AI-driven IoT agriculture concept, and a final project
report.

## 📁 Contents

-   `edge_recycle.ipynb` --- Model training notebook\
-   `raspi_infer.py` --- Raspberry Pi inference script\
-   `model_dynamic_quant.tflite` --- Quantized TFLite model\
-   `docs/` --- Diagrams and architecture visuals\
-   `reports/AI_Future_Directions_Report.pdf` --- Main project report\
-   `README.md` --- Project overview

------------------------------------------------------------------------

## 🧠 Part 1 --- Theoretical Analysis

### **Q1: Edge AI vs Cloud AI**

Edge AI processes data locally on-device, reducing latency and improving
privacy.\
Example: autonomous drones performing onboard computer vision.

### **Q2: Quantum AI vs Classical AI**

Quantum AI leverages superposition and entanglement to accelerate
complex optimization tasks.\
Industries benefiting: logistics, finance, telecommunications, energy.

------------------------------------------------------------------------

## 🛠️ Part 2 --- Practical Implementation

### **Task 1: Edge AI Prototype**

A lightweight MobileNetV2 model was trained to classify recyclable
materials, converted to TensorFlow Lite, quantized, and tested on a
Raspberry Pi.

### **Task 2: AI-Driven IoT Smart Agriculture System**

A conceptual smart farming system with: - Soil moisture, temperature,
humidity, pH, EC, PAR sensors\
- NDVI image inputs\
- LSTM + CNN hybrid model for yield prediction\
- Complete IoT → Edge → Cloud data flow pipeline

------------------------------------------------------------------------

## 🚀 Deployment Steps

1.  Install dependencies on Raspberry Pi\
2.  Transfer `.tflite` model + inference script\
3.  Run real-time classification using OpenCV

------------------------------------------------------------------------

## 📄 Full Report

See: `/reports/AI_Future_Directions_Report.pdf`

------------------------------------------------------------------------

## 🛠️ Technologies Used

TensorFlow • TensorFlow Lite • Python • Raspberry Pi • OpenCV •
ReportLab
