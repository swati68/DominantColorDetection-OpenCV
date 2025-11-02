# 🎨 Dominant Color Descriptor (DCD) using K-Means Clustering

This project implements the **Dominant Color Descriptor (DCD)** for extracting the most representative colors from an image.  
It uses **K-Means clustering** to identify and visualize dominant color regions, providing a compact and meaningful representation of image color features.

---

## 📘 Overview

Dominant Color Descriptor (DCD) is an **MPEG-7 standard** for compact color representation in images.  
It characterizes each image by a small set of *dominant colors* and their *relative percentages*, making it highly suitable for:

- **Content-Based Image Retrieval (CBIR)**
- **Image indexing and similarity search**
- **Color-based image analysis**

---

## ⚙️ Implementation Details

- **Language:** Python  
- **Libraries:** OpenCV, NumPy, scikit-learn (KMeans)  
- **Core Technique:** K-Means clustering on RGB pixels  
- **Optional Color Space Conversion:** RGB → CIE L\*u\*v\* (for perceptual uniformity)

The algorithm identifies `k` most common colors and displays them along with their RGB and HSV values.  

---

## 🧠 Algorithm Steps

- Read input image using OpenCV.
- Reshape image pixels into a 2D array of RGB values.
- Apply K-Means clustering to group similar colors.
- Compute pixel ratio for each cluster (color percentage).
- Sort clusters by frequency or HSV values.
- Visualize the results using colored bars.

---

## 📉 Limitations

- Performance decreases with very large image databases.
- Not suitable for object-based retrieval (focuses only on color, not shape).
- Sensitive to lighting and color accuracy variations.
