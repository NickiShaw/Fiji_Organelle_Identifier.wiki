Welcome to the Fiji_Organelle_Identifier wiki! This page explains the automatic algorithm as well as the manual options for editing electron microscopy photos of skeletal muscle.

# Initial Check

Because the program requires an 8-bit greyscale image, the program checks this before anything else is done, if you do not have the correct image type the following window will appear:

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/8-bit_window.jpg" alt="Initialization manual search window" width="400"/>

If this happens you can easily convert your photo in Fiji by selecting `Image > Type > 8-bit`.

## The following steps are the general outline for the program:
1. Resizing
  - If the input image is more than 1500 X 1500 pixels it is downsized bilinearly (keeping the original aspect ratio)
  - This is the only non-optional step, large images will overload your computer's memory causing it to slow and often crash.
2. [Automatic processing]()
3. :arrow_right_hook: [Filtering]()
4. [Manual edits]()
5. [Save Results]()

# 2. Automatic processing:
Below is a [general outline](https://github.com/NickiShaw/Fiji_Organelle_Identifier/wiki#automatic-processing-outline) of the processing steps involved. Initially, inputs of the maximum and minimum expected size of the particles are taken through the following popup window:

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Expected_size_window.jpg" alt="Initialization manual search window" width="300"/>

These give a general filtering cutoff that helps the algorithm narrow down particle candidates.
If the `Set manual threshold` option is checked in this window, a second popup will appear, allowing the user to set a threshold value to be applied to all the regions of interest (ROIs). Otherwise the algorithm will use the average intensity of each ROI to set the threshold for conversion to a binary image. Greyscale images are comprised of pixels that have values from 0 to 255 (0 = black and 255 = white) thus any value set in the manual threshold window must be between 0 and 255.

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Set_manual_threshold_window.jpg" alt="Initialization manual search window" width="400"/>


## Automatic processing outline:
![Organelle identifier algorithm](https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Algorithm.jpg)


# 3. Filtering:
1. Users are given the opportunity to tune the contours located automatically


# 4. Manual Edits:

# 5. Save Results:
