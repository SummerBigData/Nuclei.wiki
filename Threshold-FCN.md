This week, I mainly worked on the task of appropriately thresholding each input image as opposed how to separate overlapping components once thresholding is done.

I mainly experimented with fully convolution neural networks or FCNs. The architecture of FCNs allow variable-sized inputs to be fed into the network. All of my networks had one convolutional layer with either 8 or 16 filters and a window size of 2-4.

The first FCN I implemented was to transform the input images to the eroded total masks. Erosion simply erodes the borders of an image like so:

[[/images/erode_ex1.png|ee1]]
[[/images/erode_ex2.ong|ee2]]

The results of the initial network are shown in the following two examples:

[[/images/thresh_fcn_erode1.png|tfe1]]
[[/images/thresh_fcn_erode2.png|tfe2]]
[[/images/thresh_fcn_erode3.png|tfe3]]
[[/images/thresh_fcn_erode4.png|tfe4]]

My next attempt was to first denoise the input and retrain the network. These result can be seen to be marginally better:

[[/images/thresh_fcn_denoise1.png|tfd1]]
[[/images/thresh_fcn_denoise2.png|tfd2]]
[[/images/thresh_fcn_denoise3.png|tfd3]]