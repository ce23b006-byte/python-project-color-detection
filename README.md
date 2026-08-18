# 🎨 Color Detection Using OpenCV

A simple **Color Detection** project built using **Python and OpenCV** that identifies the name and RGB values of a color by double-clicking on any point in an image.

## 📌 Project Description

This project uses **OpenCV** to read and display an image and allows the user to select a pixel by double-clicking on it. The program extracts the pixel's **RGB values** and compares them with a predefined dataset of colors stored in `colors.csv`.

The closest matching color is determined using a **minimum-distance approach**, and the detected color name along with its RGB values is displayed directly on the image.

## ✨ Features

* 🖼️ Load an image using OpenCV
* 🖱️ Detect colors by double-clicking on any pixel
* 🎨 Identify the closest matching color name
* 🔢 Display RGB values of the selected pixel
* 📊 Uses a CSV dataset containing predefined color values
* ⚡ Real-time color detection directly on the image

## 🛠️ Technologies Used

* **Python**
* **OpenCV**
* **NumPy**
* **Pandas**
* **CSV Dataset**

## ⚙️ How It Works

1. The user provides an image path through the command line.
2. OpenCV loads and displays the image.
3. The user double-clicks on a pixel.
4. The program extracts the pixel's **BGR values**.
5. The values are compared with the colors stored in `colors.csv`.
6. The closest color is selected based on the minimum RGB distance.
7. The color name and RGB values are displayed on the image.

## ▶️ How to Run

Install the required libraries:

```bash
pip install opencv-python numpy pandas
```

Run the program:

```bash
python color_detection.py -i colorpic.jpg
```

Double-click on any part of the image to detect its color.

Press **ESC** to exit the application.

## 📁 Project Structure

```text
Color-Detection/
│
├── color_detection.py
├── colors.csv
├── colorpic.jpg
└── README.md
```

## 🚀 Future Improvements

* Add support for detecting colors from a live webcam feed
* Improve color matching accuracy
* Add a graphical user interface
* Display HEX and HSV values
* Allow users to add custom colors to the dataset
