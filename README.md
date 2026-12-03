#  HOUGH TRANSFORM

##  Developed By

* **Name:** **CHANDRU V**
* **Register No:** **212224230043** 


##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

## Learning Objective

* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections

##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm & Explanation


###  Step 1: Import Libraries
###  Step 2: Read the Image
###  Step 3: Convert to Grayscale
###  Step 4: Display Images

###  Step 5: Thresholding

###  Step 6: Region of Interest (ROI)


### Step 7: Edge Detection (Canny)

###  Step 8: Gaussian Blur

###  Step 9: Hough Transform

### Step 10: Lane Detection Logic

## program:
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Load the input image
image = cv2.imread(r"C:\Users\admin\Downloads\chan.png")

if image is None:
    raise FileNotFoundError("Image not found. Check the image path.")

# Step 2: Convert the image into grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Display input image
plt.figure(figsize=(6, 5))
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image")
plt.axis('off')
plt.show()

# Display grayscale image
plt.figure(figsize=(6, 5))
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
plt.show()

# Step 3: Detect edges using Canny operator
edges = cv2.Canny(gray_image, 50, 150)

# Display Canny Edge Detector output
plt.figure(figsize=(6, 5))
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
plt.show()

# Step 4: Detect lines using Hough Transform
lines = cv2.HoughLinesP(
    edges,
    1,
    np.pi / 180,
    100,
    minLineLength=50,
    maxLineGap=10
)

# Step 5: Draw detected lines on the image
if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line.reshape(-1)
        cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)
else:
    print("No lines detected.")

# Step 6: Display the result of Hough Transform
plt.figure(figsize=(8, 6))
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Result of Hough Transform")
plt.axis('off')
plt.show()

print("Hough Transform completed successfully!")
```
##  Expected Output

### input image

<img width="446" height="513" alt="image" src="https://github.com/user-attachments/assets/6b7439a9-9496-4dae-bb2a-de36cdc59a0a" />

### grayscale image
<img width="460" height="531" alt="image" src="https://github.com/user-attachments/assets/33c35ba2-017a-4dea-9a29-7baa180f909f" />

### canny edge Detector
<img width="410" height="510" alt="image" src="https://github.com/user-attachments/assets/d5e2140f-6eaf-486a-b21f-f8e754b7e9a7" />

### hough transform
<img width="516" height="518" alt="image" src="https://github.com/user-attachments/assets/d9746b31-e0d4-40b4-a7b9-a6e3b2d6e0e5" />

## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

