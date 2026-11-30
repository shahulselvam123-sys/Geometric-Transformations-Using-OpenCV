# Geometric Transformations Using OpenCV

---

## Aim

To write a Python program using OpenCV to perform various geometric transformations on an image.

The program performs the following operations:

- Image Translation  
- Image Scaling (Resizing)  
- Image Shearing  
- Image Reflection (Flipping)  
- Image Rotation  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image in color mode.

### Step 3: Image Translation
- Create a translation matrix to shift the image  
- Move the image 50 pixels to the right and 80 pixels down  
- Apply transformation using `cv2.warpAffine()`  
- Display original and translated images  

### Step 4: Image Scaling
- Resize the image to 0.5× (downscale)  
- Resize the image to 2× (upscale)  
- Use `cv2.resize()`  
- Display original, downscaled, and upscaled images  

### Step 5: Image Shearing
- Create transformation matrices for:
  - Horizontal shearing  
  - Vertical shearing  
- Apply transformations using `cv2.warpAffine()`  
- Display original and sheared images  

### Step 6: Image Reflection
- Perform flipping using `cv2.flip()`:
  - Horizontal reflection  
  - Vertical reflection  
  - Both axes  
- Display all reflected images  

### Step 7: Image Rotation
- Create rotation matrices for:
  - 45° rotation  
  - 90° rotation  
- Use `cv2.getRotationMatrix2D()` and `cv2.warpAffine()`  
- Display original and rotated images  

---

##  Program

### Developed By:
**Name:** Ragul s

**Register No:** 212225230222

---

## 1. Image Translation

```

import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('i1.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

h, w = img.shape[:2]

# Translation matrix
matrix = np.float32([[1, 0, 50],
                     [0, 1, 80]])

translated = cv2.warpAffine(img, matrix, (w, h))

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(translated)
plt.title("Translated Image")
plt.axis('off')

plt.show()

```

## 2. Image Scaling

```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('i1.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Scaling
downscaled = cv2.resize(img, None, fx=0.5, fy=0.5)
upscaled = cv2.resize(img, None, fx=2, fy=2)

plt.figure(figsize=(12, 5))

plt.subplot(1, 3, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(downscaled)
plt.title("Downscaled Image")
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(upscaled)
plt.title("Upscaled Image")
plt.axis('off')

plt.show()

```

## 3. Image Shearing
```

import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('i1.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

h, w = img.shape[:2]

# Horizontal Shearing
horizontal_matrix = np.float32([[1, 0.5, 0],
                                [0, 1, 0]])

horizontal = cv2.warpAffine(img, horizontal_matrix, (w, h))

# Vertical Shearing
vertical_matrix = np.float32([[1, 0, 0],
                              [0.5, 1, 0]])

vertical = cv2.warpAffine(img, vertical_matrix, (w, h))

plt.figure(figsize=(12, 5))

plt.subplot(1, 3, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(horizontal)
plt.title("Horizontal Shearing")
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(vertical)
plt.title("Vertical Shearing")
plt.axis('off')

plt.show()

```

## 4. Image Reflection (Flipping)

```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('i1.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Reflection
horizontal = cv2.flip(img, 1)
vertical = cv2.flip(img, 0)
both = cv2.flip(img, -1)

plt.figure(figsize=(12, 5))

plt.subplot(1, 4, 1)
plt.imshow(img)
plt.title("Original")
plt.axis('off')

plt.subplot(1, 4, 2)
plt.imshow(horizontal)
plt.title("Horizontal Flip")
plt.axis('off')

plt.subplot(1, 4, 3)
plt.imshow(vertical)
plt.title("Vertical Flip")
plt.axis('off')

plt.subplot(1, 4, 4)
plt.imshow(both)
plt.title("Both Axes Flip")
plt.axis('off')

plt.show()

```


## 5. Image Rotation
```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('i1.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

h, w = img.shape[:2]

# Rotation by 45 degrees
matrix1 = cv2.getRotationMatrix2D((w//2, h//2), 45, 1)
rotate45 = cv2.warpAffine(img, matrix1, (w, h))

# Rotation by 90 degrees
matrix2 = cv2.getRotationMatrix2D((w//2, h//2), 90, 1)
rotate90 = cv2.warpAffine(img, matrix2, (w, h))

plt.figure(figsize=(12, 5))

plt.subplot(1, 3, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(rotate45)
plt.title("Rotation 45 Degrees")
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(rotate90)
plt.title("Rotation 90 Degrees")
plt.axis('off')

plt.show()

```




##  Output

### Image Translation
- Original image is displayed  
- Translated image (shifted right and down) is displayed  

 <img width="862" height="293" alt="image" src="https://github.com/user-attachments/assets/08ea0f56-285a-48c1-93ab-335b2ad2b492" />



### Image Scaling
- Original image is displayed  
- Downscaled image (0.5×) is displayed  
- Upscaled image (2×) is displayed 

<img width="872" height="217" alt="image" src="https://github.com/user-attachments/assets/f56e9f7e-e9ee-4901-a358-60eb0712295d" />
 

### Image Shearing
- Original image is displayed  
- Horizontally sheared image is displayed  
- Vertically sheared image is displayed  

<img width="860" height="210" alt="image" src="https://github.com/user-attachments/assets/025051a4-614e-4938-bc33-d0ea7a081288" />



### Image Reflection
- Original image is displayed  
- Horizontally flipped image is displayed  
- Vertically flipped image is displayed  
- Both-axis flipped image is displayed  

<img width="853" height="172" alt="image" src="https://github.com/user-attachments/assets/c7d85c92-5841-4129-9fc2-43b918ae9bba" />



### Image Rotation
- Original image is displayed  
- 45° rotated image is displayed  
- 90° rotated image is displayed  

<img width="857" height="201" alt="image" src="https://github.com/user-attachments/assets/4f0e7fef-bab0-45a0-a1bf-b656a6da4390" />



---

##  Result

Thus, various geometric transformations such as translation, scaling, shearing, reflection, and rotation are successfully performed using OpenCV. These transformations demonstrate how images can be spatially manipulated for different computer vision applications.
