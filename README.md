# WORKSHOP---5-License-Plate-Detection-using-OpenCV-and-Haar-Cascade-Classifier

## NAME: BAVYA SRI B
## REGISTER NUMBER: 212224230034

## Aim

To detect vehicle number plates in an image using the Haar Cascade Classifier and blur the detected number plate region using OpenCV.

## Algorithm

1. Import the required Python libraries.

2. Read the input car image.

3. Load the Haar Cascade Classifier for number plate detection.

4. Convert the original image into grayscale.

5. Detect number plates using the detectMultiScale() function.

6. Draw rectangles around the detected number plates.

7. Extract the number plate region from the image.

8. Apply Median Blur to hide the number plate details.

9. Display the original image, detected number plate image, and blurred image.

10. Print the total number of detected plates.

## Program

```PYTHON

import cv2
import matplotlib.pyplot as plt

# Display images
def display(img, title):
    img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    plt.figure(figsize=(10, 6))
    plt.imshow(img_rgb)
    plt.title(title)
    plt.axis('off')
    plt.show()

# Read image
img = cv2.imread(r"D:\Screenshots\NUMBER PLATE.jpeg")

if img is None:
    raise FileNotFoundError("Image not found")

# Load downloaded Haar Cascade XML
plate_cascade = cv2.CascadeClassifier(
    "haarcascade_russian_plate_number.xml"
)

if plate_cascade.empty():
    raise FileNotFoundError("XML file not loaded. Run download cell first.")

# Detect and blur number plate
def detect_and_blur_plate(img):
    img_copy = img.copy()
    gray = cv2.cvtColor(img_copy, cv2.COLOR_BGR2GRAY)

    plates = plate_cascade.detectMultiScale(
        gray, scaleFactor=1.1, minNeighbors=4
    )

    detected = img.copy()

    for (x, y, w, h) in plates:

        # Draw rectangle
        cv2.rectangle(
            detected, (x, y), (x+w, y+h), (0, 255, 0), 3
        )

        # Blur number plate
        roi = img_copy[y:y+h, x:x+w]
        blurred_roi = cv2.medianBlur(roi, 15)
        img_copy[y:y+h, x:x+w] = blurred_roi

    print("Number of plates detected:", len(plates))

    return detected, img_copy

# Execute detection
detected, result = detect_and_blur_plate(img)

# Display results
display(img, "Original Image")
display(detected, "Detected Number Plate")
display(result, "Blurred Number Plate")


```

## Output

<img width="577" height="615" alt="image" src="https://github.com/user-attachments/assets/85d74ec1-0ab7-4528-8c8b-6d7ac919ae29" />

<img width="602" height="582" alt="image" src="https://github.com/user-attachments/assets/6da8f18c-b9c7-4a01-9aa7-d56f118ab629" />

<img width="577" height="606" alt="image" src="https://github.com/user-attachments/assets/4062bf43-2f06-4cbf-ba7f-41daa8888777" />



## Result
Thus, vehicle number plates were successfully detected using the Haar Cascade Classifier and blurred using the Median Blur technique in Python with OpenCV.
