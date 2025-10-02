# Histogram_processing
# Aim
To obtain a histogram for finding the frequency of pixels in an Image with pixel values ranging from 0 to 255. Also write the code using OpenCV to perform histogram equalization.

# Software Required:
Anaconda - Python 3.7

# Algorithm:
## Step1:
Read the gray and color image using imread()

## Step2:
Print the image using imshow().

## Step3:
Use calcHist() function to mark the image in graph frequency for gray and color image.

## step4:
Use calcHist() function to mark the image in graph frequency for gray and color image.

 ## Step5:
The Histogram of gray scale image and color image is shown.

# Program:

**Developed By: Gnanendran N
Register Number: 212223240037**

```py
import cv2
import numpy as np
import matplotlib.pyplot as plt

## Find the histogram of gray scale image and color image channels
clr_img = cv2.imread('bear.jpg')
clr_img = cv2.cvtColor(clr_img, cv2.COLOR_BGR2RGB)
plt.figure(figsize = (20,10))
plt.imshow(clr_img,); plt.title('Color Image')

gray_img = cv2.imread('bear.jpg', cv2.IMREAD_GRAYSCALE)
plt.figure(figsize = (20,10))
plt.imshow(gray_img, cmap = 'gray'); plt.title('Gray Image')

## Display the histogram of gray scale image and any one channel histogram from color image

# histogram of 'r' channel of color image
color_hist = cv2.calcHist([clr_img], [0], None, [256], [0, 256]) # rgb_img -- r(0) g(1) b(2)

# color image
plt.figure(figsize=(10, 5))
plt.title("Color Image Histogram")
plt.xlabel("Intensity (0-255)")
plt.ylabel("Frequency")
plt.plot(gray_hist, color='r')
plt.xlim([0, 256])
plt.show()

# histogram of gray image
gray_hist = cv2.calcHist([gray_img], [0], None, [256], [0, 256])

# gray image
plt.figure(figsize=(10, 5))
plt.title("Gray Image Histogram")
plt.xlabel("Intensity (0-255)")
plt.ylabel("Frequency")
plt.plot(gray_hist, color='black')
plt.xlim([0, 256])
plt.show()

## Perform histogram equalization of the image. 
# Display the images.
img_eq = cv2.equalizeHist(gray_img)

plt.figure(figsize = (20,10))
plt.imshow(gray_img, cmap = 'gray'); plt.title('Original Gray Image')

plt.figure(figsize = (20,10))
plt.imshow(img_eq, cmap = 'gray'); plt.title('Equalized Image')

hist_equalized = cv2.calcHist([img_eq], [0], None, [256], [0, 256])

plt.figure(figsize=(10, 5))
plt.title("Equalized Image Histogram")
plt.xlabel("Intensity (0-255)")
plt.ylabel("Frequency")
plt.plot(hist_equalized, color='black')
plt.xlim([0, 256])
plt.show()

```
# Output
<img width="921" height="787" alt="image" src="https://github.com/user-attachments/assets/1540e510-9157-4f30-b196-e11977bc75d1" />  

<img width="821" height="779" alt="image" src="https://github.com/user-attachments/assets/5db6ad36-b42d-42b5-a51f-db2ce2d25d9b" />  

<img width="948" height="432" alt="image" src="https://github.com/user-attachments/assets/48a82cc4-2401-4dae-ad9a-8de11a2da6ed" />  

<img width="949" height="447" alt="image" src="https://github.com/user-attachments/assets/50e4f7d1-2bed-4b3b-bd2e-b518806d01b2" />  

<img width="813" height="787" alt="image" src="https://github.com/user-attachments/assets/cbc69e63-b139-4934-b2a4-140fb9dc5fa5" />  

<img width="732" height="781" alt="image" src="https://github.com/user-attachments/assets/2a603854-7935-4b78-b527-5f42eccb5308" />  

<img width="912" height="439" alt="image" src="https://github.com/user-attachments/assets/c90f726c-e861-440f-bed9-269d235f13fd" />  

# Result
Result:
Thus the histogram for finding the frequency of pixels in an image with pixel values ranging from 0 to 255 is obtained. Also,histogram equalization is done for the gray scale image using OpenCV.
