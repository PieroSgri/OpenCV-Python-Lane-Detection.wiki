Instead of rushing to processing a video, is worth stating the obvious: a video is just **sequence of frames**, of images.

![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/img1.png)  

In the above image, the lane markers are obvious to any human observer.  
Humans process things in an image **intuitively**, we can detect the lanes and every other object in the scene, such as other vehicles, road signs, landscape.  

Altough many objects in the scene can be quite complex to understand for a computer, we can implement a fairly simple algorithm to detect lane markers, infact those markers are relatively easy to process for a computer, they're basically a more or less straight line with a color in high contrast with the road color.

With that approach in mind, we can notice that there's **a lot** of **useless** information in the image..  
..like 80% of it!  
If we want to "teach" a computer how to detect road lanes there's no need to waste computational power to process useless informations.  

So here's an hint:  
![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/img3.png)  

**We can cut out all the useless information to process only what we actually need.**  
So this mark a starting point for our frame processing algorithm.  
**Note:** I was bored to do mathematical calculations so I tried a bunch of values to find the best ones.   
```python
    # Define the region of interest, those values are obtained with a trial and error approach
    top_left = [frame.shape[1] / 2 - frame.shape[1] / 20, frame.shape[0] / 2 + frame.shape[0] / 6]
    top_right = [frame.shape[1] / 2 + frame.shape[1] / 20, frame.shape[0] / 2 + frame.shape[0] / 6]
    lower_left = [frame.shape[1] / 4, frame.shape[0]]
    lower_right = [frame.shape[1] - frame.shape[1] / 4, frame.shape[0]]

    vertices = [np.array([lower_left, top_left, top_right, lower_right], dtype=np.int32)]

    # Define a matrix of zeros that matches the frame height/width
    mask = np.zeros_like(frame)

    # Retrieve the number of color channels of the frame
    if len(frame.shape) > 2:
        channel_count = frame.shape[2]
        # Create a match color with the same color channel counts
        match_mask_color = (255,) * channel_count
    else:
        match_mask_color = 255

    # Fill the blank matrix with pixels only in the area that match
    cv2.fillPoly(mask, vertices, match_mask_color)

    # Returning the frame only where mask pixels match to cut out the unnecessary region
    frame = cv2.bitwise_and(frame, mask)
```