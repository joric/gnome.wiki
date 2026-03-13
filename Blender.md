Current Blender is now 4.2 LTS (as of 2024-09-16). To add console on startup use "blender -con".

### Plugins

This section is about Interfacing with Unreal Engine.

#### BlenderTools

Currently very broken and nobody fixes them. See https://github.com/poly-hammer/BlenderTools/issues/100

* Official send2ue plugin (up to Blender 3.6): https://github.com/EpicGamesExt/BlenderTools/releases/latest
* Fork by JoshQuake (up to Blender 4.2 LTS): https://github.com/poly-hammer/BlenderTools (see [#737](https://github.com/EpicGamesExt/BlenderTools/issues/737#issuecomment-2167077160)).

##### Installing Blender Tools

See https://poly-hammer.github.io/BlenderTools/send2ue/introduction/quickstart/

TL;DR: Use download link from page above, download zip, open Add-Ons in Blender, install from disk, edit `DefaultEngine.ini`:

```ini
[ConsoleVariables]
Interchange.FeatureFlags.Import.FBX=False
```

That's about it.

How to use:

* Enable "Python" and "Scripting Utilities" plugins in Unreal, and restart https://youtu.be/apa9EXI2KZA?t=50
* In Unreal Project Settings search and enable "Python Remote Execution". Now "Send To Unreal" will work with editor.
* You can also untick Unreal Editor Settings, "Use Less CPU when in Background" so Unreal updates in background.
* In Blender, go to Pipeline - Export - "Push Assets" (formerly "Send to Unreal"), objects appear in Unreal/untitled_category.
* When exporting multiple animations, add all animations as NLA Tracks or you get only one animation in the final result.

Plugin settings, Pipeline - Export - Settings Dialog:

* Paths - /Game/ImportedAssets/AssetName (leave "Game" as is, it substitutes "ProjectName/Content" folder for RPC)
* Move all geometry under Export folder, unchild meshes you want to be individual
* Press Ctrl + Shift + P to push assets

