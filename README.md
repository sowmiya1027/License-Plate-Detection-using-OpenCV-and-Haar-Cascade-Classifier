# WORKSHOP - 5: License Plate Detection using OpenCV and Haar Cascade Classifier
## Name: Sowmiya R
## Reg No: 212225040420


## AIM

To detect vehicle number plates using Python and OpenCV by applying Haar Cascade Classifier and blur the detected number plate region using Gaussian Blur to protect vehicle registration details.

## SOFTWARE REQUIRED

- Python
- OpenCV
- Matplotlib
- Jupyter Notebook
- Anaconda (optional)

## INSTALLATION

Install the required libraries using the following command:

```bash
pip install opencv-contrib-python-headless matplotlib
```

## ALGORITHM

### Step 1: Import Libraries
- Import OpenCV for image processing.
- Import Matplotlib for displaying images.

### Step 2: Read the Input Image
- Load the vehicle image using `cv2.imread()`.
- Create copies of the original image for detection and blurring operations.

### Step 3: Load Haar Cascade Classifier
- Load the Haar Cascade XML file using `cv2.CascadeClassifier()`.
- Use `haarcascade_russian_plate_number.xml` for number plate detection.

### Step 4: Convert to Grayscale
- Convert the original image into grayscale using `cv2.cvtColor()`.
- Obtain the image height and width.

### Step 5: Select Region of Interest (ROI)
- Select the lower 40% portion of the image.
- Extract the grayscale ROI for number plate detection.

### Step 6: Detect Number Plate
- Apply `detectMultiScale()` to identify number plate regions.
- Set the scale factor, minimum neighbors, and minimum size.
- Check the width-to-height ratio of the detected region.
- Accept regions with an aspect ratio between 2.0 and 5.5.

### Step 7: Draw Rectangle Around Number Plate
- Adjust the detected coordinates according to the selected ROI.
- Draw a green rectangle around the detected number plate using `cv2.rectangle()`.

### Step 8: Apply Gaussian Blur
- Extract the detected number plate region.
- Apply Gaussian Blur using `cv2.GaussianBlur()`.
- Replace the original number plate region with the blurred image.

### Step 9: Display the Results
- Convert the original, detected, and blurred images from BGR to RGB.
- Display all three images using Matplotlib.
- Compare the original image, detected number plate, and blurred number plate.

## PROGRAM

### Step 1: Import Libraries and Read Image

```python
import cv2
import matplotlib.pyplot as plt

# Read image
img = cv2.imread("car.jpeg")

# Load number plate cascade
plate_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades +
    "haarcascade_russian_plate_number.xml"
)

# Create copies
detected_img = img.copy()
blurred_img = img.copy()
```

### Step 2: Convert to Grayscale and Select ROI

```python
# Convert to grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Search in lower part of image
h, w = gray.shape
start_y = int(h * 0.60)
roi_gray = gray[start_y:, :]
```

### Step 3: Detect Number Plate

```python
# Detect number plate
plates = plate_cascade.detectMultiScale(
    roi_gray,
    scaleFactor=1.05,
    minNeighbors=8,
    minSize=(60, 20)
)
```

### Step 4: Draw Rectangle and Apply Blur

```python
# Draw and blur only number plate
for (x, y, pw, ph) in plates:

    ratio = pw / ph

    if 2.0 <= ratio <= 5.5:

        y = y + start_y

        # Draw green rectangle
        cv2.rectangle(
            detected_img,
            (x, y),
            (x+pw, y+ph),
            (0, 255, 0),
            3
        )

        # Blur number plate
        roi = blurred_img[y:y+ph, x:x+pw]

        blurred_roi = cv2.GaussianBlur(
            roi, (31, 31), 0
        )

        blurred_img[y:y+ph, x:x+pw] = blurred_roi
```

### Step 5: Convert BGR to RGB

```python
# Convert BGR to RGB
original = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
detected = cv2.cvtColor(detected_img, cv2.COLOR_BGR2RGB)
blurred = cv2.cvtColor(blurred_img, cv2.COLOR_BGR2RGB)
```

### Step 6: Display Three Images

```python
# Display three images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(original)
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(detected)
plt.title("Number Plate Detected")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(blurred)
plt.title("Number Plate Blurred")
plt.axis("off")

plt.tight_layout()
plt.show()
```

## OUTPUT

The following outputs are obtained:

### 1. Original Image
<img width="506" height="331" alt="image" src="https://github.com/user-attachments/assets/d0168d65-860a-4186-ba8c-4d8dd7c3c07e" />

### 2. Number Plate Detected
<img width="497" height="317" alt="image" src="https://github.com/user-attachments/assets/bd576fd7-9724-4635-87c6-0f4db96b6c4d" />


### 3. Number Plate Blurred
<img width="502" height="327" alt="image" src="https://github.com/user-attachments/assets/c6805241-eafd-420e-adb7-0c5c0dbf0b0f" />


## RESULT

Thus, vehicle number plate detection and blurring were successfully implemented using Python and OpenCV. Haar Cascade Classifier was used to detect the number plate, and Gaussian Blur was applied to hide the registration details. The original image, detected number plate image, and blurred image were displayed successfully.
