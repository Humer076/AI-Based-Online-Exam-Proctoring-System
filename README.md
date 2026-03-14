# AI-Based Examination Proctoring System

An AI-powered online exam proctoring system that monitors candidates during online examinations using computer vision and machine learning techniques. The system detects suspicious activities such as multiple faces, abnormal gaze direction, and unauthorized objects in real time.

## Features

- Multi-face detection using YOLOv8
- Gaze tracking using Mediapipe
- Suspicious object detection
- Real-time monitoring dashboard
- Secure user session tracking
- Proctoring log storage and analysis

## Technologies Used

- Python
- YOLOv8
- Mediapipe
- React.js
- Node.js
- OpenCV
- SQL Database

## Model Performance

- Achieved **87.2% accuracy** on a custom dataset of **576 images**.

## System Architecture

The system captures webcam video during an examination and processes it in real time using AI models to detect suspicious behaviors. The backend stores logs and session data while the frontend provides a monitoring interface for administrators.

## Installation

Clone the repository:

```bash
git clone https://github.com/Humer076/AI-Based-Online-Exam-Proctoring-System.git
