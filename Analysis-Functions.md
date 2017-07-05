*Command which its parameter includes a region in a viewer (selected or predefined hardware region) can also use [[region selection]].*
## List of Commands
+ [`average_pixel`](#average_pixel)
+ [`hot_pixel`](#hot_pixel)
+ [`noise`](#noise)

# `average_pixel`
Calculates the average pixel value for the region.  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`average_pixel box_id viewer_id region`

#### Parameters:
##### _box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Where to display the result.  

##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to analyze.     

##### _region_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The region of interest.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`average_pixel box1 viewer2 (rect 1000 100 50 1000)`  
&nbsp;&nbsp;&nbsp;&nbsp;`average_pixel box1 viewer2 sel`


# `hot_pixel`
Marks the pixels above the specified threshold within the specified region.  

#### Syntax:
`hot_pixel viewer_id threshold region`

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to analyze.      

##### _threshold_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The threshold for the pixel to be considered 'hot'.

##### _region_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The region to analyze.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`hot_pixel viewer1 150 (rect 1000 100 50 1000)`

#### Remarks:
* At this time, only 500 pixel locations are displayed. Displaying thousands of hot pixels made debugging difficult.  
* The viewer draws a DS9 "point" (actually a small circle) at each hot pixel location. Performance (but not visual clarity) is acceptable when there are thousands of hot pixels.


# `noise`
Display the pixel noise (square root of the second moment) for the region.  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`noise box_id viewer_id region`

#### Parameters:
##### _box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Where to display the result.  

##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to analyze.      

##### _region_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** [Region](Home#region-selection)  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The region of interest.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`noise box1 viewer2 (rect 1000 100 50 1000)`
