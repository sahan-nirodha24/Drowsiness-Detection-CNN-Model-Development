# Drowsiness Detection System

A real-time AI system designed to detect driver drowsiness using computer vision and deep learning. This project leverages **Transfer Learning (MobileNetV2)** to achieve high accuracy and performance.

## 🌟 Features

*   **CNN-Hybrid Logic**: Combines **MobileNetV2** accuracy with **Geometric Safety Checks**.
*   **Real-Time Detection**: Analyzes video feed instantly using OpenCV.
*   **Smart Alerts**:
    *   **Geometric Priority**: Immediately alerts if eyes remain closed for ~1-2 seconds (10 frames).
    *   **Model Intelligence**: Detects subtle drowsy signs (half-closed eyes) using the CNN.
    *   **Flow Control**: Includes **5s Warmup** and **3s Cooldown** to prevent spam.
    *   **Audio**: Beeps and Voice Commands ("Wake up!", "Your eyes are open").
*   **Visual Feedback**:
    *   **Red Box**: Alert state (Drowsy).
    *   **Green Box**: Safe state (Active).
    *   **Yellow Boxes**: Visual confirmation of eye tracking.

## 🛠️ Prerequisites

Ensure you have Python 3.9+ installed. You will need the following libraries:

*   TensorFlow
*   OpenCV (`opencv-python`)
*   Numpy
*   Matplotlib & Seaborn (for training analysis)
*   Pyttsx3 (for voice alerts)
*   Winsound (Built-in on Windows)

## 🚀 Installation

1.  **Clone/Download** this repository.
2.  **Install Dependencies**:
    ```bash
    pip install tensorflow opencv-python numpy matplotlib seaborn pandas pyttsx3
    ```

## 📖 Usage

### 1. Model Training
If you want to retrain the model or improve accuracy:
1.  Open **`Drowsiness_Detection_Training.ipynb`** in Jupyter Notebook.
2.  Run all cells.
3.  This will perform:
    *   **Data Preparation**: Splitting and augmenting images.
    *   **Phase 1 Training**: Training the classifier head (30 Epochs).
    *   **Phase 2 Fine-Tuning**: Deep training of the MobileNet layers (100 Epochs).
4.  The trained model will be saved to `Models/drowsiness_model_mobilenet.h5`.

### 2. Real-Time Detection
To run the detection system:
1.  Connect a webcam.
2.  Run the application script:
    ```bash
    python drowsiness_app.py
    ```

## 🎮 Controls

| Key | Action |
| :--- | :--- |
| **`q`** | **Quit** the application. |
| **`i`** | **Invert Logic**. Use this if the system correctly detects your face but thinks "Open Eyes" means "Drowsy" (swaps the label interpretation). |

## 📂 Project Structure

*   `Drowsiness_Detection_Training.ipynb` - Main notebook for data analysis and model training.
*   `drowsiness_app.py` - The real-time camera application script.
*   `Models/` - Stores the saved `.h5` models.
*   `Processed_Dataset/` - Contains the categorized Train/Val/Test images.

---
*Built with TensorFlow & OpenCV*
