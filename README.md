# MNIST AI Projects

A comprehensive machine learning project featuring CNN models for handwritten digit and letter recognition with interactive GUI applications.

## 📋 Project Overview

This project implements Convolutional Neural Networks (CNN) to recognize:
- **Handwritten Digits (0-9)** - MNIST dataset
- **Handwritten Letters (A-Z)** - A-Z Handwritten Data

The project includes both model training pipelines and interactive GUI applications for real-time testing.

## 🗂️ Project Structure

```
├── ML.ipynb                              # Main notebook with CNN training and testing
├── 94_character_TMNIST.csv.zip          # Extended MNIST dataset (88.8 MB)
├── A_Z Handwritten Data.csv.zip         # A-Z letters dataset (185.7 MB)
├── letters_model.keras                   # Pre-trained letter recognition model
├── mnist_model5.keras                    # Pre-trained digit recognition model
├── model_digits_and_letters.keras        # Combined model
└── README.md                             # Project documentation
```

## 🚀 Features

### 1. CNN Model Training
- **Architecture**: Multi-layer CNN with BatchNormalization and Dropout
- **Layers**: 3 Conv2D layers (32, 64, 128 filters) with MaxPooling
- **Regularization**: Dropout (0.5) and BatchNormalization
- **Optimizer**: AdamW with learning rate 1e-3
- **Data Augmentation**: Rotation (10 degrees)
- **Callbacks**: ModelCheckpoint and EarlyStopping

### 2. Interactive GUI Applications
- **Digit Recognition**: Draw digits (0-9) and get real-time predictions
- **Letter Recognition**: Draw letters (A-Z) and get real-time predictions
- **Visual Feedback**: Shows preprocessing steps and confidence scores
- **Matplotlib Integration**: Displays prediction probabilities for all classes

## 📦 Installation

### Prerequisites
```bash
pip install tensorflow pandas scikit-learn numpy pillow opencv-python matplotlib
```

### Required Libraries
- TensorFlow 2.x
- Pandas
- Scikit-learn
- NumPy
- Pillow (PIL)
- OpenCV (cv2)
- Matplotlib
- Tkinter (usually comes with Python)

## 💻 Usage

### Training Models

1. **Extract datasets**:
   ```bash
   unzip "94_character_TMNIST.csv.zip"
   unzip "A_Z Handwritten Data.csv.zip"
   ```

2. **Open Jupyter Notebook**:
   ```bash
   jupyter notebook ML.ipynb
   ```

3. **Run the training cells** to train the CNN model on letter recognition

### Using Pre-trained Models

The project includes ready-to-use models:
- `letters_model.keras` - Letter recognition (A-Z)
- `mnist_model5.keras` - Digit recognition (0-9)
- `model_digits_and_letters.keras` - Combined model

### Interactive GUI Testing

**For Digit Recognition:**
```python
# Run cell 1 in ML.ipynb
# This launches a GUI where you can draw digits
```

**For Letter Recognition:**
```python
# Run cell 3 in ML.ipynb
# This launches a GUI where you can draw letters
```

## 🎯 Model Performance

The CNN model achieves high accuracy through:
- **Data Normalization**: Pixel values scaled to [0, 1]
- **Image Preprocessing**: 28x28 grayscale images
- **One-Hot Encoding**: For multi-class classification
- **Train-Test Split**: 80-20 split with stratification
- **Validation Monitoring**: Real-time accuracy tracking

## 🖼️ GUI Features

### Preprocessing Pipeline
1. **Image Capture**: Captures drawn content from canvas
2. **Binary Conversion**: Converts to black/white
3. **Contour Detection**: Finds the drawn character
4. **Centering**: Centers the character in 28x28 grid
5. **Normalization**: Prepares for model input

### Visual Output
- Original drawn image
- Binary conversion result
- Cropped character
- Model input (28x28)
- Prediction confidence bar chart
- All class probabilities

## 📊 Datasets

### A-Z Handwritten Data
- **Size**: 372,450 samples
- **Classes**: 26 (A-Z)
- **Format**: 28x28 grayscale images
- **File**: `A_Z Handwritten Data.csv.zip`

### MNIST Extended
- **File**: `94_character_TMNIST.csv.zip`
- **Format**: CSV with pixel values

## 🔧 Technical Details

### CNN Architecture
```
Input (28x28x1)
    ↓
Conv2D(32) + BatchNorm + MaxPool
    ↓
Conv2D(64) + BatchNorm + MaxPool
    ↓
Conv2D(128) + MaxPool
    ↓
Flatten
    ↓
Dense(128) + Dropout(0.5)
    ↓
Dense(26/10) + Softmax
```

### Training Configuration
- **Batch Size**: 128
- **Epochs**: 15 (with early stopping)
- **Loss Function**: Categorical Crossentropy
- **Metrics**: Accuracy
- **Validation Split**: 20%

## 🎨 GUI Controls

- **Draw**: Click and drag to draw
- **Clear**: Reset canvas
- **Analyze**: Predict the drawn character
- **Visual Output**: Matplotlib window with detailed analysis

## 📝 Notes

- Models are saved in `.keras` format (TensorFlow 2.x)
- GUI requires display server (X11 on Linux, native on Windows/Mac)
- Image preprocessing includes center-of-mass alignment
- Confidence scores shown as percentages

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements.

## 📄 License

This project is open source and available for educational purposes.

## 👤 Author

Zaid Abu Samra

## 🔗 Repository

[https://github.com/ZaidAbuSamraa/MNIST-AI-PROJECTS](https://github.com/ZaidAbuSamraa/MNIST-AI-PROJECTS)
