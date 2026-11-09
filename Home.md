# UVPIN GLOBAL WIKI

Welcome to the wiki!

## Basics
UVPin Global's intent is to make uvPin systems easier to create, verify and edit while allowing technical control when needed.

The tool is split into two parts, [Create](https://github.com/JulienRogar/UVPinGlobal/wiki/#create) to build uvPin systems or add items and [Display](https://github.com/JulienRogar/UVPinGlobal/wiki/#display) to showcase and edit informations about them.
## Create
<img width="411" height="373" alt="Default Create UI" src="https://github.com/user-attachments/assets/b8c561f9-78f3-4d1f-9c91-9f04a51e69c4" />\
_Default interface_

### <u>Setup</u>
**UVPin node**, **Original geometry** and **Deformed geometry** fields are required.
\
\
● <u>**UVPin node:**</u>\
Set a new uvPin node's name or set the name of/pick an existing node.
\
\
\
● <u>**Geometry:**</u>\
Geometry/Geometries connected to the uvPin.\
_Can be auto-filled when setting an existing uvPin node_

<img width="823" height="44" alt="Create Geometry UI" src="https://github.com/user-attachments/assets/e748af46-ee52-4338-b99c-2b5eb4a097f8" />

**Original and Deformed geometry** fields can be quickly set with the **Geometry** field:\
-Original geometry will get **start-of-chain shape** and Deformed geometry **end-of-chain shape** from **Geometry field**'s geometry.

Geometry type **Mesh** (polygons) or **Surface** (nurbsSurface) is required for some features.
\
\
\
● <u>**Object:**</u>\
Object(s) to receive new coordinate's output matrix.

<img width="823" height="44" alt="Create Object UI" src="https://github.com/user-attachments/assets/0f914d2a-416a-493f-93e9-e56bbc090af9" />

If **Selection**, objects are selected objects else new objects will be created based on the option.

Supported objects to create:\
-Joint with controller nurbsCurve shape and optional orig joint parent\
-Joint with locator shape and optional orig joint parent\
-Transform\
-Joint

**Selection object(s)** can have an offset from post-Create Object transforms or matching Match Closest to object.\
The offset can be applied on **a new parent**, on **the object itself** or on **an intermediate matrix node**.
\
\
\
● <u>**Match:**</u>\
Method to determine the UV position on geometry.

<img width="823" height="30" alt="Create Match UIs" src="https://github.com/user-attachments/assets/d076302d-40fc-4b9e-b210-07fed219d587" />

-Coordinate: Custom U V values\
-Closest to other: Closest on geometry's mesh/surface to object's world position\
-Closest to selection: As **Closest to other** but from ordered selection's world position
\
\
\
● <u>**Start index:**</u>\
Coordinate index from which to start adding object(s).\
**/!\ Doesn't update on undo/redo, UI reload can update it via the UVPin node button
<img width="25" height="25" alt="Create UVPin node button UI" src="https://github.com/user-attachments/assets/13c7fb0c-de57-4abd-a6f3-231a03d087ea" /> .**

***

### <u>Mirror</u>
Create a mirror duplicate for **Object**.
\
\
● <u>**Name:**</u>\
Replace on mirror object(s)'s name and their children.

<img width="823" height="44" alt="Create Mirror name UI" src="https://github.com/user-attachments/assets/95b92a7a-4a07-416a-8e92-47a41df63171" />

Supported options: None, Prefix, Suffix, First, Last, All
\
\
\
● <u>**Axis:**</u>\
Mirror axis and space.

<img width="823" height="44" alt="Create Mirror axis UI" src="https://github.com/user-attachments/assets/46b37c85-5501-4934-b23d-3caf70c6b121" />

**Object space** requires to be filled with an object's output matrix attribute.
\
\
\
● <u>**Behavior:**</u>\
Behavior to expect from mirrored object.

-Same: Axes' directions and alignements stay the same as original object's\
-Mirror rotations: Axes' alignements are mirrored but directions are inverted\
-Mirror all: Axe's alignements and directions should be mirrored, but a negative scaling is involved. Sub-options on **Offset method**
\
\
\
● <u>**Create object:**</u>\
Create uvPin node if doesn't exist yet and Object(s) or just coordinate(s).

_

## Display
<img width="411" height="373" alt="Default Display UI" src="https://github.com/user-attachments/assets/8fd53301-29f7-4ea6-a210-b772cbd794b8" />\
_Default interface_
\
\
<u>**Example uvPin data:**</u>

<img width="823" height="473" alt="Display example UI" src="https://github.com/user-attachments/assets/9328bbdf-b4fc-4dda-8327-86aad7999e5a" />

___

Extra options on right-click menus:

● <u>**Coordinate UV options:**</u>\
-Print UV values\
-Print outputTransform values\
-Print outputMatrix value
\
\
● <u>**Coordinate output options:**</u>\
-Selection connection\
-Selection connection and uvPin node\
-Break connection
\
\
● <u>**Delete coordinate options:**</u>\
-Empty coordinate index (as default Maya delete coordinate button)\
-Shift next indexes to not leave an empty index

_

## Public commands
Python commands usable with UVPin_Global module.
\
\
**Load()**\
Load/Create UVPin_Global instance.\
`Load( multi_windows=True, keep_win_pref=False, tab=1 )`

**<u>Parameters:</u>**\
**'multi_windows' (bool):** Create a new window instance of the tool.

**'keep_win_pref' (bool):** Keep window preferences as position or size.\
_→ Note: If multiple windows, each one will have it's own window preferences saved following their incremented name._

**'tab' (int):** Define which tab to show after creating the window ( 1:Create UVPin, 2:Display UVPin ).

___

**Build_Window()**\
Build instance window.\
`Build_Window( self, self_idx:int, tab:int, partial_empty=None )`

**<u>Parameters:</u>**\
**'self' (None/UVPin_Global_Window):** class object. If None, autofilled with the help of 'self_idx'.

**'self_idx' (int):** class object index in global_win_instances.

**'tab' (int):** Define which tab to show after creating the window ( 1:Create UVPin, 2:Display UVPin ).

**'partial_empty' (bool):** _(To ignore) Extra 'False' argument from partial() when function call includes argument(s)._

___

**Close()**\
Close a specific instance and it's window.\
`Close( self_idx:int )`

**<u>Parameters:</u>**\
**'self_idx' (int):** class object index in global_win_instances.

___

**Close_All()**\
Close all instances and their window.\
`Close_All()`

___

**Print_Global()**\
Print global window instances.\
`Print_Global()`

___

**Print_Data()**\
Print data from each global window instances.\
`Print_Data( self_idx=None )`

**<u>Parameters:</u>**\
**'self_idx' (None/int):** If None, print for every instances else the instance at called index.

___

Thank you for reading the wiki, feedback and issue report are greatly welcomed. Hopefully this tool can be useful to you