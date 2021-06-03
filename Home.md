Welcome to the Fiji_Organelle_Identifier wiki! This page explains the automatic algorithm as well as the manual options for editing electron microscopy photos of skeletal muscle.

# Initial Check

Because the program requires an 8-bit greyscale image, the program checks this before anything else is done, if you do not have the correct image type the following window will appear:

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/8-bit_window.jpg" alt="" width="400"/>

If this happens you can easily convert your photo in Fiji by selecting `Image > Type > 8-bit`.

## The following steps are the general outline for the program:
1. [Resizing and input info]()
2. [Automatic processing]()
3. [Automatic particle filtering]()
4. [Manual edits]()
5. [Save Results]()

# 2. Resizing and input info:
If the input image is more than 1500 X 1500 pixels it is automatically downsized bilinearly (keeping the original aspect ratio). This is the only non-optional step, large images will overload your computer's memory causing it to slow and often crash.

Next inputs of the maximum and minimum expected size of the particles are taken through the following popup window:

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Expected_size_window.jpg" alt="" width="300"/>

These maximum and minimum expected sizes give a general filtering cutoff that helps the algorithm narrow down particle candidates.
If the `Set manual threshold` option is checked in this window, a second popup will appear, allowing the user to set a threshold value to be applied to all the regions of interest (ROIs). Otherwise the algorithm will use the average intensity of each ROI to set the threshold for conversion to a binary image. Greyscale images are comprised of pixels that have values from 0 to 255 (0 = black and 255 = white) thus any value set in the manual threshold window must be between 0 and 255.

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Set_manual_threshold_window.jpg" alt="" width="400"/>

# 2. Automatic processing:
Below is a [general outline](https://github.com/NickiShaw/Fiji_Organelle_Identifier/wiki#automatic-processing-outline) of the processing steps involved.

The general outline shows the image is first being split into ROIs larger than the maximum expected size input by the user. Next each ROI is converted to black and white using the average intensity of the ROI as the threshold. This way, changes in the brightness across the microscope image (e.g. shadows) do not affect the ability of the algorithm to locate particles. Then a watershed is applied to separate particles from any background obscuring contour location. Next the openCV function FindContours is used to identify all the contours in the ROI. A clustering algorithm sorts these contours into buckets, where each bucket is a collection of contours that make up a potential particle. Recombining the contours in each bucket, the automatic processing is finished and red lines are drawn on the original image where particles have been detected.

## Automatic processing outline:
![Organelle identifier algorithm](https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Algorithm.jpg)

# 3. Automatic particle filtering:
Users are now given the opportunity to tune the contours located automatically. The following window appears, ratio and circularity are the more useful filtering options so they are automatically set to be applied. To set one of the other filtering parameters, unselect the checkbox below the parameter (and the un-apply a parameter, make sure the checkbox below is checked).

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Filtering_window.jpg" alt="" width="400"/>

Tuning these parameters is recommended, once applied your filtered image and the following window will appear. Press `OK` to keep the changes and `No - return to filtering` to try filtering again from the original output (i.e. reverse filtering changes).

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Filtering_keep_changes.jpg" alt="" width="300"/>

# 4. Manual Edits:
The next window to appear will the following

<img src="https://github.com/NickiShaw/Fiji_Organelle_Identifier/blob/main/Images/Manual_edits_window.jpg" alt="" width="400"/>

There are four options in this menu:
| Option        | Tool           |
| ------------- | -------------- |
| Yes - Deletion/Detection/Drawing mode | Add contours by using the `rectangle tool` to draw ROIs around the particles, delete particles by selecting them with the `point tool`, and adding manually drawn particles with the `selection brush tool` |
| Yes - Fine-tuning mode | Fine-tune the edges of existing contours using the `selection brush tool` |
| Find lipid droplets | Automatically detects particles with high intensity values |
| No, finish program | Finishes processing and allows the user to save spreadsheets and images |

# 5. Save Results:
