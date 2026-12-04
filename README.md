# Ex.No:9-IMPLEMENTATION OF EROSION AND DILATION

### AIM : 
To implement morphological image processing operations such as Erosion and Dilation using Python and OpenCV.
### Developed By : LOKESH S
### Register Number : 212224240079
### PROCEDURE :
1. Open Jupyter Notebook and import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank image using NumPy.
3. Add text to the image using the cv2.putText() function.
4. Display the input image using Matplotlib.
5. Create a 3×3 square kernel using NumPy.
6. Apply Erosion using the cv2.erode() function to shrink the text.
7. Display the eroded image.
8. Apply Dilation using the cv2.dilate() function to expand the text.
9. Display the dilated image and compare the results.

### PROGRAM :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'VIMALRAJ B', (150, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('on')
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('on')
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('on')
```
### OUTPUT :
### Input image with text
<img width="390" height="415" alt="image" src="https://github.com/user-attachments/assets/445613de-581e-4207-a9be-6d50712154d9" />


### Eroded Image
<img width="403" height="425" alt="image" src="https://github.com/user-attachments/assets/436d5f30-4976-4099-9adc-00b20140bdc9" />


### Dilated Image
<img width="406" height="421" alt="image" src="https://github.com/user-attachments/assets/3c0d1e82-9348-4503-9aca-31d0a6a6c44b" />


### RESULT :
Thus, the morphological image processing operations Erosion and Dilation were successfully implemented using Python and OpenCV, and the output images were displayed.
