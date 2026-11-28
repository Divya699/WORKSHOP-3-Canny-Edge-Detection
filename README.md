# WORKSHOP-3-Canny-Edge-Detection

## AIM

 To implement the Canny Edge Detection algorithm on a sample image and detect the important edges present in the image.

## SOFTWARE REQUIRMENTS

Python

OpenCV

NumPy

Matplotlib

## ALGORITHM

### Step 1  Read the input image
Read the sample image using OpenCV.

### Step 2 Convert to grayscale
Convert the colour image into a grayscale image to simplify edge detection.

### Step 3 Apply Gaussian Blur
Apply Gaussian filtering to reduce noise and unwanted details in the image.

### Step 4 Calculate image gradient
Find the intensity gradient of the image using gradient operators. This helps identify areas where the intensity changes rapidly.

### Step 5 Non-Maximum Suppression
Remove unnecessary pixels and keep only the pixels that represent the strongest edges.

### Step 6 Double Thresholding
Use a lower threshold and an upper threshold to classify pixels into:

- Strong edges

- Weak edges

- Non-edge pixels

### Step 7 Edge Tracking by Hysteresis

Connect weak edges to strong edges if they are related. Weak edges that are not connected to strong edges are removed.

### Step 8 Obtain the final edge image

The remaining pixels form the final Canny edge map.

## PROGRAM

### DEVELOPED BY : DIVYA PRIYA S
### REGISTER NO : 212225240037
```
import cv2
import matplotlib.pyplot as plt
```
```
img = cv2.imread('image1.png',cv2.IMREAD_GRAYSCALE)
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150)
```
```
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```
## OUTPUT

### ORIGINAL IMAGE

<img width="315" height="586" alt="image" src="https://github.com/user-attachments/assets/9740ea1f-d39c-4edb-aa3a-a4afbd621329" />

### CANNY EDGE DETECTION

<img width="430" height="737" alt="image" src="https://github.com/user-attachments/assets/0ec39253-d09d-4447-9e0a-b26a6c2ef14d" />



## RESULT

The Canny Edge Detection algorithm was successfully implemented using Python and OpenCV, and the important edges of the sample image were detected successfully.
