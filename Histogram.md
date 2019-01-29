[[Home Page]](https://github.com/telecomp/OpenCV/wiki "Home Page")  
[[Previous Page]](https://github.com/telecomp/OpenCV/wiki/Image-Processing "Image Processing")

histogram is a graph or plot, which gives you an overall idea about the intensity distribution of an image. It is a plot with pixel values (ranging from 0 to 255, not always) in X-axis and corresponding number of pixels in the image on Y-axis.

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/histogram_sample.jpg">
</p>

You can see the image and its histogram. (Remember, this histogram is drawn for grayscale image, not color image). Left region of histogram shows the amount of darker pixels in image and right region shows the amount of brighter pixels. From the histogram, you can see dark region is more than brighter region, and amount of midtones (pixel values in mid-range, say around 127) are very less.

We use `cv2.calcHist()` function to find the histogram.

**Example:**
```python3
img = cv2.imread('home.jpg',0)
hist = cv2.calcHist([img],[0],None,[256],[0,256])
```

Numpy also provides you a function, np.histogram().

**Example:**
```python3
hist,bins = np.histogram(img.ravel(),256,[0,256])
```

**Note:** OpenCV function is more faster than (around 40X) than np.histogram(). So stick with OpenCV function.

# Plotting Histograms
Matplotlib comes with a histogram plotting function. It directly finds the histogram and plot it. You need not use `calcHist()` or `np.histogram()` function to find the histogram.

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('home.jpg',0)
plt.hist(img.ravel(),256,[0,256]); plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/histogram_matplotlib.jpg">
</p>

Or you can use normal plot of matplotlib, which would be good for BGR plot. For that, you need to find the histogram data first.

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('home.jpg')
color = ('b','g','r')
for i,col in enumerate(color):
    histr = cv2.calcHist([img],[i],None,[256],[0,256])
    plt.plot(histr,color = col)
    plt.xlim([0,256])
plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/histogram_rgb_plot.jpg">
</p>

You can deduct from the above graph that, blue has some high value areas in the image (obviously it should be due to the sky)

## Histogram of a Mask
We used cv2.calcHist() to find the histogram of the full image. What if you want to find histograms of some regions of an image? Just create a mask image with white color on the region you want to find histogram and black otherwise. Then pass this as the mask.

**Example:**
```python3
img = cv2.imread('home.jpg',0)

# create a mask
mask = np.zeros(img.shape[:2], np.uint8)
mask[100:300, 100:400] = 255
masked_img = cv2.bitwise_and(img,img,mask = mask)

# Calculate histogram with mask and without mask
# Check third argument for mask
hist_full = cv2.calcHist([img],[0],None,[256],[0,256])
hist_mask = cv2.calcHist([img],[0],mask,[256],[0,256])

plt.subplot(221), plt.imshow(img, 'gray')
plt.subplot(222), plt.imshow(mask,'gray')
plt.subplot(223), plt.imshow(masked_img, 'gray')
plt.subplot(224), plt.plot(hist_full), plt.plot(hist_mask)
plt.xlim([0,256])

plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/histogram_masking.jpg">
</p>

See the result. In the histogram plot, blue line shows histogram of full image while green line shows histogram of masked region.

# Histogram Equalization
Consider an image whose pixel values are confined to some specific range of values only. For eg, brighter image will have all pixels confined to high values. But a good image will have pixels from all regions of the image. So you need to stretch this histogram to either ends (as given in below image, from wikipedia) and that is what Histogram Equalization does (in simple words). This normally improves the contrast of the image.

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/histogram_equalization.png">
</p>

OpenCV has a function to do this, `cv2.equalizeHist()`. Its input is just grayscale image and output is our histogram equalized image.

**Example:**
```python3
img = cv2.imread('wiki.jpg',0)
equ = cv2.equalizeHist(img)
res = np.hstack((img,equ)) #stacking images side-by-side
cv2.imwrite('res.png',res)
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/equalization_opencv.jpg">
</p>

So now you can take different images with different light conditions, equalize it and check the results.

**Note:** Histogram equalization is good when histogram of the image is confined to a particular region. It won’t work good in places where there is large intensity variations where histogram covers a large region, ie both bright and dark pixels are present.

# 2D Histograms
In the Previous subsection, we calculated and plotted one-dimensional histogram. It is called one-dimensional because we are taking only one feature into our consideration, ie grayscale intensity value of the pixel. But in two-dimensional histograms, you consider two features. Normally it is used for finding color histograms where two features are __Hue__ & __Saturation__ values of every pixel.

OpenCV has a function to do this, `cv2.calcHist()`. For color histograms, we need to convert the image from BGR to HSV. (Remember, for 1D histogram, we converted from BGR to Grayscale). For 2D histograms, its parameters will be modified as follows:
* **channels = [0,1]** because we need to process both H and S plane.
* **bins = [180,256]** 180 for H plane and 256 for S plane.
* **range = [0,180,0,256]** Hue value lies between 0 and 180 & Saturation lies between 0 and 256.

**Example:**
```python3
import cv2
import numpy as np

img = cv2.imread('home.jpg')
hsv = cv2.cvtColor(img,cv2.COLOR_BGR2HSV)

hist = cv2.calcHist([hsv], [0, 1], None, [180, 256], [0, 180, 0, 256])
```

There are two methods for plotting 2D Histogram, `cv2.imshow()` and Using Matplotlib. We can use matplotlib.pyplot.imshow() function to plot 2D histogram with different color maps. It gives us much more better idea about the different pixel density. But this also, doesn’t gives us idea what color is there on a first look, unless you know the Hue values of different colors. Still I prefer this method. It is simple and better.

**Example:**
```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('home.jpg')
hsv = cv2.cvtColor(img,cv2.COLOR_BGR2HSV)
hist = cv2.calcHist( [hsv], [0, 1], None, [180, 256], [0, 180, 0, 256] )

plt.imshow(hist,interpolation = 'nearest')
plt.show()
```

**Result:**
<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/2dhist_matplotlib.jpg">
</p>

[[Next Page]](https://github.com/telecomp/OpenCV/wiki/Fourier-Transform "Fourier Transform")