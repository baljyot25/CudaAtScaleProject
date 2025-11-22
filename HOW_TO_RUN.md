# 🚀 How to Run the Gaussian Filtering Project

This guide will walk you through setting up your environment, running the Gaussian filtering script, and verifying your results. Follow the steps carefully for a smooth execution experience.

---

## 📦 Requirements

Before you begin, ensure the following are installed:

- **Python 3.7+**
- **VS Code**, PyCharm, or any terminal of your choice
- Basic understanding of virtual environments (recommended)

---

## 🛠️ Step-by-Step Setup

### **1. Create and Activate a Virtual Environment**

A virtual environment keeps the project isolated and prevents dependency conflicts.

#### Navigate to your project directory:
```bash
cd path/to/CudaAtScaleProject
```

#### Create a virtual environment:
```bash
python -m venv venv
```

#### Activate it:

**Windows**
```bash
.\venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

> 🔍 *Every time you open a new terminal, you must activate the environment again.*

---

### **2. Install Project Dependencies**

With the virtual environment active, install required libraries:

```bash
pip install numpy opencv-python-headless
```

If you want GUI image support, you may replace with:

```bash
pip install opencv-python
```

---

### **3. Prepare Input Images**

Place all your input image files inside:

```
input_images/
```

Supported formats include:

- `.tiff`
- `.png`
- `.jpg`
- `.bmp`
- Any format compatible with OpenCV

---

### **4. Run the Main Script**

Execute the filtering script:

```bash
python main.py
```

After execution, processed (blurred) images will appear in:

```
output_images/
```

Each file will retain the original name with `_gaussian` appended.

---

## 🧪 Verification & Debugging

### ✔️ Common Issues & Fixes

| Problem | Reason | Fix |
|--------|--------|-----|
| `ModuleNotFoundError` | Virtual environment not activated | Run `activate` again |
| No output files | No images in `input_images/` | Add valid input images |
| Permission denied (Linux/macOS) | Script not executable | Run `chmod +x run.sh` |
| Wrong Python version | Old Python version | Check with `python --version` |

---

## 📸 Output Demonstration

Below are examples showing the workflow:

### 📁 Input & Output Directory Structure  
![before](image.png)

### ▶️ Executing the Script  
![running](image-1.png)

### 📤 Final Gaussian-Filtered Results  
![after](image-2.png)

---

## 🎯 Summary

This project allows you to quickly perform Gaussian blurring on multiple images using Python and OpenCV. The workflow is designed to be simple, automated, and scalable for larger datasets.

