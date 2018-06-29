The metric used for segmentation is intersection over union (IoU). The metric takes the components in both the predicted and the ground truth image. It then takes the intersection over union of the area of each component and if it is greater than a specified threshold value, it counts as a true positive (TP). Those components where it is less than the threshold are false negatives (FN). Components where there are no resulting truth components are counted as false positives (FP). The total metric is then given as:  
  
` TP / (TP + FP + FN) `  
  
I then calculated the mean IoU over all images for a variety of different FCN architectures:

* Threshold FCN (1 conv layer): 0.157756
* UNet-all (trained on all images): 0.302674
* UNet-split (two different UNets): 0.529315

# On black images:

## With Unet-all:
` IoU = 0.335427 `
[[/images/iou_hist_black_all.png|ihba]]

## With Unet-split:
` IoU = 0.612944 `  
[[/images/iou_hist_black.png|ihb]]

#On white images:

## With Unet-all:
` IoU = 0.155509 `  
[[/images/iou_hist_white_all.png|ihwa]]
  
## White Unet-split:
` IoU = 0.285417`  
[[/images/iou_hist_white_white.png|ihww]]
  
The histogram for the split UNet, where the highest performing black network is used on black images and the highest performing white network is used on white images is as follows:

[[/images/iou_hist_split2.png|ihs]]
  
whereas the histogram for the single UNet trained on all images is as follows:

[[/images/iou_hist_all2.png|iha]]