# Correct the background of a stack of images

**Please note that the background correction can only be applied on stacks of image. If the current tab selected on iSCAN is not a stack, an error will be raised by the software.**

## Access the correction window

To perform a background correction, simply use the menu bar of the software and select _Process Image > Adjust... > Background correction_.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/background_correction/menubar.png|Accessing the background correction window from the menu bar]]

This will open the _Background Correction_ window used to select the different settings of the background correction to apply on the stack, as illustrated below.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/background_correction/main_window.png|Main window of the background correction]]

## Selection of the type of correction

iSCAN allows you to chose between multiple types of background corrections for your stack of image. When you are satisfied with your selection, please click on the **Apply** button. You can cancel anytime with the **Cancel** button.

### Background generation

iSCAN automatically generates the background to be removed from the stack by analysing the whole stack. Supposition is made that all the static objects and light patterns are part of the background and not of the sample. To do so, iSCAN simply computes the average of the whole stack.

Two types of averaging are available to use:

- The **mean image**, where each pixels of the background image is calculated by summing the intensities of the corresponding pixels on each frame of the stack, and divide it then by the total number of frames. For more information, please check the [Wikipedia page on the mean value.](https://en.wikipedia.org/wiki/Mean).

- The **median image**, where each pixels of the background image is calculated by sorting the intensities of the corresponding pixels on each frame of the stack by increasing order, and then select the value dividing the list of intensities in two groups of equal size. For more information, please check the [Wikipedia page on the median value.](https://en.wikipedia.org/wiki/Median).

Use the provided combo box to navigate through the different types of background and select the one you want to apply to your image.

### Computation of the correction

iSCAN can calculates the background correction using two types of operation: the **subtraction** and the **division**. Depending on the user selection, each pixel of each frame of the stack will be respectively divided or reduced by the value of the corresponding pixel of the generated background image.

### Some advices on background correction

Choosing between mean/median and division/subtraction can be seen as a tough choice, but they are few things to consider to make your mind. Here are some advices to think about

- **Division or subtraction?** Subtraction removes efficiently any base signal that can be found on the image. If you know that the signal you are interested in is the sum of the true signal + a background value, then subtraction is the way to go. On the other hand, if your signal is mixed with the background (e.g. interference microscopy), subtraction is a terrible idea because it will cut an important portion of your signal. It will also remove any proportionality existing between two signals. In this case, division should be the way to go.

- **Mean or Median value?** These computations of the background image sound similar, but they can bring huge differences. To illustrate these differences, imagine that your background has an intensity value of N. If in your stack a particle briefly (e.g. 10% of the frames) crosses a pixel, the intensity will be changed from N to N'. When calculating the background image, a mean image will be the sum of all the frames at N + all frames at N' (in the example above, 0.9 N + 0.1 N') divided by the total number of frames. So the resulting background won't be exactly equals to N. Since spurious points are either darker (N' < N) or brighter (N' > N) than the background, the median will discard them as long as they are not present for more than 50% of the frames. This is illustrated below

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/background_correction/mean_vs_median.png|Difference between mean and median values]]

## Other correction and general settings

In addition to the selection of the background correction to compute, other settings can be selected in the window. These settings are described below:

- **Correct intensity fluctuations?** Ticking this box will automatically correct any overall intensity fluctuations over time. For more information, please check the dedicated page.

- **Crop the image?**, **Crop size (px)** and **Correct signed bits?** These settings are automatically pre-filled with recommandations made by iSCAN to improve the speed and efficiency of the image processing. The user is free to select or de-select any of them. More informations can be found in the page [Open an image](https://github.com/vivien-walter/iscan/wiki/Open-an-image#recommendations-to-open-the-image).

- **Replace current tab?** If this box is selected, the corrected image will replace the original image in its tab. If unselected, a new tab with the corrected image will be opened.

# Loading with default recommendation

## Editing the settings

Once you are satisfied with your settings for the background correction of your stack, and once you are certain that you are likely to re-use these settings all the time, you can edit the User Settings to save your favorite settings and always load them when the window is opened. To set the User Settings for that purpose, open first the User Settings window (in the menu bar, select _Help > User Settings_) and select the **Image** tab.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/settings_image.png|User settings tab to modify images]]

Select here whether to use a **Median** or **Mean** computation for the generation of the background image, and whether you want to compute the **Division** or **Subtraction** of the stack by the background image.

You can decide to automatically perform the background correction straight after an image is loaded in iSCAN. This can be done by going in the **I/O** tab and ticking the **Correct background automatically?** box.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/settings_io.png|User settings tab for opening images]]

## Background correction on auto-load

If **Auto-load with suggestions?** is also ticked, using the _File > Open..._ selection in the bar menu will both automatically load the selected image stacks and apply the background correction without requiring further user input.

The background correction will also be automatically applied if you are using the _File > Open Recent_ selection.