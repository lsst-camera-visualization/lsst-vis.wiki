Every viewer window has two areas.  The upper 85\%, or so, is used to display the image, while the lowest 15\% displays some viewer status and parameters:<br>
&nbsp;&nbsp;![Viewer_status_area](https://github.com/lsst-camera-visualization/lsst-vis/blob/master/frontend/src/images/Viewer_status_area.jpeg)

The left half displays (from top to bottom):
* The cursor (_x_,_y_) position, in pixels.  The lower left corner of the image is at (0,0).<br>
  **To be added:** Display of the pixel value at the cursor position.
* The name of the hardware region the cursor is in.  Here, `amp12data`.<br>
  **To be added:** Raft-scale region names: _E.g._, `ccd23amp12data`
* The name of the currently selected region, if one has been selected.  Here, `amp17overscan`.<br>
  This is the region that can be specified using the `sel` keyword in terminal commands.
* Instructions for selecting hardware regions.<br>
  `Shift-clic`k selects the current hardware region.<br>
  `shift-double-click` selects an entire amplifier (all four of its hardware regions) as a single region.
* A clickable button (`Execute command over selected region`) that pops up a list of visualization commands similar to the one produced by the `Choose command ...` button (see [Firefly Toolbar](Home#firefly-toolbar)), except that it operates on "selected", not "drawn", regions.  See [Drawing with Firefly](Region-Selection#drawing-with-firefly) for the reason for this separation of functionality.

The right half displays the settings and status of the [update_viewer commands](Commands-for-Updating-Viewer-Images#update_viewer-commands).
* If image updating is active, there is a `Pause` button.  If updating is paused, it becomes `Resume`'<br>
  **To be added:** The image update interval (in milliseconds).
* If there are no images newer than the one being displayed, show `There are no new images.`<br>
  If a new image has arrived, show `There is a new image available.`  This lets the user temporarily override the update interval.<br>
  **To be changed:** If a new image is available, display `Load new image` and make the text a clickable button.

## List of Commands
+ [`create_viewer`](#create_viewer)
+ [`delete_viewer`](#delete_viewer)
+ [`default_viewer`](#default_viewer)
+ [`load_image`](#load_image)

# `create_viewer`
Creates a new viewer for displaying images.  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`create_viewer viewer_id [image_URL]`

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the new viewer.  

##### _image\_URL_  (optional)
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The location of an image to be displayed.  
&nbsp;&nbsp;&nbsp;&nbsp;**Remark:** If this parameter is omitted, a default image will be displayed.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`create_viewer viewer2 http://slac.stanford.edu/image_directory/image.fits`


# `delete_viewer`
Deletes an existing viewer.    

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`delete_viewer viewer_id`

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the viewer to delete.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`delete_viewer viewer1`

# `default_viewer`
Set the named viewer as the default.    

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`default_viewer viewer_id`

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the default viewer.

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`default_viewer viewer2`


# `load_image`
displays an image in the specified viewer.    

#### Syntax:
`load_image viewer_id Image_URI`

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the viewer to to use.  

##### _image\_URI_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** At this time, only URLs are accepted.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`load_image viewer2 http://junk.slac.edu/bogus.fits`