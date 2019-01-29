[[Home Page]](https://github.com/telecomp/OpenCV/wiki "Home Page")  
[[Previous Page]](https://github.com/telecomp/OpenCV/wiki/Operations "Operations")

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

# Simple Thresholding
Here, the matter is straight forward. If pixel value is greater than a threshold value, it is assigned one value (may be white), else it is assigned another value (may be black). The function used is cv2.threshold. First argument is the source image, which should be a grayscale image. Second argument is the threshold value which is used to classify the pixel values. Third argument is the maxVal which represents the value to be given if pixel value is more than (sometimes less than) the threshold value. OpenCV provides different styles of thresholding and it is decided by the fourth parameter of the function. Different types are:
* cv2.THRESH_BINARY
* cv2.THRESH_BINARY_INV
* cv2.THRESH_TRUNC
* cv2.THRESH_TOZERO
* cv2.THRESH_TOZERO_INV

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('gradient.png',0)
ret,thresh1 = cv2.threshold(img,127,255,cv2.THRESH_BINARY)
ret,thresh2 = cv2.threshold(img,127,255,cv2.THRESH_BINARY_INV)
ret,thresh3 = cv2.threshold(img,127,255,cv2.THRESH_TRUNC)
ret,thresh4 = cv2.threshold(img,127,255,cv2.THRESH_TOZERO)
ret,thresh5 = cv2.threshold(img,127,255,cv2.THRESH_TOZERO_INV)

titles = ['Original Image','BINARY','BINARY_INV','TRUNC','TOZERO','TOZERO_INV']
images = [img, thresh1, thresh2, thresh3, thresh4, thresh5]

for i in xrange(6):
    plt.subplot(2,3,i+1),plt.imshow(images[i],'gray')
    plt.title(titles[i])
    plt.xticks([]),plt.yticks([])

plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/threshold.jpg">
</p>

# Adaptive Thresholding
In the previous section, we used a global value as threshold value. But it may not be good in all the conditions where image has different lighting conditions in different areas. In that case, we go for adaptive thresholding. In this, the algorithm calculate the threshold for a small regions of the image. So we get different thresholds for different regions of the same image and it gives us better results for images with varying illumination.

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('dave.jpg',0)
img = cv2.medianBlur(img,5)

ret,th1 = cv2.threshold(img,127,255,cv2.THRESH_BINARY)
th2 = cv2.adaptiveThreshold(img,255,cv2.ADAPTIVE_THRESH_MEAN_C,\
            cv2.THRESH_BINARY,11,2)
th3 = cv2.adaptiveThreshold(img,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,\
            cv2.THRESH_BINARY,11,2)

titles = ['Original Image', 'Global Thresholding (v = 127)',
            'Adaptive Mean Thresholding', 'Adaptive Gaussian Thresholding']
images = [img, th1, th2, th3]

for i in xrange(4):
    plt.subplot(2,2,i+1),plt.imshow(images[i],'gray')
    plt.title(titles[i])
    plt.xticks([]),plt.yticks([])
plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/ada_threshold.jpg">
</p>

# Transformations
OpenCV provides two transformation functions, `cv2.warpAffine` and `cv2.warpPerspective`, with which you can have all kinds of transformations. `cv2.warpAffine` takes a 2x3 transformation matrix while `cv2.warpPerspective` takes a 3x3 transformation matrix as input.

## Translation
Translation is the shifting of object’s location. If you know the shift in (x,y) direction, let it be (t_x,t_y), you can create the transformation matrix M as follows:

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/math/22fe551f03b8e94f1a7a75731a660f0163030540.png">
</p>

You can take make it into a Numpy array of type np.float32 and pass it into `cv2.warpAffine()` function. See below example for a shift of (100,50):

**Example:**
```python3
import cv2
import numpy as np

img = cv2.imread('messi5.jpg',0)
rows,cols = img.shape

M = np.float32([[1,0,100],[0,1,50]])
dst = cv2.warpAffine(img,M,(cols,rows))

cv2.imshow('img',dst)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/translation.jpg">
</p>

## Rotation
Rotation of an image for an angle theta is achieved by the transformation matrix of the form

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/math/f3a6bed945808a1f3a9df71b260f68f8e653af95.png">
</p>

To find this transformation matrix, OpenCV provides a function, `cv2.getRotationMatrix2D`. Check below example which rotates the image by 90 degree with respect to center without any scaling.

**Example:**
```python3
img = cv2.imread('messi5.jpg',0)
rows,cols = img.shape

M = cv2.getRotationMatrix2D((cols/2,rows/2),90,1)
dst = cv2.warpAffine(img,M,(cols,rows))
```

## Affine Transformation
In affine transformation, all parallel lines in the original image will still be parallel in the output image. To find the transformation matrix, we need three points from input image and their corresponding locations in output image. Then `cv2.getAffineTransform` will create a 2x3 matrix which is to be passed to `cv2.warpAffine`.

**Example:**
```python3
img = cv2.imread('drawing.png')
rows,cols,ch = img.shape

pts1 = np.float32([[50,50],[200,50],[50,200]])
pts2 = np.float32([[10,100],[200,50],[100,250]])

M = cv2.getAffineTransform(pts1,pts2)

dst = cv2.warpAffine(img,M,(cols,rows))

plt.subplot(121),plt.imshow(img),plt.title('Input')
plt.subplot(122),plt.imshow(dst),plt.title('Output')
plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/affine.jpg">
</p>

## Perspective Transformation
For perspective transformation, you need a 3x3 transformation matrix. Straight lines will remain straight even after the transformation. To find this transformation matrix, you need 4 points on the input image and corresponding points on the output image. Among these 4 points, 3 of them should not be collinear. Then transformation matrix can be found by the function `cv2.getPerspectiveTransform`. Then apply `cv2.warpPerspective` with this 3x3 transformation matrix.

**Example:**
```python3
img = cv2.imread('sudokusmall.png')
rows,cols,ch = img.shape

pts1 = np.float32([[56,65],[368,52],[28,387],[389,390]])
pts2 = np.float32([[0,0],[300,0],[0,300],[300,300]])

M = cv2.getPerspectiveTransform(pts1,pts2)

dst = cv2.warpPerspective(img,M,(300,300))

plt.subplot(121),plt.imshow(img),plt.title('Input')
plt.subplot(122),plt.imshow(dst),plt.title('Output')
plt.show()
```

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/perspective.jpg">
</p>

# 2D Convolution ( Image Filtering )
As for one-dimensional signals, images also can be filtered with various low-pass filters (LPF), high-pass filters (HPF), etc. A LPF helps in removing noise, or blurring the image. A HPF filters helps in finding edges in an image.

OpenCV provides a function, `cv2.filter2D()`, to convolve a kernel with an image. As an example, we will try an averaging filter on an image. A 5x5 averaging filter kernel can be defined as follows:

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/math/220e403e44b16ea8e05d350c4ce69e9aedff5bd1.png">
</p>

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('opencv_logo.png')

kernel = np.ones((5,5),np.float32)/25
dst = cv2.filter2D(img,-1,kernel)

plt.subplot(121),plt.imshow(img),plt.title('Original')
plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(dst),plt.title('Averaging')
plt.xticks([]), plt.yticks([])
plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/filter.jpg">
</p>

# Image Blurring (Image Smoothing)
Image blurring is achieved by convolving the image with a low-pass filter kernel. It is useful for removing noise. It actually removes high frequency content (e.g: noise, edges) from the image resulting in edges being blurred when this is filter is applied. (Well, there are blurring techniques which do not blur edges). OpenCV provides mainly four types of blurring techniques.

## Averaging
This is done by convolving the image with a normalized box filter. It simply takes the average of all the pixels under kernel area and replaces the central element with this average. This is done by the function `cv2.blur()` or `cv2.boxFilter()`. Check the docs for more details about the kernel.

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('opencv_logo.png')

blur = cv2.blur(img,(5,5))

plt.subplot(121),plt.imshow(img),plt.title('Original')
plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(blur),plt.title('Blurred')
plt.xticks([]), plt.yticks([])
plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/blur.jpg">
</p>

## Gaussian Filtering

**Example:**
```python3
blur = cv2.GaussianBlur(img,(5,5),0)
```

## Median Filtering
Here, the function `cv2.medianBlur()` computes the median of all the pixels under the kernel window and the central pixel is replaced with this median value. This is highly effective in removing __salt-and-pepper__ noise.

**Note:** The kernel size must be a positive odd integer.

**Example:**
```python3
median = cv2.medianBlur(img,5)
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/median.jpg">
</p>

## Bilateral Filtering

**Example:**
```python3
blur = cv2.bilateralFilter(img,9,75,75)
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/bilateral.jpg">
</p>

**Exercises:** Take an image, add Gaussian noise and salt and pepper noise, compare the effect of blurring via box, Gaussian, median and bilateral filters for both noisy images, as you change the level of noise.

# Morphological Transformations
Morphological transformations are some simple operations based on the image shape. It is normally performed on binary images. It needs two inputs, one is our original image, second one is called structuring element or kernel which decides the nature of operation. Two basic morphological operators are Erosion and Dilation. We will see them one-by-one with help of following image:

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/j.png">
</p>

## Erosion

**Example:**
```python3
import cv2
import numpy as np

img = cv2.imread('j.png',0)
kernel = np.ones((5,5),np.uint8)
erosion = cv2.erode(img,kernel,iterations = 1)
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/erosion.png">
</p>

## Dilation

**Example:**
```python3
dilation = cv2.dilate(img,kernel,iterations = 1)
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/dilation.png">
</p>

# Image Gradients
OpenCV provides three types of gradient filters or High-pass filters, Sobel, Scharr and Laplacian. We will see each one of them.

## Laplacian Derivatives

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('dave.jpg',0)

laplacian = cv2.Laplacian(img,cv2.CV_64F)
sobelx = cv2.Sobel(img,cv2.CV_64F,1,0,ksize=5)
sobely = cv2.Sobel(img,cv2.CV_64F,0,1,ksize=5)

plt.subplot(2,2,1),plt.imshow(img,cmap = 'gray')
plt.title('Original'), plt.xticks([]), plt.yticks([])
plt.subplot(2,2,2),plt.imshow(laplacian,cmap = 'gray')
plt.title('Laplacian'), plt.xticks([]), plt.yticks([])
plt.subplot(2,2,3),plt.imshow(sobelx,cmap = 'gray')
plt.title('Sobel X'), plt.xticks([]), plt.yticks([])
plt.subplot(2,2,4),plt.imshow(sobely,cmap = 'gray')
plt.title('Sobel Y'), plt.xticks([]), plt.yticks([])

plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/gradients.jpg">
</p>

## Cany Edge Detector
Canny Edge Detection is a popular edge detection algorithm. It was developed by John F. Canny in 1986.

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('messi5.jpg',0)
edges = cv2.Canny(img,100,200)

plt.subplot(121),plt.imshow(img,cmap = 'gray')
plt.title('Original Image'), plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(edges,cmap = 'gray')
plt.title('Edge Image'), plt.xticks([]), plt.yticks([])

plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/canny1.jpg">
</p>

# Contours
Contours can be explained simply as a curve joining all the continuous points (along the boundary), having same color or intensity. The contours are a useful tool for shape analysis and object detection and recognition.

**Example:**
```python3
import numpy as np
import cv2

im = cv2.imread('test.jpg')
imgray = cv2.cvtColor(im,cv2.COLOR_BGR2GRAY)
ret,thresh = cv2.threshold(imgray,127,255,0)
image, contours, hierarchy = cv2.findContours(thresh,cv2.RETR_TREE,cv2.CHAIN_APPROX_SIMPLE)
```

## How to draw the contours?
To draw the contours, cv2.drawContours function is used. It can also be used to draw any shape provided you have its boundary points. Its first argument is source image, second argument is the contours which should be passed as a Python list, third argument is index of contours (useful when drawing individual contour. To draw all contours, pass -1) and remaining arguments are color, thickness etc.

**Example:**
```python3
# To draw all the contours in an image
img = cv2.drawContours(img, contours, -1, (0,255,0), 3)

# To draw an individual contour, say 4th contour
img = cv2.drawContours(img, contours, 3, (0,255,0), 3)

# But most of the time, below method will be useful
cnt = contours[4]
img = cv2.drawContours(img, [cnt], 0, (0,255,0), 3)
```

## Contour Features
To find the different features of contours, like area, perimeter, centroid, bounding box etc we need to use different functions. We will check some of the most important of them here.

### Moments
Image moments help you to calculate some features like center of mass of the object, area of the object etc.

**Example:**
```python3
import cv2
import numpy as np

img = cv2.imread('star.jpg',0)
ret,thresh = cv2.threshold(img,127,255,0)
contours,hierarchy = cv2.findContours(thresh, 1, 2)

cnt = contours[0]
M = cv2.moments(cnt)
print M

cx = int(M['m10']/M['m00'])
cy = int(M['m01']/M['m00'])
```

### Contour Area

**Example:**
```python3
area = cv2.contourArea(cnt)
```

### Contour Perimeter
It is also called arc length. It can be found out using `cv2.arcLength()` function. Second argument specify whether shape is a closed contour (if passed True), or just a curve.

**Example:**
```python3
perimeter = cv2.arcLength(cnt,True)
```

**Note:** There are many other functions for contour features too.

## Contour Properties
Here we will learn to extract some frequently used properties of object.

### Aspect Ratio
It is the ratio of width to height of bounding rect of the object.

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/math/f9b59fc75e892c6f0b6b5cefb322c048f41d1e81.png">
</p>

**Example:**
```python3
x,y,w,h = cv2.boundingRect(cnt)
aspect_ratio = float(w)/h
```

### Equivalent Diameter
Equivalent Diameter is the diameter of the circle whose area is same as the contour area.

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/math/dd455145891023674d52ad7f48d9ff5a2613e49b.png">
</p>

**Example:**
```python3
area = cv2.contourArea(cnt)
equi_diameter = np.sqrt(4*area/np.pi)
```

### Orientation
Orientation is the angle at which object is directed. Following method also gives the Major Axis and Minor Axis lengths.

**Example:**
```python3
(x,y),(MA,ma),angle = cv2.fitEllipse(cnt)
```

### Mask and Pixel Points
In some cases, we may need all the points which comprises that object.

**Example:**
```python3
mask = np.zeros(imgray.shape,np.uint8)
cv2.drawContours(mask,[cnt],0,255,-1)
pixelpoints = np.transpose(np.nonzero(mask))
#pixelpoints = cv2.findNonZero(mask)
```

### Max , Min Value and their locations
We can find these parameters using a mask image.

**Example:**
```python3
min_val, max_val, min_loc, max_loc = cv2.minMaxLoc(imgray,mask = mask)
```

### Mean Color or Mean Intensity
Here, we can find the average color of an object. Or it can be average intensity of the object in grayscale mode. We again use the same mask to do it.

**Example:**
```python3
mean_val = cv2.mean(im,mask = mask)
```

### Extreme Points
Extreme Points means topmost, bottommost, rightmost and leftmost points of the object.

**Example:**
```python3
leftmost = tuple(cnt[cnt[:,:,0].argmin()][0])
rightmost = tuple(cnt[cnt[:,:,0].argmax()][0])
topmost = tuple(cnt[cnt[:,:,1].argmin()][0])
bottommost = tuple(cnt[cnt[:,:,1].argmax()][0])
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/extremepoints.jpg">
</p>

## Contours Hierarchy

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/ccomp_hierarchy.png">
</p>

# Match Shapes
OpenCV comes with a function cv2.matchShapes() which enables us to compare two shapes, or two contours and returns a metric showing the similarity. The lower the result, the better match it is. It is calculated based on the hu-moment values.

**Example:**
```python3
import cv2
import numpy as np

img1 = cv2.imread('star.jpg',0)
img2 = cv2.imread('star2.jpg',0)

ret, thresh = cv2.threshold(img1, 127, 255,0)
ret, thresh2 = cv2.threshold(img2, 127, 255,0)
contours,hierarchy = cv2.findContours(thresh,2,1)
cnt1 = contours[0]
contours,hierarchy = cv2.findContours(thresh2,2,1)
cnt2 = contours[0]

ret = cv2.matchShapes(cnt1,cnt2,1,0.0)
print ret
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/matchshapes.jpg">
</p>

* Matching Image A with itself = 0.0
* Matching Image A with Image B = 0.001946
* Matching Image A with Image C = 0.326911

See, even image rotation doesn’t affect much on this comparison.

**Exercise:** Compare images of digits or letters using `cv2.matchShapes()` (That would be a simple step towards OCR).

[[Next Page]](https://github.com/telecomp/OpenCV/wiki/Histogram "Histogram")