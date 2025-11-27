# 🔍 Text Extractor for Images

> Extract text from images using OCR technology with advanced image preprocessing techniques

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![Tesseract](https://img.shields.io/badge/Tesseract-OCR-4B8BBE?style=for-the-badge)](https://github.com/tesseract-ocr/tesseract)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)

## 📖 Overview

This project demonstrates how to extract text from images using **Tesseract OCR** combined with **OpenCV** image processing techniques. It provides a comprehensive workflow for handling various image qualities and formats, making text extraction more accurate and reliable.

![Sample](sample.png)

## ✨ Features

- 📷 **Image Loading** — Load images from local files or URLs
- 🔤 **Text Extraction** — Extract text using Tesseract OCR with custom configurations
- 🧹 **Text Cleaning** — Remove unwanted symbols and characters from extracted text
- 🎨 **Image Preprocessing** — Multiple OpenCV transformations for better OCR accuracy:
  - Grayscale conversion
  - Noise removal
  - Thresholding (Otsu's method)
  - Erosion
  - Morphological operations
  - Canny edge detection
- 🎯 **Word Detection** — Identify and highlight specific words with bounding boxes

## 🛠️ Installation

### Prerequisites

1. **Install Tesseract OCR** on your system:

   - **macOS**: `brew install tesseract`
   - **Ubuntu/Debian**: `sudo apt-get install tesseract-ocr`
   - **Windows**: Download from [UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki)

2. **Install Python dependencies**:

```bash
pip install pytesseract opencv-python pillow numpy requests
```

### Setup

1. Clone the repository:

```bash
git clone https://github.com/tobisamcode/images-text-extractor.git
cd images-text-extractor
```

2. Configure Tesseract path (if needed):

```python
import pytesseract
pytesseract.pytesseract.tesseract_cmd = '/usr/local/bin/tesseract'  # Update with your path
```

## 🚀 Usage

### Basic Text Extraction

```python
from PIL import Image
import pytesseract

# Load image
image = Image.open('sample.png')

# Extract text
custom_config = r'-l eng --oem 3 --psm 6'
text = pytesseract.image_to_string(image, config=custom_config)
print(text)
```

### Image Preprocessing for Better Accuracy

```python
import cv2
import numpy as np

# Read image
image = cv2.imread('sample.png')

# Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply thresholding
thresh = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)[1]

# Extract text from preprocessed image
text = pytesseract.image_to_string(thresh)
```

### Highlight Specific Words

```python
from pytesseract import Output

img = cv2.imread('sample.png')
d = pytesseract.image_to_data(img, output_type=Output.DICT)

keyword = 'bold'
n_boxes = len(d['text'])

for i in range(n_boxes):
    if d['text'][i] == keyword and int(d['conf'][i]) > 60:
        (x, y, w, h) = (d['left'][i], d['top'][i], d['width'][i], d['height'][i])
        img = cv2.rectangle(img, (x-3, y-3), (x+w+3, y+h+3), (0, 255, 0), 2)
```

## 📁 Project Structure

```
Text-Extractor-for-Images/
├── Text Extraction From Images.ipynb  # Main Jupyter notebook
├── eng.traineddata                     # Tesseract language data
├── sample.png                          # Sample test image
└── README.md                           # Documentation
```

## 🔧 Image Transformation Techniques

| Technique         | Description                           | Use Case                   |
| ----------------- | ------------------------------------- | -------------------------- |
| **Grayscale**     | Converts image to single channel      | Reduces complexity         |
| **Noise Removal** | Median blur filtering                 | Removes image artifacts    |
| **Thresholding**  | Binary conversion using Otsu's method | Enhances text contrast     |
| **Erosion**       | Shrinks foreground objects            | Removes thin noise lines   |
| **Morphology**    | Opening operation                     | Removes small bright spots |
| **Canny Edge**    | Edge detection algorithm              | Detects text boundaries    |

## 📝 Configuration Options

Tesseract OCR supports various configuration options:

- `--oem`: OCR Engine Mode (0-3)

  - `0` = Legacy engine only
  - `1` = Neural nets LSTM engine only
  - `2` = Legacy + LSTM engines
  - `3` = Default (auto)

- `--psm`: Page Segmentation Mode (0-13)
  - `6` = Assume uniform block of text (recommended for most cases)
  - `3` = Fully automatic page segmentation

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/tobisamcode">tobisamcode</a>
</p>
