In this page a bit of the mathematics behind edge detection is explained, without unnecessary details or formalism.

Since we want to talk in mathematical terms let's "transform" our image into a "mathematical object":  
![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/Pixel.png)

An image is simply an 2-Dimensions Array with each element representing a pixel intesity value.  

**So what actually defines an edge?**  

![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/road.png)  

Looking at the image from this perspective, we can notice how edges are simply the **areas of an image where a steep change in pixel color intensity value occurs.**  
 
[John F. Canny](https://en.wikipedia.org/wiki/Canny_edge_detector) developed an algorithm to do exactly this detection and OpenCV is already packed with this algorithm.  
Since we only need to detect changes in pixel values we cut out the colors and turn our image from RGB that has three channels to a grayscale image that only has one channel, thus making computation faster.

```python
        # Transform current frame into grayscale
        grayscale = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

        # Apply Canny Edge Detection to current frame the two value are detection thresholds
        canny = cv2.Canny(grayscale, 100, 200)

        # Crop the frame, it returns the frame containing only the region of interest
        canny = CropFrame(canny)
```