## List of Commands
+ [`set_setting`](#set_setting)

# `set_setting`

Assigns a value to a keyword.  This may be used to control program operation. <br>

#### Implemented keywords:
&nbsp;&nbsp;&nbsp;&nbsp; `imageRepo`: The directory that contains images displayed by the [[update_viewer commands|Commands-for-Updating-Viewer-Images]].

#### Syntax:
&nbsp;&nbsp;&nbsp;&nbsp;`set_setting keyword value`

#### Parameters:
##### _keyword_

&nbsp;&nbsp;&nbsp;&nbsp; **Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp; **Description:** The name of the parameter to set.  

##### _value_  
&nbsp;&nbsp;&nbsp;&nbsp; **Type:** String  
&nbsp;&nbsp;&nbsp;&nbsp; **Description:** The value to associate with the keyword.  If this parameter is omitted, the value is not changed.  

#### Example Usage:
&nbsp;&nbsp;&nbsp;&nbsp;`set_setting imageRepo /mnt/ramdisk/`