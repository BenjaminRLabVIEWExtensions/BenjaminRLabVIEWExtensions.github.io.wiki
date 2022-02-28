# LabVIEW Shortcut Menu Plug-ins

With LabVIEW 2015 came the ability to customize the shortcut menu (aka "right-click menu") of front-panel and block-diagram objects with G code. This allows you to pimp your LabVIEW editor by adding new menu items, rearranging or replacing existing menu items and manipulating menu items (enable/disable, check/uncheck, ...). 

The LabVIEW Shortcut Menus are accessible from VI front-panels and block-diagrams at Edit-Time and only from VI block-diagrams at Run-Time. At Run-Time, VI front-panel shortcut menus use the Runt-Time Menu (.rtm files) technology.

## How it works?

At startup, LabVIEW searches and loads LabVIEW Shortcut Plug-ins from LLBs from some specific locations. 

You have 2 kinds of plug-in folders:
- Version-specific: used by this one version of LabVIEW only:
	- For plug-ins that affect Edit-Time front-panel and block-diagram objects the folder used is: `<LabVIEW install directory>\resource\plugins\PopupMenus\edit time panel and diagram`.
	- For plug-ins that affect Run-Time block-diagram objects the folder used is: `<LabVIEW install directory>\resource\plugins\PopupMenus\run time diagram`.
- Version-agnostic: to share across all versions of LabVIEW:
	- For plug-ins that affect Edit-Time front-panel and block-diagram objects the folder used is: `<LabVIEW Data>\PopupMenus\edit time panel and diagram`.
	- For plug-ins that affect Run-Time block-diagram objects the folder used is: `<LabVIEW Data>\PopupMenus\run time diagram`.

If two plug-ins have the same name, LabVIEW will give the priority to the plug-in in the `<LabVIEW install directory>\resource\plugins\PopupMenus` directory and won't execute the other.

