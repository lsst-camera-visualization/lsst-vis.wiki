Several operations depend on a region to do their calculations, as such, there are two ways to specify a region, as a circle or a rectangle. In both cases, since each requires more than one piece of information, you must wrap the region data in parentheses (See example usage of each).

When a command is issued that takes a region parameter, the boundary of the region is displayed on the image.  The boundary display cannot be manipulated directly.  However, the command can be recalled and the region parameters can be edited on the command line.

# Circles

&nbsp;&nbsp;&nbsp;&nbsp;**NOT YET IMPLEMENTED**

Circles will be specified with an origin coordinate and a radius, all in units of image pixels. The origin (0,0) is the lower left pixel of the image.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`circ X_center Y_center radius`  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`average_pixel box1 viewer2 (circ 500 550 350)`

# Rectangles

## Selection by Coordinates

Rectangles can be specified with the top, left, bottom, and right coordinates, in units of image pixels. The origin (0,0) is the lower left pixel of the image.  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`rect x1 y1 x2 y2`<br>
&nbsp;&nbsp;&nbsp;&nbsp;*Note: it is not required that `x1 < x2` or `y1 < y2`.*

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`average_pixel box1 viewer1 (rect 1000 100 50 1000)`<br>
&nbsp;&nbsp;&nbsp;&nbsp;The parentheses are required, because this is a single, multicomponent command parameter.

## Drawing with Firefly
Instead of manually typing in the coordinates, a region can be drawn through the Firefly viewer.  

Steps:
1. Open the extended toolbar in the viewer.  See [Firefly Toolbar](Home#firefly_toolbar).
2. Select the region selection tool in the extended toolbar.
3. Draw the region directly on the image, resizing as necessary.<br>

You may now use that region by clicking on `Choose Command ...` in the Firefly extended toolbar.

**Note:**  Because Firefly does not expose the parameters of a drawn region to the user, we cannot use functionality that refers to "selected" regions to operate on "drawn" regions.

## Selection by Hardware Region Name

Instead of manually typing in coordinates, the user can specify a hardware region by either of two methods:
* As the cursor moves within a displayed image, the name of the hardware region is displayed in the viewer window below the image display.<br>
  + Each amplifier has four hardware regions: "Amp _yx_ data" (no embedded spaces), "Amp _yx_ prescan", "Amp _yx_ postscan", and "Amp _yx_ overscan", where "_yx_" is the amplifier location on the CCD: `00` through `17`.<br>
  + `shift-clicking` in any of these regions will select it.  `shift-double-clicking` in any of them will select all four (_i.e._, the entire amplifier as a single region).<br>
  + Any command that takes a region parameter can then use the selected hardware region by entering "sel" as the region parameter.  The currently selected region is shown in the viewer window below the image display.
* If you already know the name of the desired region, type it on the command line.

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`average_pixel box1 ffview Amp01prescan`  
&nbsp;&nbsp;&nbsp;&nbsp;`average_pixel box1 ffview Amp12`  
&nbsp;&nbsp;&nbsp;&nbsp;`graph_pixel   box1 ffview sel`  