Optionally (if you don't rename meshes):

* Export - Extensions - Automatically add affixes on export [x] Remove affixes after export [x] Combine assets [Child meshes]

Issues:

* https://forums.unrealengine.com/t/skeleton-does-not-exist-in-the-project-blender-send-to-unreal-plugin-error/739412/2
* If remote execution doesn't try setting Multicast Bind Address in Unreal to 0.0.0.0 and back to 127.0.0.1.
* Different scale for skeletal meshes (armatures) and static meshes (see [#100](https://github.com/poly-hammer/BlenderTools/issues/100)).
* Note the plugin fucks up numbered entities so remove all .001 from names. Or maybe do not use "remove affixes after export".
  See issue here https://github.com/EpicGamesExt/BlenderTools/issues/665
* When you combine assets you may want to move objects under a new parent preserving origins.
  Use "clear parent and keep transformations" (Alt+P).
* Looks like plugin doesn't understand shit about Multiply material nodes, so keep it simple in Blender. It also doesn't understand alpha.

Looks like 5.5 breaks import because of the "Interchange Framework" plugin. Try disabling it. See [#100](https://github.com/poly-hammer/BlenderTools/issues/100). Enabling it collapses the skeleton (wrong scale?) and renames bones from dashes to underscores.

#### Paste To UE

* https://github.com/joric/paste_to_ue My Blender add-on for mesh separation and copying objects to UE as blueprints
* https://github.com/NazzarenoGiannelli/coordiknight A similar plugin that supports instancing (copies coordinates)


### Keyboard Shortcuts

#### Menus

* See https://blender.stackexchange.com/questions/153195/what-are-the-shortcuts-for-the-pie-menus

key | function
--- | ---
<kbd>Ctrl</kbd> + <kbd>Tab</kbd>|Mode (Vertex Paint/Texture Paint/Edit Mode/Object Mode/Sculpt Mode)
<kbd>Shift</kbd> + <kbd>O</kbd>|Proportional Editing Falloff
<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd>|Snapping (Increment/Vertex/Edge/Face)
<kbd>Shift</kbd> + <kbd>S</kbd>|Snap (Cursor/Grid/Selected/Active/Origin)
<kbd>Z</kbd>|Shading (Wireframe/Solid/Render)
<kbd>.</kbd>|Pivot point (Median/Cursor)
<kbd>,</kbd>|Transform orientation (Global/Gimbal)
<kbd>`</kbd>|Viewport align menu
<kbd>A</kbd>|Masking (Sculpt Mode)

#### Rotating/Scaling/Applying transforms

* (Not recommended, breaks physics!) If the model is too big apply transforms with Ctrl+A, and apply "Deltas" to skeleton.
* You can focus on object with View - Align View - View Selected (Numpad .) Or use Shift + C to reset view and re-center cursor.

### Textures

* To add texture to Blender: click Use Nodes on material, click Base Color, select Image Texture, load texture.
* To show textured model in Blender: select Material Preview Mode in the top right corner of the 3D view.

### Modelling from pictures

* Perspective Plotter plugin is useful, see https://blendermarket.com/products/perspective-plotter (google for free).
* Create a cube, add mirror modifier
* Add a Camera, Add - Image, parent image to Camera, check "Only Axis Aligned".
* Press 0 for camera view, 1 for front view, 7 for size view.
* Press 'szz0' in edit mode to flatten points for z, 'syz0' for y.
* Enable Gizmo for points (top right corner or Ctrl + ').
* Use Knife tool (K) to cut and add new edges
* Use texture from camera view (3D view - Edit Mode - UV - Project From View).

#### Unwrap

* Use unwrap with custom seams,then texture paint with stencil, see https://youtu.be/ktFY3pcU1lo
* Go to Texture Paint, click texture in properties, add (select) new texture
* Then you can set up stencil in Tool properties (change Mapping from Tiled to Stencil), use Shift+RMB to scale.
* To disable stencil paint just delete texture in the brush texture properties.
* To pick color with colorpicker press S twice. To use clone tool press Shift+RMB to set position.
* Texture paint depends on selected color if you use Mix, set it to 100% white to paint with stencil.
* Texture paint depends on shading mode (!) set shading to flat before painting.
* Texture paint glitches on mirrored models (overpaints twice), so paint only half of the model.

### Rigging

#### Auto Rig Pro

* Import T-Shaped model into Blender.
* Match it to size with UE5 Manny (you can export/import fbx to match size)
* Do all the Auto Rig Pro things with UE5 skeleton and Voxelized bind (select all in Object mode to bind)
* When exporting fbx, use Misc - Face to avoid errors on import.
* When importing fbx to UE5, select Manny skeleton (without underscore), click "Import", should be no errors.
* Open third person blueprint in UE5, click Viewport, select imported mesh.

#### Importing B3D/SMD

* Import animations: select base mesh, import files, e.g. "Stand.smd" (it overwrites base stance).
* Switch between animations: Dope Sheet - Action Editor - "Browse Action to be linked" dropdown.
* Set texture: Material - Use Nodes, Base Color - Image Texture, Open - "texture.jpg".

#### Paint weights

I managed to enable the bone selection in Weight Paint Mode only after selecting both mesh and armature
in Object Mode (the mesh should be selected second).
Then switch from Object Mode to Weight Paint Mode and use Ctrl+LMB to select the bone.

* To paint weights in AutoRig Pro, select layer 31: http://lucky3d.fr/auto-rig-pro/doc/auto_rig.html#how-to-paint-the-weights
* To paint weights through faces, Tool > Advanced, deactivate the Front Faces Only option.
* To assign weights to selected vertices (in edit mode) - select vertex group in tree view, click assign.

#### Normals

* You can clean up weird normals data with Mesh - Normals - Reset Vectors.

#### Blender issues

* Crash on UNDO - try checking global undo in system, setting undo steps/memory limit.

### Misc

#### Level Cleanup and Scale

* Add "Empty", Ctlr+P parent to it (last clicked item is Parent), set scale, Alt+P unparent, F3 - Apply All Transforms.
* Separating/centering objects: join meshes, set origin (N - Tool - Origin Only), separate - by material, Apply All Transforms.
  Note it copies materials, needs reassigning and cleanup (e.g. using View as Blender File in outliner).

#### Blender Settings

* Remove the cube, then file - defaults - save startup file.
* Z-fighting in perspective view can be fixed by increasing (e.g. to 1m) Clip Start in view properties (N).
* It's handy to bind W to walk mode (you need to unbind W in Settings - Keymap, then add W to Walk Navigation).
* Clear the scene and save startup file after changing settings.

#### Instancing

Looks like export plugin makes full copies. Use [paste_to_ue](https://github.com/joric/paste_to_ue) instead.

* Assign one material to multiple objects: select object with material LAST, F3 - Link materials

## References

* https://github.com/Microsoft/TRELLIS Image to 3D Asset
* https://youtu.be/TGbqMb7ic38 Modelling tutorial (Blender + Painter Scale Creature)