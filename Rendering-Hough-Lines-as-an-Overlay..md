At this point we're mostly over, the last step is to render those lines as an overlay.  

**Important Note:** _If the goal is to find only those lines and do something with them, like self-driving or similar we do not need to render those lines at all, infact rendering those lines will only impact performance and the computer itself do not need it to understand where the lines are in the image._  

![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/img2.png)  

Easy to notice that multiple line are drew, this happen because the Hough Transform algorithm itself returns back the coordinates of every line found.  

To make the overlay look nicer and cleaner is possible to group together left lines and right lines which is easily done by checking the slope of those lines, if the slope is negative the lines belong to the left group otherwise they belong to the right group.  

Once we do that, we can render a single line by averaging the lines in each group into a single line, sounds easy enough but in practice it adds a considerable chunk of code.  

This approach was tested but led to numerous side problems including slowing too much the code due to the amount of assertions needed to prevent many portions of code crashing if the returned lines where of type None, meaning no lines where found.  
In addition to that, skipping the frames with no lines found to prevent crashing led to an unconsistent playback of the video with numerous frames being skipped.

```python
def LinesDrawer(frame, lines, color=[255, 100, 0], thickness=8):
    if lines is None:
        return

    # Make a copy of the original image
    img = np.copy(frame)

    # Create a blank image with the same size as the original
    line_img = np.zeros((img.shape[0], img.shape[1], 3), dtype=np.uint8, )

    # Draw the lines on the new blank image
    for line in lines:
        for x1, y1, x2, y2 in line:
            cv2.line(line_img, (x1, y1), (x2, y2), color, thickness)

    # Merge the two image, the original and the one with lines
    img = cv2.addWeighted(img, 0.8, line_img, 1, 0)

    return img
```