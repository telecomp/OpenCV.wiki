[[Home Page]](https://github.com/telecomp/OpenCV/wiki "Home Page")  
[[Previous Page]](https://github.com/telecomp/OpenCV/wiki/Background-Subtraction "Background Subtraction")

If we have two images of same scene, we can get depth information from that in an intuitive way. Below is an image and some simple mathematical formulas which proves that intuition.

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/stereo_depth.jpg">
</p>

The above diagram contains equivalent triangles. Writing their equivalent equations will yield us following result:

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/math/4415d16afe56fe75cab0d4d9763e448311fd6720.png">
</p>

x and x' are the distance between points in image plane corresponding to the scene point 3D and their camera center. B is the distance between two cameras (which we know) and f is the focal length of camera (already known). So in short, above equation says that the depth of a point in a scene is inversely proportional to the difference in distance of corresponding image points and their camera centers. So with this information, we can derive the depth of all pixels in an image.

So it finds corresponding matches between two images. We have already seen how epiline constraint make this operation faster and accurate. Once it finds matches, it finds the disparity.

**Example:**
```python3
import numpy as np
import cv2
from matplotlib import pyplot as plt

imgL = cv2.imread('tsukuba_l.png',0)
imgR = cv2.imread('tsukuba_r.png',0)

stereo = cv2.createStereoBM(numDisparities=16, blockSize=15)
disparity = stereo.compute(imgL,imgR)
plt.imshow(disparity,'gray')
plt.show()
```

**Result:**
Below image contains the original image (left) and its disparity map (right). As you can see, result is contaminated with high degree of noise. By adjusting the values of numDisparities and blockSize, you can get better results.

<p align="center">
<img src="https://opencv-python-tutroals.readthedocs.io/en/latest/_images/disparity_map.jpg">
</p>

[[Next Page]](https://github.com/telecomp/OpenCV/wiki/Object-Detection "Object Detection")