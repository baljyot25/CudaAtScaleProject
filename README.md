# Gaussian Filtering Project

## 📘 Overview

This project implements **Gaussian Filtering** using Python, OpenCV, and NumPy.  
Gaussian filtering is a widely used image-processing technique for:

- Reducing noise  
- Smoothing images  
- Pre-processing before edge detection or segmentation  
- Enhancing visual quality  

The script loads a `.tiff` image from the `input_images/` directory, applies a Gaussian blur with customizable parameters, and saves the filtered result into the `output_images/` folder.

---

## ✨ Key Features

- ✔️ Support for `.tiff` image formats  
- ✔️ Automatic grayscale handling  
- ✔️ Adjustable Gaussian kernel size and sigma values  
- ✔️ Simple and modular Python code  
- ✔️ Clear input/output directory structure  
- ✔️ Includes `run.sh` for automated execution  
- ✔️ Works with OpenCV’s optimized Gaussian filtering backend  

---

## 📁 Project Structure

```
CudaAtScaleProject
│
├── data/                # Additional data (if needed)
├── input_images/        # Place input .tiff images here
├── output_images/       # Output filtered images are saved here
│
├── HOW_TO_RUN.md        # Instructions for setup and execution
├── LICENSE              # Licensing information
├── main.py              # Main Python script for Gaussian filtering
├── Makefile             # Build automation (if using compiled components)
├── run.sh               # Helper script to run the project
└── README.md            # Documentation (this file)
```

---

## 🚀 How to Run

Detailed instructions are in **HOW_TO_RUN.md**, but the quick version is:

### **1. Install Dependencies**
```bash
pip install opencv-python numpy
```

### **2. Place Your Input Image**
Put your `.tiff` files into:
```
input_images/
```

### **3. Run the Program**
Using the shell script:
```bash
./run.sh
```

Or directly:
```bash
python3 main.py
```

---

## 🧠 What is Gaussian Filtering?

Gaussian filtering uses a **Gaussian kernel** to blur the image. The kernel gives more weight to the center pixels and smoothly decreases influence as distance increases. This produces a natural, soft blur that preserves edges better than simple averaging filters.

Gaussian filtering is commonly used in:

- Computer vision pipelines  
- Noise reduction  
- Image pre-processing  
- Smoothing before edge detection (Canny, Sobel)  

---

## 📜 License

This project is released under the terms specified in the `LICENSE` file.

---

## 🙌 Contributions

Feel free to contribute improvements, add more image-processing techniques, or extend this project to interactive visualization.

