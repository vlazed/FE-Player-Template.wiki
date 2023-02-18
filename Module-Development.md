There are two ways to modify the source code and provide your own animation modules: the Rojo method and the Roblox Studio method. I recommend the former, as the template was developed in Rojo, and the source code can be directly used in your own Rojo projects. If you use Roblox Studio, you will need to download the rbxm file in order to import the script directory and edit its contents. 

## Animation Modules
Animation modules are defined as a folder with a module script and an animation folder, which also contains a set of ModuleScripts or KeyframeSequences. The following is an example seen in a Rojo project. In Roblox Studio, these would be module scripts or KeyframeSequences.
```
module-name/
├── module-name.lua
├── Animations
|     ├── Walk.lua (ModuleScript)
|     ├── Run.rbxm (KeyframeSequence)
|     ├── Sprint.rbxm (KeyframeSequence) 
└──   └── Jump.lua (etc.)
module-name.project.json
```
Module source code must exist directly under the module folder. I provided an example Staff Wielder module that interfaces with the controllers. Developers should use the framework to test their animation modules before distribution. To test the external animation module using the framework, export the module-name folder (not the modulescript) into an rbxm binary (e.g. ```rojo build --output 'module-name.rbxm'  module-name.project.json``` an example is included in the repository) and place this file in the appropriate directory (see **Installing External Animation Modules**) of your rigtype.

Generally, one should distribute their modules through a Github release (as per the design philosophy of richie0866's rbxm-suite).

## General Modules
In addition to animation modules, the framework also supports modules that provide general functionality for the user. An example of such a module is Mimic, which is installed internally into FE-Player-Template by default. Users should install general modules in lieu of modifying existing FE-Player-Template code if one wants to add additional player functions (such as a camera module or a gravity controller, to come up with examples). See Mimic.lua under the Modules for a coding template.

## Animations
This process involves using Roblox Studio. To make your own animation files, you will need a keyframe sequence to module script plugin. I've included a modified version of an [Animation Converter](https://www.roblox.com/library/442028078/Animation-Converter) that outputs a format that this frameworks animation controllers can read. The general outline for conversion are the following:
- Obtain or make an animation using Moon Animator 2 (through Rig Animation) or Roblox Animation Editor
- Export the animation as a keyframe sequence in **Roblox Animation Editor**. The addon will have trouble exporting from a direct-from-Moon-Animator-2 sequence.
- Use the modified Animation Converter to convert the keyframe sequence to an animation module script.
- Copy and paste the module script contents into a .lua folder under the Animations directory above
Generally, animations should have a lot of complete keyframes (a keyframe with animation data on all player parts). Moon Animator 2 has a way of generating many intermediary keyframes. In addition, if there are too many keyframes, the modified Animation Converter prints the source into the command bar. Make sure to paste it in a Roblox module script to ensure that there are no issues with the animation data. 

In addition, the plugin has other utilities (R15-to-R6, remodified ModuleScript-to-KeyframeSequence code) to aid in development and to take advantage of innovative technologies (e.g. Live Video Animation).

Script documentation is work-in-progress. Generally, the user of this template should only modify the contents of their animation module.