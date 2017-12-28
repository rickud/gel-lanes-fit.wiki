# Getting Started 

## Main Features

## Drawing ROIs
A _region of interest_ (ROI) is an area of the image that is selected for processing. In the case of gel images, each lane in the gel is associated with an ROI.

### _AUTO_ mode
When using _Auto_ mode, the ROIs are drawn using the rectangle dimensions specified by the sliders on the left panel. Each rectangle will have the height/width specified and all the rectangles will be equally spaced. The offset parameters refer to the position of the first rectangle with respect to the `(0, 0)` coordinate of the image (top/left corner). All the dimensions are in pixels.

### _MANUAL_ mode
When using _Manual_ mode, the rectangular ROIs can be drawn in any size at any location. ROIs can be resized and dragged like a regular ImageJ selection. An ROI can be deleted by clicking anywhere within the enclosed area. An new ROI can be created by _clicking and dragging_ in an empty area. 

## Setting up the fit
### Selecting the reference lane (ladder)

### Selecting the fit mode

### Other parameters
## Custom Peaks
When a peak is missed, reducing the peak tolerance value can help including more peaks in the fit. If this includes noise peaks, custom peaks can be forced using the _**Edit Custom Peaks**_ feature. When the feature is active, clicking on a plot will either add a new custom peak, or remove an existing one. When a new custom peak is added, the width of the peak is entered by the user, the height of the peak is the value of the profile at that coordinate. The added peak is marked with a green dot.

## Interpreting the results