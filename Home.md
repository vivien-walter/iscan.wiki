# Welcome to the iSCAN online help

You will find on these pages all the help you need to get started and use iSCAN to analyse your images.

## Introduction

iSCAN is a GUI software powered by Python 3 that can be used to process and analyse images typically collected in microscopy. Some of the main features are:
- Background and intensity corrections
- Particle tracking
- Signal analysis (e.g. intensity of a point, noise of the image)

To avoid confusion, most of the interface of iSCAN has been based on the interface of [ImageJ](https://imagej.nih.gov/ij/), one of the most common software in microscopy.

## Why using iSCAN and not ImageJ?

The question should be "**when** should iSCAN be used and when should ImageJ be used?".

ImageJ is a powerful and versatile software that is extremely convenient to use. But its versatility can also be its weakness for specific applications, and the software is dedicated so much to be used in every possible scenario that the user can quickly end up in an ocean of settings, making tweaking and adjustment a nightmare for a beginner.

iSCAN is dedicated to the analysis of **particles diffusing in a sample**, that can typically be collected in fluorescence or interferometric microscopy experiments. For example, iSCAN will conveniently find the particles and measure their intensity over time. Its strength is that, being dedicated to a specific use, the interface is cleaned up and the settings are easier to adjust. On the other hand, iSCAN will probably completely useless to analyse other type of images, such as cells or fluorescence images taken in confocal microscopy.

In any case, iSCAN is able to import and export in most of the format used by ImageJ plugins (e.g. TrackMate), so you can easily switch between softwares any time.

## Using iSCAN

### Installation

iSCAN has been conveniently compiled into an executable file that can be installed on most computers. Thanks to the compilation, there is no need to install Python or any package on your computer to run iSCAN. Simply download the software and install it.

iSCAN is only supported on the following operating system(s):
- Windows 10
- MacOS X High Sierra and higher version

To install iSCAN on a Unix machine, you will need to compile the software yourself using the source code provided.

### Getting started

You can get started with iSCAN by following any of the tutorials listed below. We recommend first time users to go through the [Quick and Dirty Tutorial](https://github.com/vivien-walter/iscan/wiki/Quick-and-Dirty-Tutorial) before checking any of the other tutorials or the documentation.

- (To be added)

### Documentation

A thorough documentation on each of the functions of the software can be found in the [Documentation](https://github.com/vivien-walter/iscan/wiki/Documentation) page of this wiki.