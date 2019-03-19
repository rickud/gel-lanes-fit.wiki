# Getting Started 
After installing Gel Lanes fit on ImageJ, use the "File, open" options to select which image to process/analyze. If necessary, create a rectangle of the area of the gel that is to be analyzed. To do this, ensure that the rectangle button is selected in the ImageJ small widow. Draw a rectangle by pressing click, moving the mouse, and releasing when the desired area is selected. Then, go to the "Image" tab and select "Crop" to obtain the selected area of interest. 

## Setting up the fit
In the "Plugins" Tab, select "Gel Tools" and "Gel Lanes fit" to initialize the plugin while the desired image is open. Two new windows will appear, the window that shows the signal from the gel and the window that controls the fit rectangles. Indicate the number of lanes to be analyzed (which will correspond to the graphs in the other window)

## Drawing ROIs
A _region of interest_ (ROI) is an area of the image that is selected for processing. In the case of gel images, each lane in the gel is associated with an ROI.

### _AUTO_ mode
When using _Auto_ mode, the ROIs are drawn using the rectangle dimensions specified by the sliders on the left panel. Each rectangle will have the height/width specified and all the rectangles will be equally spaced. The offset parameters refer to the position of the first rectangle with respect to the `(0, 0)` coordinate of the image (top/left corner). All the dimensions are in pixels.

### _MANUAL_ mode
When using _Manual_ mode, the rectangular ROIs can be drawn in any size at any location. ROIs can be resized and dragged like a regular ImageJ selection. An ROI can be deleted by clicking anywhere within the enclosed area. A new ROI can be created by _clicking and dragging_ in an empty area. 

### Selecting the reference lane (ladder)  
Once the rectangles are of appropriate size, click on "Select Reference Lane" and indicate which lane is the ladder. Then select the ladder type in the "Select Ladder Type" dropdown; another window should appear asking for the range of the ladder (in bp). Ensure to select the range that contains all of the material of interest. Bionexus (www.bionexus.net/product/BN2050.html) provides a graphic corresponding to the location of each band dependent on Base Pairs. Lastly, select the fragment distribution in the next dropdown menu. 

## Main Features

### Selecting the fit mode
Depending on the type of gel, select "Banded" or "Continuum" in the upper right-hand corner of the window 

### Other parameters

* **Peak Tolerance** - Filter small peaks that are below the tolerance value (intended as a percentage of the _dynamic range_), increase/decrease the "Peak Tolerance" option. The greater the number in this parameter, the less the signal that will be detected. 

### Features
* **Custom Peaks** - When a peak is missed, reducing the peak tolerance value can help including more peaks in the fit. If this includes noise peaks, custom peaks can be forced using the _**Edit Custom Peaks**_ feature. When the feature is active, clicking on a plot will either add a new custom peak or remove an existing one. When a new custom peak is added, the width of the peak is entered by the user, the height of the peak is the value of the profile at that coordinate. The added peak is marked with a green dot.

## Interpreting the results
Banded Fit 
