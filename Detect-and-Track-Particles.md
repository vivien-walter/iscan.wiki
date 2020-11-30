# Detect and Track particles in the image sequence

## Access the detection window

To perform a particle detection and tracking, simply use the menu bar of the software and select _Analyze > Detect Particles..._.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/background_correction/menubar.png|Accessing the background correction window from the menu bar]]

This will open the _Particle Detection_ window used to modify the settings of the detection, load saved settings, preview the effect of the settings and ultimately process the particle detection.

[[https://github.com/vivien-walter/iscan/blob/master/docs/help/background_correction/main_window.png|Main window of the background correction]]

## Simple adjustment and preview

To make particle detection in the image easy, the number of basic settings to be edited by the user to achieve an efficient detection have been reduced to three. To test the settings, use the **Preview** button. Red circles will appear around the particles being detected with the current settings.

- **Intensity Min.** : iSCAN is detecting the particles by making a comparison between their intensity and the intensity of their surrounding background. Since any fluctuation in the background can be detected as a particle using this method, an intensity threshold is applied to sort particles from spurious point. This threshold can be set with the value of Intensity Min.

    If too many objects are being detected, you should increase the value of Intensity Min. If you not enough objects are detected, you should decrease the value of Intensity Min.

- **Diameter** :

- **Dark particles?** : a

_The particle detection in iSCAN relies on the capacities of the Python library [TrackPy](http://soft-matter.github.io/trackpy/v0.4.2/). While TrackPy offers a wide range of settings and functions, iSCAN has been designed to simplify the optimisation of the detection settings and of the choice of functions. As a consequence, some situations requiring complexe processing might not work on iSCAN._