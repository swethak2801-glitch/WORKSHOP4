# Coin-Detection-using-OpenCV-in-Python

## Name : SWETHA K
## Reg.No: 212225040450

# Aim:
To develop an AI-based image processing system that can automatically detect and count coins in an image using Python and OpenCV, while visualizing all the intermediate processing steps such as grayscale conversion, blurring, edge detection, and contour detection.

# OBJECTIVE:

1. To apply fundamental computer vision techniques to identify circular objects (coins).

2. To understand the use of image preprocessing and feature extraction using OpenCV.

3. To display all intermediate outputs to explain how detection is achieved.

4. To count and label the number of coins accurately.

# ALGORITHM:
1. Start

2. Input the image (coins image file).

3. Convert the image to grayscale to simplify analysis.

4. Apply Gaussian Blur to reduce image noise and smooth edges.

5. Apply Canny Edge Detection to find edges of coins.

6. Find Contours in the edge-detected image.

7. Filter Contours based on area (to remove small noise).

8.Draw circles around detected coins and assign serial numbers.

9.Count the total number of coins detected.

10. End.

# Program:
```

import cv2
import matplotlib.pyplot as plt
import numpy as np
image = cv2.imread('CoinsA.png')
imageCopy = image.copy()
plt.imshow(image[:,:,::-1]);
plt.title("Original Image")
plt.show()
plt.figure(figsize=(12,12))
plt.subplot(121);plt.imshow(image[:,:,::-1]);plt.title("Original Image")
plt.subplot(122); plt.imshow(imageGray,cmap='gray');plt.title("Grayscale Image"); plt.show()
imageRGB = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
# Split into RGB channels
imageR, imageG, imageB = cv2.split(imageRGB)plt.figure(figsize=(20,12))
plt.subplot(141);plt.imshow(image[:,:,::-1]);plt.title("Original Image")
plt.subplot(142);plt.imshow(imageB,cmap='gray');plt.title("Blue Channel")
plt.subplot(143);plt.imshow(imageG,cmap='gray');plt.title("Green Channel")
plt.subplot(144);plt.imshow(imageR,cmap='gray');plt.title("Red Channel");
plt.show()
plt.figure(figsize=(8, 7))
plt.imshow(thresh, cmap='gray')
plt.title("Threshold Binary Inverse")
plt.axis("on")
plt.show()
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(5, 5))
threshold_value = 40
_, thresh1 = cv2.threshold(imageGray,threshold_value,255,cv2.THRESH_BINARY_INV)
dilated = cv2.dilate(thresh1,kernel,iterations=2)
plt.figure(figsize=(8, 7))
plt.imshow(dilated, cmap='gray')
plt.title("Dilated Image Iteration 2")
plt.axis("on")
plt.show()
plt.figure(figsize=(8, 7))
plt.imshow(dilated, cmap='gray')
plt.title("Eroded Image")
plt.axis("on")
plt.show()
params = cv2.SimpleBlobDetector_Params()

params.filterByColor = True
params.blobColor = 0

params.minDistBetweenBlobs = 10

# Area
params.filterByArea = True
params.minArea = 500
params.maxArea = 50000

# Circularity
params.filterByCircularity = True
params.minCircularity = 0.5

# Convexity
params.filterByConvexity = True
params.minConvexity = 0.5

# Inertia
params.filterByInertia = True
params.minInertiaRatio = 0.5
# Create SimpleBlobDetector
detector = cv2.SimpleBlobDetector_create(params)
keypoints = detector.detect(dilated)
print("Number of coins detected:", len(keypoints))
```
## EXPECTED OUTPUT:
<img width="487" height="532" alt="image" src="https://github.com/user-attachments/assets/3ebef978-aeab-4a54-a610-523fbc95c274" />


<img width="1217" height="640" alt="image" src="https://github.com/user-attachments/assets/22cb599f-fb87-4404-b565-d2ff28cec40a" />


<img width="1753" height="460" alt="image" src="https://github.com/user-attachments/assets/b9c9da6c-f064-4a2d-9a50-aa3f8f114ef1" />


<img width="680" height="732" alt="image" src="https://github.com/user-attachments/assets/dd99fb20-54ca-46e2-8f3b-e03bc8aeefe2" />




<img width="676" height="742" alt="image" src="https://github.com/user-attachments/assets/2c1b12c7-7d3b-47dd-97e5-5729360a3db3" />


<img width="681" height="742" alt="image" src="https://github.com/user-attachments/assets/13d190d3-f1ca-41d1-93a2-a140078ff972" />


## Result:

The system successfully detected and counted all coins in the given image
