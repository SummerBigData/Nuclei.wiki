Two refinements were made to the U-Nets from the previous week that have improved accuracy.   
For the black U-Net, instead of the metric being the mean IoU over thresholds 0.5-0.95, it was only evaluated over 0.9. This lead to decreased IoU while training but when evaluating over the mean from 0.5-0.95, the metric improved by several percent.  
FOr the white U-Net, data augmentation was used. The augmentation method was a random transformation with the most important aspects being: a rotation from -15 to 15 degrees and a scaling (independent in each direction) of 0.65 to 1.35.  
# Results
## Black:
`IoU: 0.612944 -> 0.630577`
[[/images/iou_hist_black.png|ihb]]
[[/images/iou_hist_black_strictiou.png|ihbs]]
  
## White:
`IoU: 0.285417 -> 0.306296`
[[/images/iou_hist_white_white.png|ihww]]
[[/images/iou_hist_white_aug.png|ihwa]]
  
## Total:
`IoU: 0.529315 -> 0.570561`
[[/images/iou_hist_split2.png|ihs]]
[[/images/iou_hist_curr_best_train.png|ihcbt]]