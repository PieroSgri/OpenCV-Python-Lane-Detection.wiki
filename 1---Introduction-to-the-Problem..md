What we want to accomplish is processing a driving video (the code can be adapted to process live stream too) applying various image processing techniques to detect the lane in which the car is currently driving.

The source videos provided are FullHD, it is possible to process them with the original resolution or resize them for quicker computation.

Here's a screenshot providing an idea of the output:  
![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/Example.png)

Overall the script has decent performance, but is worth considering that the original goal was displaying the result so no great effort were made toward optimizations.

In the following pages the whole procedure is explained in detail with execution times and various comparisons between different resolutions.