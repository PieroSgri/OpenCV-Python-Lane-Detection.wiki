What we have done so far with our image looks like the following:  

![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/canny.png)  

Now that Canny Edge Detection algorithm has been applied to our image is time to understand, like for the detection of edges, what is the mathematics behind **line detection**.  

To find those lines, we can check lines that intersect multiple edge pixels at once.  
There's a problem however, there are infinite lines that pass through each of the edge pixels, so we can **not** try to find them with a **"brute force"** approach. 
 
To solve this problem we can use a mathematical "tool": [Hough Transform](https://en.wikipedia.org/wiki/Hough_transform)  

Since this is a bit complicated and requires a long explanation we are not going to explain it here, you can follow the attached link to the relative wikipedia page.  
Like for the Canny Detection, OpenCV has already a function to do that:  
**Note:** The parameters of the function defines various things, worth explaining are ```minLineLength=100``` and     ```maxLineGap=2500``` which defines the minimum and max lenght of the line respectively.    

```python
        # Applying Hough Transform
        lines = cv2.HoughLinesP(
            canny,
            rho=6,
            theta=np.pi / 60,
            threshold=200,
            lines=np.array([]),
            minLineLength=100,
            maxLineGap=2500
        )
```