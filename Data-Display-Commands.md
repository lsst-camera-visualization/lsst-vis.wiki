Graphical and other displays of data (histograms, scatterplots, _etc._).

## List of Commands
+ [`graph_pixel`](#graph_pixel)
+ [`graph_noise`](#graph_noise)
+ [`graph_proj`](#graph_proj)

# `graph_pixel`

Make a histogram of pixel value frequency (for pixel values between `min` and `max`) within a specified region. 
Pixel values outside the `min/max` range are displayed in underflow and overflow bins.
`graph` is implemented using a FireFly function, so the histogram appears in a FireFly popup window, not a user-created box.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`graph_pixel viewer_id region nbins min max [log]`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to analyze.    

##### _region_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The image region of interest.  

##### _nbins_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The number of histogram bins.  

##### _min_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The minimum pixel value to be included in the plot.  

##### _max_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The maximum pixel value to be included in the plot.  

##### _log_ (optional)  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Choose logarithmic display of the vertical axis. If it is omitted, the display is linear.

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`graph_pixel viewer2 (rect 100 100 200 250) 50 0 65535 log`

# `graph_noise`

Make a histogram of pixel noise (square root of the second moment) in the 64 regions (three overscan regions and one data region per amplifier) of a CCD.
`graph` is implemented using a FireFly function, so the histogram appears in a FireFly window, not a user-created box.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`graph_noise viewer_id`  

&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** At this time, the command assumes a one-CCD image.  For raft-scale images, more parameters will be needed.

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to analyze.    

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`graph_noise ffview`


# `graph_proj`

&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** This will become `graph_rows` and  `graph_columns`.

Make a histogram of the average pixel value for each set of `nrowsperbin` rows in a specified region. 
`graph_proj` is implemented using a FireFly function, so the histogram appears in a popup FireFly window, not a user-created box.

#### Syntax:  
&nbsp;&nbsp;&nbsp;&nbsp;`graph_proj viewer_id region nrowsperbin`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to analyze.    

##### _region_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The image region of interest.  

##### _nrowsperbin_ 
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The number of pixel rows per histogram bin.  

##### Example Usage:
&nbsp;&nbsp;`graph_proj ffview amp03prescan 5`<br>
&nbsp;&nbsp;`graph_proj ffview (rect 100 100 200 250) 2`<br>
&nbsp;&nbsp;**Note:** This will generate 76 bins, because there are 151 rows (250 - 100 + 1).