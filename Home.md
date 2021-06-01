Welcome to the Fiji_Organelle_Identifier wiki! This page explains the automatic algorithm as well as the manual options for editing electron microscopy photos of skeletal muscle.

## The following steps are the general outline for the program:
1. Resizing
  - If the input image is more than 1500 X 1500 pixels it is downsized bilinearly (keeping the original aspect ratio)
  - This is the only non-optional step, large images will overload your computer's memory causing it to slow and often crash.
2. [Automatic processing]()
3. :arrow_right_hook: [Filtering]()
4. [Manual edits]()
5. [Save Results]()



# Automatic processing:
1.  

![Organelle identifier algorithm](https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Algorithm.jpg)


# Filtering:
1. Users are given the opportunity to tune the contours located automatically
