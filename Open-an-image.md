# How-to open an image

## Access the explorer window

To open an image in iSCAN, simply use the menu bar of the software and select _File > Open..._ You can alternatively use the keyboard shortcut _Ctrl + O_ (on MacOS: _Cmd + O_)

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/menubar.png|Open image(s) from the menu]]

This will open the _Open Image or Stack..._ window used to explore the images on the disk and pre-analyse them, as illustrated below.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/main_window.png|Window to select and load image(s) in iSCAN]]

## Selection of the input and loading the image

iSCAN can open several file formats, such as .png, .bmp, .tif, etc. It can also open image stacks that have been saved as individual files in a folder. Because single files and folders of files requires different algorithms to be opened, the user has to select whether he wants to open a **Single file** or an **Images Folder** using the radio button.

Once this is done, the button **Browse** can be used to explore the disk and select the object to open. Selecting the object will load the pre-analysis of the image functions of the window as well as suggestions to enhance the user experience. See the sections below for more information.

When you are satisfied with the selection, use the button **Load** to effectively open and load the images in iSCAN. The whole process can be cancelled anytime by using the **Close** button.

## Pre-analysis of the image(s)

Once the **Browse** button has been used to select an image, the window will display the essential information gathered by iSCAN on the image:

- The number of frames in the selection (1 for single images)
- The image size (in px by px units)
- The bitness of the image (either 8 or 16 bits).

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/image_details.png|Information on the image]]

_Note: The bitness is only estimated by iSCAN. If the bitness is not correct, be careful with the _Correct signed bits?_ suggestion._

## Select the range of frames to open (stack only)

When an image stack is being opened, it can be desirable to only open a reduced selection of frames, especially if the stack is too long (> 1000 frames). This can be done using the **Open range** slider provided. Move the two limits of the range to the desired first and last frames that you want to open.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/range_selection.png|Selecting the range of frames to be opened]]

_In the example above, 300 frames have been found in the image stack, but the range selection has been modified to only open the frames 50 to 200._

## Recommendations to open the image

Before the image(s) can be opened, iSCAN will automatically make some suggestions on how to correct or improve the image(s), especially to speed up most analysis processes. The recommendations are the following:

- **Crop the image?** The microscope iSCAN has been built for has a max field of view (FOV) of 1024x1024 pixels but only effectively use a 600 x600 pixel section of this FOV to form the image. All the pixels outside this FOV cannot be properly used to measure any signal because they are underexposed, but any image processing including them will be slowed down by analysing these useless pixels. As a consequence, it can be desirable to crop the images while opening them to save processing time and memory. The size of the reduced FOV can be selected using the **size (px)** entry.
- **Correct signed bits?** Some camera uses signed bits. Instead of using their full 16 bit depth (0 to 65535), they only use half of the range (32768 to 65535) and keep the first half (0 to 32767) to record (useless) negative value. This specificity brings another issue: since all the values are shifted by half of the max pixel value, information on relative intensities (e.g point A being twice as bright as point B) are lost. For this reason, it is better to convert signed bits to unsigned bits.
- **Apply background correction?** Using this selection automatically apply a background correction on the image using the default settings. See the [Background Correction](https://github.com/vivien-walter/iscan/wiki/Background-Correction) page for more information.

_Note: Depending on the quality of the image, iSCAN can be mistaking an unsigned bits image for a signed bits one. Always check that iSCAN suggestion reflects the reality before you process any further._

# Loading with default recommendation

## Selection of the default settings

To speed up the image opening process, it is possible to set the **User Settings** to automatically open and load images without using the explorer window described above.

To set the User Settings for that purpose, open first the User Settings window (in the menu bar, select _Help > User Settings_). Set them the options in the following tabs to set how images can be automatically opened:

- **Input/Output (I/O)** tab: first, you need to specify whether you are going to open **Single file** or **Images folder** using their respective radio button. Only one option can be selected at once. Check the **Auto-load with suggestions?** box to bypass the explorer window and automatically load the selection. You can also tick the **Correct background automatically?** box to directly apply the background correction when the image(s) are opened.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/settings_io.png|User settings tab for opening images]]

- **Image** tab: select here if you want the images to be automatically cropped to a given size by ticking the box **Crop the image** and by typing the **Crop size (px)**. Tick the box **Correct signed bits** to let iSCAN decide whether it should correct signed bits images automatically or not.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/open_image/settings_image.png|User settings tab to modify images]]

Once the **Auto-load with suggestions?** box is ticked, the action in the menu bar _File > Open..._ will automatically open the file dialog explorer and load the file without using the dedicated iSCAN window. You can still alternatively use the keyboard shortcut _Ctrl + O_ (on MacOS: _Cmd + O_) to perform the same action.

If the **Auto-load with suggestions?** box is not ticked, the rest of the settings in these two tabs will nonetheless be used to initialise the suggestions in the explorer window.

## Opening recent file(s)

iSCAN records the path to each image or image stack being loaded in the software. The list can be accessed from the menu bar in _File > Open Recent_, and clicking on any of the displayed path will automatically open the image.

Since Open Recent bypasses the _Open Image or Stack..._ window, the image will be loaded with the default user settings (_e.g._ crop, background correction). 