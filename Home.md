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
Below is a general outline of the processing steps involved. Initially, inputs of the maximum and minimum expected size of the particles are taken through the following popup window:

## Automatic processing outline:
![Organelle identifier algorithm](https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Algorithm.jpg)


# 3. Filtering:
1. Users are given the opportunity to tune the contours located automatically


# 4. Manual Edits:

# 5. Save Results:
