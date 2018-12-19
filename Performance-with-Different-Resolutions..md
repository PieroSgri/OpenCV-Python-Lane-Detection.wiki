After all the procedures already described we have to implement the same concepts to an entire video, which simply means that we have to loop over all the frames one by one and process them.  

While processing a single image is nearly instantaneous, processing an entire video while also reproducing it in real time is not trivial to handle.

**Note 1:** Benchmark made on a system running an AMD FX-8350 at 4.00 GHz. (The implementation rely only on CPU).

**Note 2:** The Benchmarking process may vary a lot between platforms, by instance, Numpy is known to run quite faster on Intel architecture, and a consistent portion of codes uses Numpy, Python-OpenCV module also rely on Numpy.

**Note 3:** Benchmarking was made using the Driving1.mp4 video found in SourceVideo folder, which is a 25 seconds FullHD 30 Fps video.

**Note 4:** In certain cases the displayed output is resized to fit the screen but the coomputation were made on the original size.


### Benchmark Full Visualization (Overlay + Canny Frame attached) with NO RESIZE:
```
Total elapsed time: 49.6049946 Seconds

Time taken by Image Conversion is: 11.783978701999967 Seconds which is 23.76 % of total time.
Standard Deviation for Image Conversion is: 0.0013286402291804733 Seconds

Time taken by Hough Transform is: 4.375555997999996 Seconds which is 8.82 % of total time.
Standard Deviation for Hough Transform is: 0.0009774479558186079 Seconds

Time taken for Drawing Lines is: 12.453962111000003 Seconds which is 25.11 % of total time.

Time taken for Visualizing is: 14.95407267100002 Seconds which is 30.15 % of total time.
```

### Benchmark Normal Visualization (Overlay only) with NO RESIZE:
```
Total elapsed time: 39.462140022 Seconds

Time taken by Image Conversion is: 12.282024257000023 Seconds which is 31.12 % of total time.
Standard Deviation for Image Conversion is: 0.001990290667968796 Seconds

Time taken by Hough Transform is: 4.362018150999981 Seconds which is 11.05 % of total time.
Standard Deviation for Hough Transform is: 0.0008865269082690457 Seconds

Time taken for Drawing Lines is: 12.507772063 Seconds which is 31.7 % of total time.

Time taken for Visualizing is: 4.392931666999976 Seconds which is 11.13 % of total time.

```

### Benchmark Full Visualization (Overlay + Canny Frame attached) with 720p RESIZE:
```
Total elapsed time: 30.739679716999998 Seconds

Time taken by Image Conversion is: 5.134469337999967 Seconds which is 16.7 % of total time.
Standard Deviation for Image Conversion is: 0.0007340496479181773 Seconds

Time taken by Hough Transform is: 2.161521722999939 Seconds which is 7.03 % of total time.
Standard Deviation for Hough Transform is: 0.0004439242948943805 Seconds

Time taken for Drawing Lines is: 5.555272071000029 Seconds which is 18.07 % of total time.

Time taken for Visualizing is: 9.414700309000064 Seconds which is 30.63 % of total time.
```

### Benchmark Normal Visualization (Overlay only) with 720p RESIZE:
```
Total elapsed time: 23.236451495 Seconds

Time taken by Image Conversion is: 4.965419054000047 Seconds which is 21.37 % of total time.
Standard Deviation for Image Conversion is: 0.0007203091586485169 Seconds

Time taken by Hough Transform is: 2.15176215000002 Seconds which is 9.26 % of total time.
Standard Deviation for Hough Transform is: 0.00046383102808824516 Seconds

Time taken for Drawing Lines is: 5.499472781999975 Seconds which is 23.67 % of total time.

Time taken for Visualizing is: 1.9280832380000092 Seconds which is 8.3 % of total time.

```

### Benchmark Full Visualization (Overlay + Canny Frame attached) with 480p RESIZE:
```
Total elapsed time: 15.176053476 Seconds

Time taken by Image Conversion is: 1.833578345999984 Seconds which is 12.08 % of total time.
Standard Deviation for Image Conversion is: 0.0004962400904562341 Seconds

Time taken by Hough Transform is: 0.8181935499999885 Seconds which is 5.39 % of total time.
Standard Deviation for Hough Transform is: 0.00023012318279279424 Seconds

Time taken for Drawing Lines is: 2.1646906959999876 Seconds which is 14.26 % of total time.

Time taken for Visualizing is: 3.107637125999992 Seconds which is 20.48 % of total time.

```

### Benchmark Normal Visualization (Overlay only) with 480p RESIZE:
```
Total elapsed time: 13.677059426 Seconds

Time taken by Image Conversion is: 1.6855121039999847 Seconds which is 12.32 % of total time.
Standard Deviation for Image Conversion is: 0.0005162394738638933 Seconds

Time taken by Hough Transform is: 0.8605465630000089 Seconds which is 6.29 % of total time.
Standard Deviation for Hough Transform is: 0.00023090522298276775 Seconds

Time taken for Drawing Lines is: 2.1373925490000003 Seconds which is 15.63 % of total time.

Time taken for Visualizing is: 1.8710221770000022 Seconds which is 13.68 % of total time.

```

## Results Analysis:

The most notable and obvious result is how resolution affects time used for image conversion even if we are making those conversion with OpenCV module which provide Python bindings to C++, thus runs faster than pure Python.

Unexpectedly Hough Transform, which is an heavy function to compute, is not consuming much time at all using approximately half of the time used by conversions.  
However is worth noticing that Hough Transform, differently from the other tasks, is not depending much on the resolution since the function is computing only the cropped part of the image.  

Another nice thing to notice is how non-trivial is the task of rendering the lines and visualizing the frames.  
(Note that Visualizing Time is the time used by the code portion that plays the frame in sequence).

**As we can see in the plot below the processing time scales linearly with the resolution.**

### Plotting of Processing Time over Resolutions:

![](https://github.com/PieroSgri/OpenCV-Python-Lane-Detection/blob/master/WikiImage/Plotting.png)

