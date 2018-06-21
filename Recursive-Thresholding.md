Disillusioned with the results of my FCNs, I decided to go a different route. Specifically, I decided to try and perform a version of adaptive thresholding on the input images to get the masks.

The Algorithm:

1. Split the image into quadrants
2. For each quadrant, find the mean pixel value
3. Threshold each quadrant at that pixel value
4. If the thresholded quadrant and the quadrant of the target mask are similar enough, continue
5. Otherwise, repeats steps 1-4 on that quadrant

This algorithm achieves quite good results except for the output masks being very discontinuous. The results are illustrated below:

[[/images/best_t1.png|bt1]]
[[/images/best_t2.png|bt2]]
[[/images/best_t3.png|bt3]]

To combat these discontinuities, I created an FCN that saw the recursively thresholded images as its inputs and the ground truth mask at its targets. Here are those results:

[[/images/smooth1.png|s1]]
[[/images/smooth2.png|s2]]
[[/images/smooth3.png|s3]]

I also created some gifs where the first frame is the thresholded image, the second frame is the result after feeding it through the network, and subsequent frames the result of feeding the previous result through the network again:

[[/images/smoothing_0.gif|sgif0]]
[[/images/smoothing_2.gif|sgif2]]
[[/images/smoothing_3.gif|sgif3]]

Keep in mind that this process still performs terribly in some circumstances:

[[/images/terrible_smooth.png|ts]]