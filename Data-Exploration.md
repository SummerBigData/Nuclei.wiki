Welcome to the Nuclei wiki!

In this Kaggle competition, we are tasked with highlighting all nuclei in an image of cells and returning their placements. Here are some examples of cells with their respective total masks:

[[/images/ex1.png|ex1]]
[[/images/ex2.png|ex2]]
[[/images/ex3.png|ex3]]

The image on the right is every target image (mask) overlayed onto one another. As one can see, there is great variability in the input images and the definition of nuclei.

The general approach taken will be the first try to map each input image to its respective total mask. The rest of the approach will then be devoted to separating each mask from this image.

My first attempt was to perform a simple thresholding on the input images with a value of 25: any pixel value below 25 is sent to 0 (black) and any value above is sent 255 (white). This actually achieves fairly good results on many input images:

[[/images/good_thresh.png|gt]]
[[/images/good_thresh2.png|gt2]]

where in regions, the thresholded image (on the left) appears almost identical to the target mask (on the right). On other inputs the performance is slightly worse:

[[/images/med_thresh.png|mt]]

As one can see, many of the separate nuclei on the right are merged into one on the left. The issue of separation can hopefully be alleviated later in the process.

Even though this process works well on many images, on some it is downright awful:

[[/images/bad_thresh.png|bt]]

This input would clearly be helped if the threshold value of 25 is increased, so more space is black. Therefore, one idea is to train a neural network to learn the threshold value to use for an input image.

The next exploratory step was to use this thresholded image to find the different nuclei in the mask. To do this, I used an algorithm to find the connected components in an image, basically contiguous regions with the same pixel value. For some, the number of components found in the thresholded mask was just about the same as those found in the normal mask:

[[/images/comps1.png|c1]]

In these images, the actual mask in the top left, the components of the actual mask are in the top right, and the analogous images for the thresholded image are on the bottom row. Keep in mind that the number of components in the total mask is not always accurate because many masks overlap.

On some images, these components were not as accurate:

[[/images/comps2-1.png|c2-1]]

It looks like this input could be helped by a higher threshold:

[[/images/comps2-2.png|c2-2]]

This image, with a threshold of 50 instead of 25, looks much better for the given data point. I also experimented with different types of thresholding, Specifically "To Zero" instead of "Binary". In To Zero thresholding, any value above the threshold is assigned its original value while any value below is given 0 (black). As you can see however, this thresholding does not seem to change the number of components found in the image:

[[/images/comps2-3.png|c2-3]]

Here are a few more examples of the thresholded image and resulting components found with different threshold values:

[[/images/comps3-1.png|c3-1]]
[[/images/comps3-2.png|c3-2]]

And another anomalous example:

[[/images/comps4-2.png|c4-2]]
[[/images/comps4-3.png|c4-3]]

My first attempt at splitting possibly overlapping nuclei is to use the following method:

1. Detect the corners of a connected component using a Harris corner detector
2. Use those corners to find a convex hull of the cluster
3. If the area of this hull does not equal the area of the cluster, there is likely overlapping nuclei
4. Given 3, if you can find two corners that are not on the border of the convex hull, take the closest pair of those two points and chop the cluster on the line connecting these corners
5. Repeat steps 1-4 on both of the resulting clusters

The only part of this method that I have tested is the corner-detection part (step 1). Here are some examples of input images and their respective total masks (on the left) and total masks with corners marked in red (on the right):

[[/images/corners-in.png|cin]]
[[/images/corners-out.png|cout]]

and one with a bigger cluster:

[[/images/corners-in2.png|cin2]]
[[/images/corners-out2.png|cout2]]