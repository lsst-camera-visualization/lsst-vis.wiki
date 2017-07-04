The visualization can periodically query the image server for new images at an interval the user's control.  When it is running, the displayed image will change every time a new image arrives, provided the interval has elapsed.  When it is paused, the image display is not updated, but the `Update Viewer` status (see [Viewers and image display](#viewers-and-image-display)) shows the availability of a new image.

## List of Commands
The following commands control the automatic retrieval of images.
+ [`uv_freq`](#uv_freq)
+ [`uv_load_new`](#uv_load_new)
+ [`uv_pause`](#uv_pause)
+ [`uv_resume`](#uv_resume)
+ [`uv_start`](#uv_start)
+ [`uv_update`](#uv_update)

# `uv_freq`
Changes the frequency of checking for new images from the Rest Server.<br>
**Note:** The parameter is actually a time interval (in ms).  The code and documentation will be changed to avoid confusion.  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_freq viewer_id time_in_ms`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to use.      

##### _time\_in\_ms_  
&nbsp;&nbsp;**Type:** Number  
&nbsp;&nbsp;**Description:** The interval (in milliseconds) between checking for new images.

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_freq viewer1 5000`

# `uv_load_new`
If the viewer exists, and if there is a new image, the viewer will display it.  
Otherwise, the command will issue an error message.

** Not yet implemented:**  This command can also be issued using the `load_new` button, which appears at the bottom of the viewer window when a new image is available.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_load_new viewer_id`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to use.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_load_new viewer1`

# `uv_pause`
Pauses the automatic display of new images.  

This command can also be issued using the `pause` button displayed at the bottom of the viewer window when the viewer is in the `resume` state.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_pause viewer_id`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to pause.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_pause viewer2`

# `uv_resume`
Resumes the automatic display of new images.

This command can also be issued using the `resume` button, displayed at the bottom of the viewer window when the viewer is in the `paused` state.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_resume viewer_id`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to use.    

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_resume viewer2`

# `uv_start`
Begins the update viewer cycle for a viewer.  This command is an alias for [uv_resume](#uv_resume).  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_start viewer_id`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to start.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_start viewer1`

# `uv_update`
Queries the image repository, displaying "There is a new image available" status if a new image has arrived.
This is the same query that is performed when the timer elapses, except that the image display is not updated.
Use `uv_load_new` to load the image, if desired.<br>
**Note:** The repository is only queried by timer or manually (not continually), to reduce FE-BE traffic.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_update viewer_id`  

#### Parameters:
##### _viewer\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Which viewer to use.      

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`uv_update viewer1`