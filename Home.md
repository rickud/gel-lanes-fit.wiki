# Welcome to **Gel Lanes Fit**!

This plugin for ImageJ can set up and perform quatitative analysys of gel electrophoresis images.
The plugin can draw same-size or custom regions of interest (ROI).
The areas selected by the ROIs are used to compute respective line profiles for each gel lane. The line profiles obtained by averaging pixel intensities along horizontal lines in the ROI.
A composite function that represents the peaks and the background is fitted to the line profile. Gaussian functions represent the peaks and a polynomial function is used to represent the background signal in each profile.