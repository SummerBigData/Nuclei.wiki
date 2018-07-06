Recently, I realized that we are actually given the solutions to the stage 1 test set (65 images). So I have constructed those images and tested the previous networks on these images.  

## U-Net Split
### Black, IoU: 0.441095
[[/images/iou_hist_black_uneroded_test.png|ihbut]]
### White, IoU: 0.087765
[[/images/iou_hist_white_test.png|ihwt]]
### Total: IoU: 0.375865
[[/images/iou_hist_all_test.png|ihat]]
  
## U-Net Split (refined)
### Black, IoU: 0.473548
[[/images/iou_hist_black_strictiou_test.png|ihbst]]
### White, IoU: 0.069755
[[/images/iou_hist_white_aug_test.png|ihwat]]
### Total, IoU: 0.399002
[[/images/iou_hist_curr_best_test.png|ihcbt]]
  
Clearly, the augmentation isn't helping, so combining the black network from the second network and the white from the first, title total IoU results in: **0.402327**  
[[/images/iou_hist_actual_best_test.png|ihabt]]