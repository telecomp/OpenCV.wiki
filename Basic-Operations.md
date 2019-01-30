[[Home Page]](https://github.com/telecomp/OpenCV/wiki "Home Page")  
[[Previous Page]](https://github.com/telecomp/OpenCV/wiki/Basic-Concepts "Basic Concepts")

# Accessing and Modifying pixel values
You can access a pixel value by its row and column coordinates. For BGR image, it returns an array of Blue, Green, Red values. For grayscale image, just corresponding intensity is returned.

**Example:**
```python3
>>> import cv2
>>> import numpy as np

>>> img = cv2.imread('messi5.jpg')

>>> px = img[100,100]
>>> print(px)
[157 166 200]

# accessing only blue pixel
>>> blue = img[100,100,0]
>>> print(blue)
157

# accessing RED value
>>> img.item(10,10,2)
59

# Better pixel accessing and editing method (modifying RED value)
>>> img.itemset((10,10,2),100)
>>> img.item(10,10,2)
100
```

# Accessing Image Properties
Image properties include number of rows, columns and channels, type of image data, number of pixels etc.

**Example:**
```python3
>>> print(img.shape)
(342, 548, 3)

>>> print(img.size)
562248

>>> print(img.dtype)
uint8
```

# Image ROI
Sometimes, you will have to play with certain region of images. For eye detection in images, first perform face detection over the image until the face is found, then search within the face region for eyes. This approach improves accuracy (because eyes are always on faces :D ) and performance (because we search for a small area).

**Example:**
```python3
ball = img[280:340, 330:390]
img[273:333, 100:160] = ball
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/roi.jpg">
</p>

# Splitting and Merging Image Channels
The B,G,R channels of an image can be split into their individual planes when needed. Then, the individual channels can be merged back together to form a BGR image again.

**Example:**
```python3
b,g,r = cv2.split(img)
img = cv2.merge((b,g,r))

# Or
b = img[:,:,0]
```

Suppose, you want to make all the red pixels to zero, you need not split like this and put it equal to zero. You can simply use Numpy indexing which is faster.

**Example:**
```python3
img[:,:,2] = 0
```

# Image Addition
You can add two images by OpenCV function, `cv2.add()` or simply by numpy operation, `res = img1 + img2`. Both images should be of same depth and type, or second image can just be a scalar value.

**Example:**
```python3
>>> x = np.uint8([250])
>>> y = np.uint8([10])

>>> print(cv2.add(x,y)) # 250+10 = 260 => 255
[[255]]

>>> print(x+y)          # 250+10 = 260 % 256 = 4
[4]
```

# Image Blending
This is also image addition, but different weights are given to images so that it gives a feeling of blending or transparency.

**Example:**
```python3
img1 = cv2.imread('ml.png')
img2 = cv2.imread('opencv_logo.jpg')

dst = cv2.addWeighted(img1,0.7,img2,0.3,0)

cv2.imshow('dst',dst)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/blending.jpg">
</p>

# Bitwise Operations
This includes bitwise AND, OR, NOT and XOR operations. They will be highly useful while extracting any part of the image (as we will see in coming chapters), defining and working with non-rectangular ROI etc.

**Example:**
```python3
# Load two images
img1 = cv2.imread('messi5.jpg')
img2 = cv2.imread('opencv_logo.png')

# I want to put logo on top-left corner, So I create a ROI
rows,cols,channels = img2.shape
roi = img1[0:rows, 0:cols ]

# Now create a mask of logo and create its inverse mask also
img2gray = cv2.cvtColor(img2,cv2.COLOR_BGR2GRAY)
ret, mask = cv2.threshold(img2gray, 10, 255, cv2.THRESH_BINARY)
mask_inv = cv2.bitwise_not(mask)

# Now black-out the area of logo in ROI
img1_bg = cv2.bitwise_and(roi,roi,mask = mask_inv)

# Take only region of logo from logo image.
img2_fg = cv2.bitwise_and(img2,img2,mask = mask)

# Put logo in ROI and modify the main image
dst = cv2.add(img1_bg,img2_fg)
img1[0:rows, 0:cols ] = dst

cv2.imshow('res',img1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/overlay.jpg">
</p>

# Color-space
There are more than 150 color-space conversion methods available in OpenCV. But we will look into only two which are most widely used ones, BGR to Gray and BGR to HSV. You can found out all of conversion flags using the following codes:

```python3
import cv2
flags = [i for i in dir(cv2) if i.startswith('COLOR_')]
print(flags)
```

For color conversion, we use the function `cv2.cvtColor(input_image, flag)` where flag determines the type of conversion.

# Object Tracking
In the previous subsection we know how to convert BGR image to HSV, we can use this to extract a colored object. In HSV, it is more easier to represent a color than RGB color-space. In the following we would like to tracking the blue object.

**[Example](https://github.com/telecomp/OpenCV/blob/master/examples/object_tracking.py "Object Tracking"):**
```python3
import cv2
import numpy as np

cap = cv2.VideoCapture(0)

while(1):

    # Take each frame
    _, frame = cap.read()

    # Convert BGR to HSV
    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

    # define range of blue color in HSV
    lower_blue = np.array([110,50,50])
    upper_blue = np.array([130,255,255])

    # Threshold the HSV image to get only blue colors
    mask = cv2.inRange(hsv, lower_blue, upper_blue)

    # Bitwise-AND mask and original image
    res = cv2.bitwise_and(frame,frame, mask= mask)

    cv2.imshow('frame',frame)
    cv2.imshow('mask',mask)
    cv2.imshow('res',res)
    k = cv2.waitKey(5) & 0xFF
    if k == 27:
        break

cv2.destroyAllWindows()
```

**Sample Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/frame.jpg">
</p>

**Exercises:** Try to find a way to extract more than one colored objects, for eg, extract red, blue, green objects simultaneously.

[[Next Page]](https://github.com/telecomp/OpenCV/wiki/Preprocessing "Preprocessing")
