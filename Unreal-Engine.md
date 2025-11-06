Read about Blender-UE pipeline in the [[Blender]] article.

### Themes

* https://www.reddit.com/r/unrealengine/comments/ulswzw/is_there_no_way_to_load_a_theme_in_ue5
* Light UE5: https://pastebin.com/QssTrV1e
* Copy the themes to the themes folder at UE_5.4\Engine\Content\Slate\Themes
* Go to Edit - Editor Preferences - Active Theme, change the theme
* (Optional) change application scale on the same page (e.g. set it to 1.25)

### Version control

.gitattributes:

```
# UE file types
*.uasset filter=lfs diff=lfs merge=lfs -text
*.umap filter=lfs diff=lfs merge=lfs -text

# Raw Content types
*.fbx filter=lfs diff=lfs merge=lfs -text
*.3ds filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
*.png filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.xcf filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text

# Blender
*.blend filter=lfs diff=lfs merge=lfs -text
```

* Use `git add docs src/Config src/Content assets/*.blend README.md .gitattributes && git commit -am "updated files" && git push`
* You can do `git lfs prune` occasionally when there's no space left in the LFS.

### Adding new map

* Import FBX as a bunch of meshes (do not combine), uncheck generate collisions (collisions in UE5 are bad).
* Clone existing map (you need lighting), drop all meshes there, generate collisions for objects in object edit mode.
* Set default level in project settings (Game Default Map / Editor Startup Map).
* Collisions in UE5 CAN use poligon soup: in mesh properties set Collision Complexity set Use Complex Collision As Simple.
* Also project settings: Default Shape Complexity - Use Complex Collision As Simple.
* If collision is inverted, you can try Double Sided Geometry under Collision section.
* Walkable slope is in Character Movement Component. You can also set step size there (useful for climbing short objects).

### Blueprints

* Change idle pose: click on ABP_Manny, AnimGraph-Locomotion-Idle - add Play Standard_Idle, draw from pose to Output Animation Pose.

### Materials

* Inputs you need the most are the VectorParameter for color, Texture Sampler for texture, and ScalarParameter for transparency.
* Animating UV: https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/Materials/HowTo/AnimatingUVCoords/

### Renderer

* Fix glitchy shadows: Edit - Project Settings - Shadow Map Method - change Virtual Shadow Maps (very high res) to Shadow Maps (regular).
* Add lens flare: select PostProcessVolume, enable bloom, enable lens flares. Select directional light, hold Ctrl+L and move mouse.
* If there's no gizmo on Ctrl+L go to Directional Light transforms, click Unlock/Lock on Scale, that fixed it for me.

### Controls

* Input/IMC_Default add IA_Attack entry, the use it as enhanced input (create IA_Attack first, copy from IA_Jump)
* You also can bind attack to a trigger variable, as shown here:
* Lock character rotation while aiming: just set Use Controller Rotation Yaw to true.

