# Exp-9-IMPLEMENTATION-OF-EROSION-AND-DILATION

## Name: ABHINAV GURU R

## Reg No: 212225040009

## Aim

To implement erosion and dilation operations on an image using OpenCV and Python for performing basic morphological image processing.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

Step 1 Import all the necessary modules for the program.

Step 2 Create a blank image using NumPy.

Step 3 Add text to the image using the `cv2.putText()` function.

Step 4 Create a 3 × 3 kernel using NumPy.

Step 5 Apply the erosion operation using `cv2.erode()` to shrink the foreground regions of the image.

Step 6 Apply the dilation operation using `cv2.dilate()` to expand the foreground regions of the image.

Step 7 Display the input image, eroded image, and dilated image using Matplotlib.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Import necessary modules

# Step 2: Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Step 3: Add text on the image
font = cv2.FONT_HERSHEY_SIMPLEX

cv2.putText(
    image,
    'ABHINAV GURU R',
    (100, 250),
    font,
    1,
    (255, 255, 255),
    2,
    cv2.LINE_AA
)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

# Step 4: Create a 3x3 kernel
kernel = np.ones((3, 3), np.uint8)

# Step 5: Apply erosion
eroded_image = cv2.erode(
    image,
    kernel,
    iterations=1
)

# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))
plt.title("Eroded Image")
plt.axis('off')

# Step 6: Apply dilation
dilated_image = cv2.dilate(
    image,
    kernel,
    iterations=1
)

# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))
plt.title("Dilated Image")
plt.axis('off')
```

## Output

**Input Image with Text**

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/80db2861-2c6b-4c7a-a6eb-ca7cd18e1788" />


**Eroded Image**

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/4051973e-7833-4c95-9671-35402219c71e" />


**Dilated Image**

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/f424e49a-d7b3-444c-90c9-ad53471e0689" />

## Result

Thus, the erosion and dilation operations were implemented successfully using OpenCV and Python. The input, eroded, and dilated images were displayed successfully.
