# Facial Emotion Detection Using Deep Learning

## Project Overview

Facial Emotion Detection is a Computer Vision and Deep Learning project that identifies human facial expressions from images and classifies them into different emotion categories using a Convolutional Neural Network (CNN).

The project uses the FER-2013 dataset to train and evaluate a machine learning model for facial emotion recognition.

## Objectives

- Detect human facial expressions using computer vision.
- Classify facial images into seven emotion categories.
- Apply image preprocessing techniques.
- Develop and train a CNN-based deep learning model.
- Evaluate model performance using appropriate metrics.

## Emotion Categories

The model works with seven emotion classes:

1. Angry
2. Disgust
3. Fear
4. Happy
5. Neutral
6. Sad
7. Surprise

## Dataset

**FER-2013 (Facial Expression Recognition 2013)**

The dataset contains grayscale facial images with a resolution of 48 × 48 pixels.

Dataset classes:
- Angry
- Disgust
- Fear
- Happy
- Neutral
- Sad
- Surprise

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- OpenCV
- TensorFlow / Keras
- Scikit-learn
- Deep Learning (CNN)

## Project Workflow

1. Dataset loading
2. Data preprocessing
3. Exploratory Data Analysis (EDA)
4. Image normalization and preparation
5. CNN model development
6. Model training and validation
7. Model evaluation
8. Facial emotion prediction

## Model Architecture

The project explores a Convolutional Neural Network (CNN) consisting of:

- Convolutional layers
- ReLU activation
- Max Pooling layers
- Flatten layer
- Dense layers
- Output classification layer

## Project Structure

```text
face-emotion-detection/
│
├── face_emotion_detection.ipynb
├── README.md
└── dataset/
    └── FER-2013/
```

*The dataset folder is illustrative; the dataset may be loaded separately through Google Colab.*

## How to Run

### 1. Open Google Colab

Open the `face_emotion_detection.ipynb` notebook.

### 2. Install Dependencies

```python
!pip install numpy pandas matplotlib seaborn opencv-python tensorflow scikit-learn
```

### 3. Load the Dataset

Download or access the FER-2013 dataset and configure its path in the notebook.

### 4. Execute the Notebook

Run the notebook cells sequentially to preprocess the images, train the CNN model and evaluate predictions.

## Applications

- Facial expression recognition
- Human-computer interaction
- Computer vision research
- Emotion-related image analysis
- AI-based interactive applications

## Limitations

- Facial expressions do not always represent a person's actual emotional state.
- Prediction performance depends on dataset quality and model training.
- Lighting, image quality, facial orientation and occlusion can affect predictions.
- The system should not be used as a psychological or medical assessment tool.

## Future Enhancements

- Improve CNN architecture and model performance.
- Explore real-time webcam-based facial expression classification.
- Improve prediction robustness under different lighting conditions.
- Develop an interactive application for emotion recognition.

## Author

**Saranya S**

B.Tech – Computer Science and Engineering

## License

This project is intended for educational and research purposes.
