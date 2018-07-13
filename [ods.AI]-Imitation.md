After running out of ideas, I decided to see if I could recreated or put my own spin on some of the results of the first place finishers in the 2018 Kaggle Data Science Bowl, the ods.AI team.

## Two Channel Output
The first thing they specified that they did was to train a U-Net on two-channel targets:

1. the eroded masks
2. the boundaries between the masks

Here are two examples of such images:

[[/images/multchan-1.png|mc1]]
[[/images/multchan-2.png|mc2]]

Training a U-Net on these images did not seem to be fruitful:

[[/images/wmap-1.png|wm1]]
[[/images/wmap-2.png|wm2]]

## Ten Channel Output
The next thing they specified was that they actually performed _multiclass_ classification to identify separate masks (instance segmentation) rather than _binary_ classification to just distinguish foreground from background (semantic segmentation). This would eliminate the need for separating the masks with post processing.  

My method for implementing this was to pick the nine largest masks from each input image, label them 1-9 (with 0 as background) then "delete" each of those nine masks from the input image and repeat the process until there are less than nine masks remaining. Here are some animated gifs of the process:

[[/images/pmap_w.gif|pw]]
[[/images/pmap_b.gif|pb]]

Right now, to delete the masks, I am just filling them in with the mean pixel value of the entire image. It isn't perfect so if this method proves promising, I may put in some time to implement a better algorithm for this.  
  
The output for such a U-Net would be of shape `(x_in, y_in, 10)` after being passed through a softmax layer, there is a probability for each pixel to be either the background (0) or one of the nine masks (1-9).