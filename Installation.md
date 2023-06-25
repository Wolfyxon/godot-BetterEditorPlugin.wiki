Installation is very simple.
# Installation process
1. Download `BetterEditorPlugin.gd` and put it anywhere in your project or clone this repository anywhere in your project.  
**IMPORTANT:** if more than 1 `BetterEditorPlugin.gd` scripts are in the project, it will not work.
2. In your main plugin script change `extends EditorPlugin` to `extends BetterEditorPlugin`
3. Have fun!
# Finalizing setup
## Renaming the plugin class
If you want to share your plugin publicly and want to include the `BetterEditorPlugin.gd` inside the plugin folder, please follow these steps.
1. Open `BetterEditorPlugin.gd`
2. Change the `class_name BetterEditorPlugin` line to something like `class_name BetterEditorPluginForMyCoolPluginName`
3. In your plugin script change `extends BetterEditorPlugin` to the same `extends BetterEditorPluginForMyCoolPluginName`

This will prevent class conflicts when multiple plugins containing the class are installed. You can also ask users to download the class separately but that would require you to constantly monitor the code changes since this class is very dynamic and things can change at any time.