![ue5_attack](https://github.com/user-attachments/assets/485695b9-53f5-4bf0-912f-015f93433965)

* Add mesh switch, camera speed and movement speed with blueprints (BP_ThirdPersonCharacter - EventGraph - Character Movement - Set Max Walk Speed):

![ue5_camera_speed](https://github.com/user-attachments/assets/4d37c15f-aad6-4373-bb32-b384504a28cc)

### Adding new skeleton

* Characters/Mannequins/Animations/ABP_Manny - RMB - retarget - use IK retargeter, rename to ABP-Gnome.
* Blueprints/BP_ThirdPersonCharacter - prop sidebar - Use Animation Blueprint - ABP_Gnome.
* Go through ABP_Gnome, edit animation nodes (Idle, walk etc).

### Adding enemies

Uses PawnSensing, AiMoveTo, and NavMeshBoundsVolume, everything is pretty much automated, it can even walk around obstacles (!)

Tutorial: https://www.youtube.com/watch?v=xm-7m5Fw1HU

* Create character blueprint (it will create a capsule and a viewport). Double click, add mesh to viewport tab.
* Add a system to know if player is in front of him. In the character view click + add "Pawn Sensing".
* Click on Pawn sensing, go down to events and add one event "On See Pawn".
* In variables, add isSeeingPlayer boolean variable. Drag from OnSeePawn to Set to set isSeeingPlayer on event.
* Add custom event FollowPlayer. Drag from isSeeingPlayer to FollowPlayer function.
* From FollowPlayer branch out with isSeeingPlayer to AiMoveTo, set pawn to Self, set TargetActor to GetPlayerCharacter (you can also use pawn from PawnSensing).
* In the level editor, add Enemy character, click Add in the top panel, add NavMeshBoundsVolume, scale it to make it large (hit P to visualize bounds).
* Create blend space blueprint BP_Blend_Follow for walking as usual, then create animation blueprint ABP_Enemy for enemy.
* Click animation blueprint, select BP_Blend_Follow from asset browser, drag to output pose. Click BlendspacePlayer input pin, promote to variable (or create Speed variable).
* In the event graph of ABP_Enemy, TryGetPawnOwner - cast to PB_EnemyAI, set target to CharacterMovement - Velocity - VectorLength - Speed (drag from cast to set speed also).
* Set enemy animation blueprint to animclass - ABP_Follow, thats about it, it should follow the player now and play animation.
* Finetuning: you can set PawnSensing - peripheral vision angle to 180 (larger values disable vision).
* Camera clipping issues: change CameraBoom Probe Channel from Visibility to Camera, change Collision preset in the sidebar to Custom and set Camera to Ignore.
  (see https://forums.unrealengine.com/t/camera-collision-problem/20725/2)
* Adding random roam: see https://youtu.be/Mi7r0LqUmOE and https://forums.unrealengine.com/t/how-to-tell-when-a-pawn-is-no-longer-sensed-pawnsensing/362259/2

Jumping enemies (or enemies using jumppads) utilize "navlink proxy":

* https://youtu.be/G4GHa-zmQR8

There are simple link and smart link (the latter supports events for jumping NPCs).
To jump between two points with "Launch Character", there's a built-in function "Suggest Projectile Velocity Custom Arc".
To show navigation mesh, hold P. Check "Smart Link is Relevant".

* Autogenerated Physics assets in ragdolls are bad, just remove all the small bones in the editors, should be fine.
* Throwback (use StopActiveMovement) https://forums.unrealengine.com/t/unreal-4-22-how-to-cancel-or-stop-ai-move-to-node-after-already-started-working

Ali Elzoheiry tutorials:

* Behavior Trees - Smart Enemy AI (part 1): https://youtu.be/-t3PbGRazKg
* Behavior Trees - Patrolling states (part 2): https://youtu.be/WFV5IewGks8
* Behavior Trees - EQS and AttackTarget (part 4): https://youtu.be/Oy_LojjRiWo?t=2019
* Behavior Trees - Enemy Types (part 5): https://youtu.be/UDsbwnuD22Q
* Behavior Trees - Perception (part 9): https://youtu.be/gsyZdKYAT_4
* Damage system - https://youtu.be/o3uFXnNxwKE
* Smart Enemy AI | (Part 8: Player Attack & Enemy Block): projectile/targeting/camera setup https://youtu.be/84upuVN6s1Y?t=2158
* Smart Enemy AI | (Part 8.5: Fix Bugs & Improvements): Aiming system bugfixes: https://youtu.be/5mdATB4uYko?t=1462

https://youtu.be/U9WionHmfCM

### Adding sprint

* See tutorial: https://youtu.be/f-NEj00qprs
* For proper run animation you just need to adjust animation blend blueprint (set axis length to max speed).

### Adding FPS counter

* See tutorial https://youtu.be/wz1prBmxmPE  
* Add Widget Blueprint, bind text in sidebar to GetText, edit GetText blueprint.
* To avoid multiple overlays on respawn, add branch with IsLocalController.

### Adding Health bar

* See https://youtu.be/BpTKS5-9KnE

### Adding billboards

* Add blueprint, billboard material, select material, change material properties
* In texture properties (double click on texture) set wrapping method to Clamp (or set Sampler Source to "Shared: Clamp" in the TextureSample properties).
* Rotate over time: https://forums.unrealengine.com/t/rotating-texture-over-time/477244
* Scroll over time: https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/Materials/HowTo/AnimatingUVCoords

### Processing collisions

* Add Event ActorBeginOverlap - Cast to specific class - on success - Action (e.g. Destroy actor)
* In mesh coliders, check GenerateOverlapEvents in level view (not in the asset view)
* Detect falling OOB https://forums.unrealengine.com/t/default-player-out-of-bounds-behavior-cant-find-information-on-this/847389/2
  disable Enable World Bounds Check in world settings
* You can also check if player was destroyed in Tick event and reload the level

### Ladders

* Each collider can override Walkable Speed, it's in instance properties.
* To adjust speed in CharacterMovement set MaintainHorizontalGroundVelocity to false

### Respawn

* See https://docs.unrealengine.com/4.26/en-US/InteractiveExperiences/HowTo/RespawnPlayer/

### Move along the spline

* https://youtu.be/jjvPoTSTjsw

### Projectiles

* Basic projectiles https://youtu.be/hkQ9bEwpfV8
* Bow and arrow: https://youtu.be/uwKuinJCJyI
* Camera animation for aiming: https://youtu.be/jppSFQZLjWg
* Line trace: https://forums.unrealengine.com/t/line-trace-from-screen-center-to-world/295399/8
* Third person targeting (look at): https://youtu.be/1JKUeYftUEM?t=2513
* Boomerang mechanics https://forums.unrealengine.com/t/boomerang-mechanics/447601/2
* Setting time to live: in BP properties set "Initial Life Span" in seconds.

### Cutscenes

* Cinematic cutscenes https://youtu.be/ors5Ma_ZkOE

### Animation

* If animation plays after entering ragdoll: either add all bones to physics asset or use GetMesh -> SetAnimationMode [custom].
* If animation plays in blender and preview but not in game - make sure you selected ABP_* as animation blueprint!
* To blend upper body animation with lower body, use Layered Blend Per Bone, see https://youtu.be/y7iLItzwGTM?t=320

### Unreal Engine Issues and Tips

* Failed import for Blueprint, redirection: Left click on Content Folder, "Fix Up Redirections".
* Smooth rotation for the enemies: Uncheck "Use Controller Rotation Yaw" in the blueprint root and check "Orient Rotation To Movement" in character movement.
* AI debugger should be enabled in Project Settings - AISystem - Enable Debugger Plugin. Redefine numpad: Project Settings (Engine) Gameplay Debugger - Input
* WARNING AI debugger turns off debug messages until engine restart (BUG!) so restart Unreal if you don't see debug messages.
* Automated reimport: Edit - Editor Preferences - search for "reimport" add directory and `map to`, add `*.fbx`, check "include".
* "Failed to revert package which was marked for delete." - submit files to git (unchecking "Add New Files when Modified" doesn't help).

To show perception I bind backslash (a key next to tilde). Use key 5 to toggle perception visualization.
To switch between enemies, just look at selected one and toggle backslash.
Enemies usually can't lock if player is inaccesbile (e.g. there are no paths for the enemies to jump down).

### Game Items

* Import from Blender: https://forums.unrealengine.com/t/modular-scene-import-fbx-mesh-instances/289388/19
	* DISCLAIMER: This is not very pretty as you can't edit or move items in editor.
	* Create a dummy named SOCKET_nameofthing for each item with corresponding transforms
	* Parent all SOCKET_* to root e.g. SM_Items (use a cube as a root, as send2ue doesn't export empty roots).
	* Create BP_Items, add it to level, add SM_Items to it, spawn all in Event Graph (use GetAllSocketNames).

```python
# Blender scripting
load=lambda bp:bpy.data.objects.new('SOCKET_'+bp, None)
add=lambda bp,c:(o:=load(bp),setattr(o,'location',[*c]),bpy.context.collection.objects.link(o))
add("coin",(23.29,76.29,-32.83))
add("coin",(23.29,77.27,-32.57))
```

* Import to UE from list: https://forums.unrealengine.com/t/populate-level-blueprint-using-python/152374/2
	* Just add all items to level in editor as static actors using UE editor scripting (spawn_actor_from_class).

```python
# UE4 scripting
eli,eal=unreal.EditorLevelLibrary,unreal.EditorAssetLibrary
load=lambda bp:eal.load_blueprint_class(eal.load_asset(bp).get_outer().get_full_name())
add=lambda bp,c:eli.spawn_actor_from_class(load(bp),unreal.Vector(*c),unreal.Rotator(0,0,0))
add("/Game/Items/BP_Coin",(23.29,76.29,-32.83))
add("/Game/Items/BP_Coin",(23.29,77.27,-32.57))
```

Also see https://github.com/joric/paste_to_ue

### Game UI

* Esc is owned by PIE (works in standalone). Redefine in Editor settings - play world - stop simulation.
* Used this tutorial https://www.youtube.com/watch?v=CHCdBAiiIa4
  * Code ready to paste: https://github.com/NanceDevDiaries/PauseMenu
  * Link the SetText of your EventConstruct to a EventPreConstruct, too.
    That makes the text change in the UMG Editor directly.. so you have a live preview for buttons.
  * PlayerController -> GetHUD is an obsolete property.
* Another CommonUI tutorial https://youtu.be/80flMwKhhcY
  https://dev.epicgames.com/documentation/en-us/unreal-engine/common-ui-quickstart-guide-for-unreal-engine
* Anchor points explained https://www.youtu.be/3vhF5Bocp5I

### Ambient light

Copy Engine\Content\EngineResources\GrayLightTextureCube.uasset to project.
Add postprocessing volume, check "Unbound". Add "Ambient Cubemap" texture, set 0.1 intensity.

### Outline 

Before that you need to enable custom depth in Project Settings - Engine - Rendering - Postprocessing - Custom Depth-Stencil pass - Enabled with stencil.
Then add postprocessing material to postprocessing volume. Objects with Custom depth enabled will be highlighted.
If you want to be able to change the highlight color in runtime, you can use an actor with post process component
and place that in the level instead of post process volume.

* https://youtu.be/rGqlReFObYQ largest one one but works great
* https://youtu.be/YVTcH6da32Y stencil-based, allows to copy-paste materials
* https://forums.unrealengine.com/t/disabling-custom-depth-rendering-on-certain-objects/299716/2 z-buffer

### Carrying Objects

* https://youtu.be/bCAlowYEYEI this works. Use Teleport flag for ragdolls.
* https://youtu.be/hKG4_ptempA dragging ragdolls in UE4
* https://youtu.be/f6lsyvDQ67g picking objects from different heights

### Pressure Buttons

* https://youtu.be/gy3v_oNL5z4

### Edit Animations

* Click on Animation Sequence
* Window - check Skeleton Tree
* https://www.youtube.com/watch?v=UeVQ4VU7cKc

### Multiplayer

* Build with desired number of players. 
* Type `open thirdpersonmap?listen` in the server console.
* Type `open <ServerIP>` in the client console.
* You can also use "listen" option in the "Open Level" node for server and IP as level name for the client.
* https://dev.epicgames.com/documentation/en-us/unreal-engine/online-session-nodes?application_version=4.27
* For internet multiplayer you have to setup EOS account https://youtu.be/Fd9m4cG2hnU

### Vehicles

* https://youtu.be/5cRlIuGVx-U How to Enter and Exit a Vehicle in Unreal Engine 5 - Car Interaction
* https://forums.unrealengine.com/t/how-can-i-make-a-free-look-camera-for-a-vehicle/299637
* Fixing car controls to allow mouselook:
  * paste IA_Look input and linked Controler Input nodes to Vehicle Pawn
  * Check Use Control Rotation for BackSpringArm
  * Set Inherit props for Arm
  * Disable rotation lag for Arm
* Fixing export issues with scale and boundaries:
  * For BlenderTools, scale armature up 100x size to avoid armature issues at export.
  * To adjust wheel size, copy old wheel classes (front/rear) and change wheel radius.
  * To add boundaries, add capsules to the car body (not to the axles)

### Climbing

* https://youtu.be/xbFW1TdcFHU Climb Everywhere Component 5.5

### Water Plugin

* https://youtu.be/lxTUak5fxRA needs experimental water plugin enabled
* https://youtu.be/arvhK4tvYuY requires landscape so may need height maps
* https://youtu.be/0UFRpnNb5So swimming system
* https://youtu.be/w3tTbVNkuwA Water System (Unreal Fest Online 2020)
* https://youtu.be/RVgxi-PN8c8?t=581 RPG ocean foam (from 9:41)
* https://youtu.be/J3BlkZF0484 RPG liquid sim
* https://youtu.be/J_FjSClbNIg buoyancy (pontoons)
* https://youtu.be/9JSWSFU-7XQ?t=195 enabling foam in UE 5.5
* https://youtu.be/4q8mQOn3YSw waves (TODO)

Foam:

* Locate and local copy Water Material Ocean, Water Material. Set ocean parent to local water material.
* Water Material - Beach Foam > "Disabling due..." > Transition phase(1&2); Output Foam Scattering > "Multiply".
* Enable Caustics, enable Foam.
* Foam Scattering Mip: 2.0 (noise texture), Depth for DF Foam: 12.5 (closer), Foam Dpeth (sic!) Min: 1000 (intensity)
* Optional: Foam Scatter Bias: 0.2, Heigth bias: -1 (0.0 paints waves)

Misc:

* Show engine content (gear context menu)
* Add Water Collison Profile - in the error log click "add ini" (fixes postprocess volume)
* Add BP_FluidSim_01 to map (from + all menu), select water body, check Follow Player
* BeginPlay - Spawn Actor (BP_Dynamic_Force_Component) - Attach to component (Snap to target)
* There's "Water_Material" material in the engine folders. You can apply instance to any plane.
* (TODO) Underwater postprocess caustics https://forums.unrealengine.com/t/water-caustics/28155

### Niagara Water

Niagara water is an alternative to Water Plugin, but much slower. Use with care.

* Niagara Ocean https://dev.epicgames.com/community/learning/tutorials/qM1o/unreal-engine-ocean-simulation
* https://youtu.be/5aROMA2KQPc Unreal Engine 5 Niagara Fluids 2D Interactive Water
* Do not use 3D Pool (for performance reasons), use Grid 2D SW Particle Collisions
* Set "collider" tags on Actor, make sure main character collision is set to "Overlap All Dynamic".

Effects:

* https://docs.google.com/spreadsheets/d/1Y-iDNmOViuthqm-OWEpIl0nGxco0RPUq sounds (from ep. 20)
* https://youtu.be/iI0FW8yJBKU RPG ep. 20 - footstep sounds vs water (shallow/medium/deep)
* https://www.fab.com/listings/49dc53b7-0a5f-4905-8951-e42aaf1135e4 Footsteps VFX Pack (free) for ep. 21
* https://youtu.be/dMGJv23ezrc RPG ep. 21 - water splash particles

### Sounds

* Footsteps: https://youtu.be/3BU8nn79xGo

### Quests

* Quest system by Ryan Laley: https://www.youtube.com/watch?v=_SlvjzniqyU

### VR

Used VRTemplate from library and add your resources to it. The target is Android (OpenXR) for Quest 2. Needs Android Studio and all. 

* Project Settings - Package Game Data inside APK? - enable

Cannot disable AFS (Android File Server) apk generation, just leave it as is, install scripts ignore it.

### References

* Tips: https://www.reddit.com/r/unrealengine/comments/tszv3e/could_you_guys_share_some_tips_and_tricks_you/
* Tips: https://www.cbgamedev.com/blog/50-quick-tips-and-tricks-for-unreal-engine-how-many-do-you-know
* Style Guide: https://github.com/Allar/ue5-style-guide

