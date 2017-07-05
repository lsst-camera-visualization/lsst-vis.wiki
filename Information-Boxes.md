Boxes display the results from most commands.  Some commands (*e.g.*, [`hot_pixel`](Analysis-Functions#hot_pixel)) display their results directly in the image viewer.

## List of Commands
+ [`clear_box`](#clear_box)
+ [`create_box`](#create_box)
+ [`default_box`](#default_box)
+ [`delete_box`](#delete_box)
+ [`hide_box`](#hide_box)
+ [`show_box`](#show_box)

# `clear_box`
Clears all information from a box.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`clear_box box_id`

#### Parameters:
##### _box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to clear.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`clear_box box2`

# `create_box`
Creates a new box for displaying information.  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`create_box box_id`

#### Parameters:
##### _box\_id_
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the new box.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`create_box box2`

# `default_box` 
Sets an existing information box to be the default.  

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`default_box box_id`

#### Parameters:
##### _box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to make the default.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`default_box box2`


# `delete_box`  
Deletes an existing information box.  
This command can also be executed by clicking on the `X` icon above the box's top-right corner. 

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`delete_box box_id`

#### Parameters:
##### _box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to delete.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`delete_box box2`

# `hide_box`

Minimizes (hides) an existing box.  
If the box is already hidden, the command will do nothing.    
This command can also be executed by clicking on the `minimize` icon above the box's top-right corner.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`hide_box box_id`

#### Parameters:
##### _box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to hide.

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`hide_box box2`


# `show_box`
Maximizes a hidden box (*i.e.*, one that was minimized from [hide_box](#hide_box)), or pulls a box to the front of the window (if it's behind other elements).  
If the box is not hidden, the command will do nothing.    
This command can also be executed by clicking on the `maximize` icon above the box's top-right corner.

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`show_box box_id`

#### Parameters:
##### _box\_id_  
&nbsp;&nbsp;&nbsp;&nbsp;**Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp;**Description:** The name of the box to unhide.

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`show_box box2`