
### Pre-Alpha Release

* Basic Player movement fully functional.
* General asset importation fully functional.
* Asset selection and modification fully functional
* First iteration of the menuing system released using unity build menus
* Asset tagging fully functional
* Sub Asset selection implemented


### January 28th

* Created Basic Options menu 
* Added Basic functionality to the options menu but do not yet support fully options functionality
* Created new container classes to facilitate save/loading functionality
* Improved Save/Load design to better support new container classes

### February 4th
* Finalized Save and Load menuing system (Utilizing Operating System standards)
* Added Menu support for Mac computers
* Improved options menu support. 
* Save/Load Improved, however very hierarchy dependent
* Added Texture Swapping feature

### February 8th
* Grid and Save/Load functionalities merged
* Save is functional with the current hierarchy
* General debugging complete and many small issues resolved

### February 13th
* Basic Open Street Map parser and interpreter implemented
* Asset Importation enhanced with better support for loading asset information from files
* New saving system implemented
* Optimized container classes and storing system, reducing the complexity and time to save/load

### February 26th
* Sub Asset Selection Removed
* Texture Swapping Removed
* Enhanced player movement implemented
* Clean code structure for easier debugging and programming
* Save/Loading fully implemented and functional
* Second Pass of general debugging complete
* Options support improved 
* Applied Bounding Box Algorithm to display building perimeter 

### March 16th
* Virtual Reality created as a separate Application
* Virtual Reality Controls v1 implemented
* Added VR User-interface controls: Button, Drop-down list
* Asset Importing Implemented in VR
* Finalized merge with grid/save and load branches
* Updated Save and Load to support new hierarchy
* Developed new inter-connectivity systems to improve object loading
* Bugs from merging ironed out


### March 17-18th
* Added selection shader support
* Implemented Loading screen functionality for new worlds
* Implemented Asset Importation Notification Systems
* Improved Various UI Elements
* Tested Multithreading and then removed Multithreading until better Unity Support appears
* Implemented Catmull-Rom algorithm to create Roads

### March 20th
* Fixed Scaling on options menu
* Removed Render Scaling: No use in this application
* Interconnected File Path Systems from options into the rest of the application
* Built Error handler system, and connected it to the rest of the application
* Finalized Error handling flow
* Added Support for graphics quality levels to options
* VR and Standard Desktop Applications merged

### March 22nd-24th
* Completed Class Interconnects (Any class that has to interface with another class is properly attached to one another)
* Designed Multiple Highlight shaders for different tasks
* Both Building and grid tile highlight fully implemented
* Implemented UI features that were missing (i.e Back button on Options Menu)
* Designed new method of using loading screens when a load button is pressed.
* Asset transformation feature implemented in VR

### March 26th - 30th
* Re-implemented Tagging system
* Added new method of level loading
* Added Load Screen functionally to load button presses
* Added Delete Asset feature
* Hot-Keys tab removed
* Hot-keys Menu Added
* Implemented disabling ground on asset import
* Added back button to Options menu
* Other small changes

### April 1st
* OSM Parser rewrite. Cleaner code + optimizations
* Bug fixes in VR
* Tag Viewing Implemented in VR

### April 13th (First Release)
* Numerous bugs fixed from tagging to Save/loading
* Delete asset now restores tiles to initial position
* Save data is now portable and can be used on other clients
* Reduced CPU and memory usage in deployed format
* Made Creative controls more fluid
* Graphics settings fully operational
