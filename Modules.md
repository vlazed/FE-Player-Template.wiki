# Animation Fields
The table below (FIXME) is a list of all the overridable animations. Animations with stop animations or loops (e.g. rolls) may require another function in the module to handle the animation stopped or looped events.
* Idle
* Walk 
* Run
* Sprint
* Jump
* Fall
* Roll


# Types
Types allows the sidebar to filter between modules of the same behavior (e.g. Elegant Sword and Staff Wielder should not be activated at the same time) while allowing for other modifications (e.g. Elegant Sword and Bike). The following types below imply a layering, but these are simply names reflecting from the Roblox animation layering conventions to help the framework differentiate between the modules, and thus do not affect the order of modules.
* Core
* Movement
* Action