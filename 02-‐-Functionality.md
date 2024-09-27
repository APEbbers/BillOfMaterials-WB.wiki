### Overview
<img src="https://github.com/user-attachments/assets/cf54e9b3-7e28-481f-b1fd-3b4433c73ce0" height="200"> 

The workbench itself has a toolbar with the following commands:
1. Create overall BoM
1. Create single level BoM
1. Add or remove Columns
1. Create the raw BoM

Besides a toolbar for the workbench itself, for every other workbench that you have, a separate toolbar will be installed with one command: "Create overall BoM".  
The name for this toolbar is: BoM Toolbar - < WorkBenchName >.
  
### Create a bill of materials
To create a bill of materials, click on "Create overall BoM". the following task panel will show:  
<img src="https://github.com/user-attachments/assets/339842b8-cebb-4065-a96b-4039ff275f7e" height="500">  
As indicated in the picture above, the task panel is devided into three main sections:
1. The section with the commands to create a BoM.
1. The section with settings for creating a BoM
1. The debug section. This is enabled when "Debug mode" is checked in the preference menu.  

On the right top of the task panel, you find a help button which will open this wiki page.

<ins>Create overall BoM</ins>  
The button "Create overall BoM", creates a BoM of the active assembly including all its parts and subassemblies. The BoM will represent the structure of the assembly.

<ins>Create summary BoM</ins>  
The button "Create summary BoM", creates a BoM which list all separate parts and assembly. The BoM will not represent the structure of the assembly, but is only a list of the different parts and subassemblies.

<ins>Create parts only BoM</ins>  
The button "Create parts only BoM", creates a BoM which list only all separate parts. This can be useful to create a list of all items that have to be manufactured.

<ins>Create first level BoM</ins>  
The button "Create first level BoM", creates a BoM only from the first level of parts and subassemblies. This is the BoM you normally place on an assembly drawing.

### Settings for creating a bill of materials
The following settings are available:
- include bodies. useful when multibody parts are used as an assembly
- indented numbering. When enabled, items will be numbers according their level. (e.g. Level 1: 1., level 2: 1.1, Level 3: 1.1.1, etc.)  
  If disabled, items will be numbered chronologically. (1,2,3,etc.)
- Set the maximum level. Here you can set a maximum depth. So if you set the level to 7, level 8 and deeper will be ignored.  
  If set to 0, then there is no maximum level.
- Set extra columns. (See paragrapgh "Set extra columns").  

#### Set extra columns
<img src="https://github.com/user-attachments/assets/b18f5808-93e8-4327-aeba-f7bd13b0859d" height="500">  

You can add extra columns based on object properties. These are the properties that you find on the property panel.
To add extra properties as columns to the BoM, take the following steps:  
1. Select an item in the tree. For example a body.
1. Click on the load button. All available properties will appear in the list on the left.
1. In this list select a property and press "+". The property will appear in the list on the right.  
The order of the properties on the right will be used as order for the extra columns in the BoM. You can change the order with the sort commands.  

You can also add proprties manually. Enter the name of the property you want to add and press on the ArrowUp button.  

On the bottom of the dialog are standard buttons and a reset button.  


### Debug settings  
When in the preference menu debug mode is enabled, the following functions will be available, in case there is an issue:
- Detect the assembly type
- Set the assembly type manually
- Create a raw BoM. a BoM structure without any manipulation