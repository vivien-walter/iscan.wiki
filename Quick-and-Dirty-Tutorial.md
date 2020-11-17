The **Quick and Dirty tutorial** of iSCAN aims at getting you started with most of the features of iSCAN and conducts a complete image processing. It is ideal for a very first use of the software. After this tutorial, you can follow any of the other tutorials or read the documentation to learn more about the capacity of the software.

# Introduction - Goal of the tutorial

In this tutorial, we will open an image stack, made of a collection of 300 frames saved as individual images in a folder. After loading the stack in iSCAN, we will correct the image with a background correction and then track particles position on the stack. Finally, we will measure the intensity of each of the detected particles.

# 0 - Where to start from

For this tutorial, we need first to open iSCAN. Make sure you have installed it correctly, then simply call it from the directory it has been saved into. Once the software is started, you should see this window on your screen.

(Image of the main window)

# 1 - Open an image stack

## 1a - Accessing the explorer window

To open an image stack, we need to open the explorer of iSCAN. The explorer can be accessed via the menu bar by selecting _File > Open..._. Alternatively, you can use the keyboard shortcut _Ctrl + O_ (_Cmd + O_ on MacOS).

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/menubar.png|Open image(s) from the menu]]

This will open the following explorer window.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/main_window.png|Window to select and load image(s) in iSCAN]]

Of course, it won't be pre-filled with all the information above.

## 1b - Browsing through the files

For this, we need first to select an image stack to open. Since we are opening here a stack of individual images saved in a folder, we need to select the option **Images Folder** before clicking on the button **Browse**. This will open a file dialog navigator that we can use to select the folder to open.

If you want to open a single image or an image stack saved as a single image (.tiff or .gif files), select the **Single File** option instead.

Once the folder has been selected, the explorer window will be filled with information on the loaded stack, as well as suggestions made by iSCAN. It is recommended to check the recommendations carefully before accepting them, but for this tutorial we will just proceed and click on the **Load** button.

The main display of iSCAN will be edited after that, and you shall see now something looking like this

(Image of the software)

# 2 - Correct the stack by removing its background

## 2a - Accessing the correction window

To access the background correction window, simply use the menu bar of the software and select _Process Image > Adjust... > Background correction_.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/background_correction/menubar.png|Accessing the background correction window from the menu bar]]

This will open the _Background Correction_ window used to select the different settings of the background correction to apply on the stack, as illustrated below.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/background_correction/main_window.png|Main window of the background correction]]

## 2b - Selecting the settings for the background correction

In this tutorial, we will go with the suggested correction, by using **Division** and **Median** respectively for the computation type and the background generation type. We keep the **Correct intensity fluctuations** box ticked as well as the **Replace current tab?** one.

Of course, feel free to adapt this to the needs of your own stack being corrected. **Please be aware that only image stacks can be background corrected. Trying to correct a single image will raise an error automatically.**

# 3 - Particle detection

# 4 - Intensity measurement