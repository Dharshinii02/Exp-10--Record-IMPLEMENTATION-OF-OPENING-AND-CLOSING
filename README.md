# Exp-10 Implementation of Opening and Closing Using Python and OpenCV

## Aim

To implement Opening and Closing morphological operations on an image using Python and OpenCV.

## Software Required

1. Anaconda – Python 3.7
2. OpenCV
3. NumPy
4. Matplotlib

## Algorithm

**Step 1:** Import the necessary Python packages.

**Step 2:** Create a blank image and add input text using the `cv2.putText()` function.

**Step 3:** Create a structuring element (3×3 kernel) using NumPy.

**Step 4:** Perform the Opening operation (Erosion followed by Dilation) and display the result.

**Step 5:** Perform the Closing operation (Dilation followed by Erosion) and display the result.

**Step 6:** Display the input image and the results of both morphological operations.

## Program

**Name:** Dharshini J  
**Register Number:** 212224240036

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text to the image using cv2.putText()
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Dharshini J', (100, 250),
            font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a structuring element (3x3 kernel)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.subplot(1, 3, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image")
plt.axis('off')

# Perform Opening (Erosion followed by Dilation)
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the Opening result
plt.subplot(1, 3, 2)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis('off')

# Perform Closing (Dilation followed by Erosion)
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display the Closing result
plt.subplot(1, 3, 3)
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis('off')

```

## Output

### 1. Input Image

<img width="388" height="410" alt="image" src="https://github.com/user-attachments/assets/48fbd4f0-4dc4-4ec2-8bf1-44c7a2bc1b61" />



### 2. Opening Operation

<img width="616" height="310" alt="image" src="https://github.com/user-attachments/assets/73b6edb1-9bff-41ad-ade8-f0656b5166eb" />


### 3. Closing Operation

<img width="440" height="413" alt="image" src="https://github.com/user-attachments/assets/293a01a4-4820-47ca-aa4c-203070405091" />


## Result

Thus, the Opening and Closing morphological operations were successfully implemented on the input image using Python and OpenCV.