#### :bulb: <sub>Notes</sub>
+ <sub>`<LabVIEW install directory>` is the folder where LabVIEW has been installed.</sub>
	+ <sub>On **Windows**, the default is:</sub>
		+ <sub>`C:\Program Files (x86)\National Instruments\<LabVIEW version>\` for LabVIEW 32 bits.</sub>
		+ <sub>`C:\Program Files\National Instruments\<LabVIEW version>\` for LabVIEW 64 bits.</sub>
	+ <sub>On **Mac OS X**, the default is `/Applications/National Instruments/<LabVIEW version>/`.</sub>
	+ <sub>On **Linux**, the default is `/usr/local/natinst/<LabVIEW version>/`. In older versions of LabVIEW, the settings may be stored in the labviewrc file located in the user's home directory.</sub>
+ <sub>`<LabVIEW Data>`, is the directory in which LabVIEW automatically stores information. It is a per user directory and hidden by default.</sub>
	+ <sub>On **Windows**, the default is `<User Documents Folder>\LabVIEW Data\`.</sub>
	+ <sub>On **Mac OS X**, the default is `/Users/<your user>/Documents/LabVIEW Data/`.</sub>
	+ <sub>On **Linux**, the default is `/home/<user name>/LabVIEW Data`.</sub>

## The anatomy of a LabVIEW Shortcut Plug-in

A Shortcut Menu Plug-in contains 3 main and mandatory components:
- An **Affected Items** Typedef that specifies which object classes the plug-in operates on.
- A **Builder VI**, called when the shortcut menu is built, that adds/modifies/removes menu items.
- An **Execute VI**, called when the shortcut menu is chosen by the user, that runs scripting code to perform the plug-in operations. 

The Shortcut Menu Plug-in has to be saved in an LLB in order to be loaded by LabVIEW at launch. You can place helpful VIs into the LLB or into a subdirectory (ignored by LabVIEW when searching plug-ins).

#### :bulb: <sub>Notes</sub>
* <sub>The LLBs have been chosen for the following advantages: </sub> 
	+ <sub>Fast to load VI hierarchy.</sub>
	+ <sub>Provides a single file for distribution.</sub>

## Create your own LabVIEW Shortcut Menu Plug-In

When you want to create your own Shortcut Menu plug-in, you will go through 3 steps:
- Specifying the objects that the plug-in affects.
- Determining how the custom item appears in the shortcut menu.
- Editing how the plug-in executes when you select the custom item.

### Where to start?

LabVIEW offers an utility to guide you creating new Shortcut Menu plug-ins.
Open the `<LabVIEW install directory>\resource\plugins\PopupMenus\Create Shortcut Menu Plug-In From Template.vi` 

![Create LabVIEW Shortcut Plug-In From Template](https://github.com/BenjaminRLabVIEWExtensions/BenjaminRLabVIEWExtensions.github.io/blob/d9908618bed3b81d05307a94a26f9d167b948334/img/lvmenus/CreateLvMenusFromTemplate.png)

You have to enter the name of your plug-in, specify whether the shortcut menu plug-in affects Edit-Time or Run-Time shortcut menus, and optionally check/uncheck _Open_ _Plugin_ _VIs_ _after_ _creation_, before running the VI. 

This utility generates the LLB to the proper folder, with the 3 correctly named main components of a Shortcut Menu plug-in. 

Let's use a real-life scenario as an example of the LabVIEW Shortcut Menu plug-in creation process. Imagine we want to implement a Shortcut Menu plug-in, called **myPlugIn**, that will change the background color of Numeric controls and Numeric constants. 

### Affected Items

First we specify which front-panel or block-diagram objects our shortcut menu plug-in operates on by editing the **Affected Items** control. 

![Affected Items](https://github.com/BenjaminRLabVIEWExtensions/BenjaminRLabVIEWExtensions.github.io/blob/d9908618bed3b81d05307a94a26f9d167b948334/img/lvmenus/myPlugInTypeDef.png)

This Typedef contains a cluster of VI Server Refnum Arrays that represents the selected objects of that type. You can add an object by adding an array of a refnum type, remove an object by deleting an array, or choose a different object by right-clicking an array >> "Select VI Server Class" and selecting the refnum type you want under the Generic hierarchy.

To meet our **myPlugIn** requirements, the **Affected Items** should have 2 arrays, one for the **Numeric Control** objects and one for the **Numeric Constant** objects. Then, we have the following Typedef:

![Affected Items **myPlugIn**](https://github.com/BenjaminRLabVIEWExtensions/BenjaminRLabVIEWExtensions.github.io/blob/d9908618bed3b81d05307a94a26f9d167b948334/img/lvmenus/myPlugInTypeDef_Specified.png)

Based on the object types defined in the **Affected Items**, LabVIEW runs a specific set of VIs on a given right-click. In our case, our Builder VI will be called on a right click on front-panel numeric controls and on block-diagram numeric constants.

#### :bulb: <sub>Notes</sub>
* <sub>You can disconnect the "Affected Items" from the typedef to make the plug-in load faster. The typedef is only there to assist you in keeping this VI and the execution VI using to the same type.</sub>
* <sub>Only include the most specific classes your plugin affects.</sub>

### Builder VI

Now, we have to tell LabVIEW which items to add to, or toggle, or remove from the shortcut menu. 

![Builder VI](https://github.com/BenjaminRLabVIEWExtensions/BenjaminRLabVIEWExtensions.github.io/blob/d9908618bed3b81d05307a94a26f9d167b948334/img/lvmenus/myPlugInBuilder.png)

In the **Builder VI** each menu item is described by :
- _Menu_ _Item_ _Display_ _Name_: is the text displayed in the right-click menu. If left empty it adds a menu separator bar. By default, the Item Display Name is the Builder VI name without the file extension. Let's change it to "Change Background Color",  that helps the end user to know what expect when selecting this item.   
- _Menu_ _Item_ _Tag_ _Suffix_: is used we you assign multiple menu items in one plugin.
- _Path_ _To_ _Execution_ _VI_: is the VI that LabVIEW will launch if the end user select this entry. 
- _Transaction_ _Control_: tells to LabVIEW to whether or not add an Edit > Undo option for the operation made, when the item is selected, in the user VI. 
- _Position_ _In_ _Menu_: indicates where (Before, Instead of, After, Into Submenu), relatively to the specified menu item tag, you want your menu item to appear. By default, the menu item will be right before "Properties" or as the last item in the menu if "Properties" is not in that menu.
- _Checkmark_ _Status_: specifies whether to enable or to dim the selected menu item on the menu. 
- _Enabled_ _Status_: specifies whether to place a checkmark next to the menu item on the menu. 

You get information about the user selection with the VI inputs:
- _User_ _VI_ _Ref_: refnum of the VI on which the user right-clicked.
- _Menu_ _Refnum_: refnum to the shortcut menu for the **Affected Items**.
- _Affected_ _Items_: list of objects that the plug-in affects, from the user selection.
- _Remaining_ _Items_: list of all of he objects from the user selection. 
- _Is_ _Multi-select?_: indicates if the user has selected a single object or multiple objects. 
- _Mouse_ _Position_: coordinates where the user clicked. 

You can implement some logics based on the user selection information to tell LabVIEW which shortcut menu items to add to the menu.

Back to our example, using the following rules:
- If this is a single object selection, the menu item will be under the "Replace" entry. 
- If this is a multiple object selection, it will be under the "Visible Items" entry.
- If the user selection contains Control Terminals we don't want to show the menu item.

![Builder VI **myPlugIn**](https://github.com/BenjaminRLabVIEWExtensions/BenjaminRLabVIEWExtensions.github.io/blob/d9908618bed3b81d05307a94a26f9d167b948334/img/lvmenus/myPlugInBuilder_Specified.png)

#### :warning: <sub>Caution</sub>
* <sub>Do not modify the controls that are assigned to connector pane terminals. To load and execute plug-ins, LabVIEW requires these predefined control names, types, and terminal positions.</sub>
* <sub>This VI's file name must match the file name of the LLB -- only the file extensions should be different.</sub>
* <sub>This VI must have debugging disabled or it will be ignored as a plug-in.</sub>
* <sub>For all menu items, "tag suffix + file name of this VI" must be less than 240 characters.</sub>

#### :bulb: <sub>Notes</sub>
* <sub>Make sure the builder VI is light-weight to avoid shortcut menu loading time.</sub>
* <sub>If your menu item launches a dialog, end the menu item text with “…”.</sub>
* <sub>All controls on this panel, except "Affected Items", are locked to prevent accidental edits.</sub>
* <sub>Builder VIs stay in memory after first run:</sub>
	* <sub>Global VIs can be used to persist data between plugin runs.</sub>
	* <sub>Global VIs can also share data between the builder VI and the execute VI.</sub>
* <sub>As Debugging tools (probes, breakpoints, etc.) cannot be used in the Builder VI, use Log to file, One Button Dialog, Debug Write.vim, etc, instead.</sub>

### Execute VI

Let's dive into the final step and define actions that LabVIEW performs when you select a custom item from the shortcut menu.

![Execute VI](https://github.com/BenjaminRLabVIEWExtensions/BenjaminRLabVIEWExtensions.github.io/blob/d9908618bed3b81d05307a94a26f9d167b948334/img/lvmenus/myPlugInExecute.png)

As discussed above, LabVIEW loads context menu plug-ins on startup, so you have restart LabVIEW for the changes to take effect and see your your Shortcut Menu Plug-In. 

#### :warning: Caution</sub>
* Be careful reading the Data Type property: there is a potential issues reading data types across Application Instances. If you need to read a data type, do it in the owning VI’s Application Instance or use **Request Deallocation**.</sub>

#### :bulb: <sub>Notes</sub>
* <sub>Make sure the builder VI is light-weight to avoid shortcut menu loading time.</sub>
* <sub>All controls on this panel, except "Affected Items", are locked to prevent accidental edits.</sub>
* <sub>Debugging tools can be used in the Execute VI.</sub>
* <sub>It is possible to reload plug-ins without restarting LabVIEW, invoking the Menus:Refresh method. You can find the `<LabVIEW install directory>\resource\plugins\PopupMenus\support\Refresh Menus.vi` which does exactly that!</sub>