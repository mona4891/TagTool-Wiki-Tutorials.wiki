================================================================================
     ELDEWRITO WEAPON SKIN & MODEL PORT GUIDE
     TagTool (Epsilon Fork) + Epsilon | ElDewrito 0.7.1
================================================================================

A complete guide for porting a weapon model from Halo 3 MCC and applying a
custom texture skin using TagTool and Epsilon.

TOOLS NEEDED:
  - TagTool.exe   MtnDewIt's Epsilon fork (his GitHub releases page)
  - Epsilon.exe   MtnDewIt's Epsilon tag editor (his GitHub releases page)
  - tags.dat      ElDewrito base cache (ElDewrito\maps\tags.dat)
  - Halo 3 MCC    Installed via Steam


================================================================================
TABLE OF CONTENTS
================================================================================

  1. Understanding the Tag Chain
  2. Project Setup
  3. Porting a Weapon Model from Halo 3 MCC
  4. Applying a Custom Texture Skin
  5. Using Epsilon
  6. Building a Script
  7. Battle Rifle Complete Reference
  8. Commands Quick Reference
  9. Common Mistakes & Gotchas


================================================================================
1. UNDERSTANDING THE TAG CHAIN
================================================================================

Every weapon is built from a chain of tags referencing each other:

  weapon (.weapon)
    -> render model (.render_model)
         -> material slots [0..N]
              -> shader (.rmsh)
                   -> texture slots
                        -> bitmap (.bitmap)  <- your texture lives here

To apply a custom texture:
  1. Import your DDS as a new bitmap tag
  2. Duplicate the shader(s) for the parts you want to reskin
  3. Assign your bitmap to the duplicated shader
  4. Point the render model's material slot(s) to your new shader
  5. Save into the .pak

Always duplicate shaders rather than editing them directly. Editing directly
changes every object in the game that uses that shader. Always use a unique
suffix when naming duplicated tags (e.g. _custom or your initials).


================================================================================
2. PROJECT SETUP
================================================================================

--------------------------------------------------------------------------------
CREATING A .PAK FILE
--------------------------------------------------------------------------------

You can create a pak directly from a script using CreateModPackage:

  CreateModPackage my_skin

Everything runs in RAM until SaveModPackage is called, which writes the file
to disk. To edit an existing pak use OpenModPackage instead.

NOTE: Running CreateModPackage with the same name again overwrites the original.
After saving with SaveModPackage, reopen with OpenModPackage to continue editing.

--------------------------------------------------------------------------------
build.bat
--------------------------------------------------------------------------------

  @echo off
  echo Building weapon skin pak...

  set TAGTOOL=C:\Path\To\TagTool.exe
  set TAGS=C:\Path\To\ElDewrito\maps\tags.dat

  "%TAGTOOL%" "%TAGS%" "%~dp0mod.cmds"

  echo Done!
  pause

--------------------------------------------------------------------------------
TEXTURE FORMAT
--------------------------------------------------------------------------------

  Format : DXT1 for color/diffuse (no transparency), DXT5 with alpha
  Size   : Resolution must be divisible by 4 (e.g. 512x512, 1024x1024)
           This is a DXT format requirement -- the smallest valid size is 4x4
  Curve  : xRGB for color/diffuse, linear + DXN for normal/bump maps

NOTE ON BUMP MAPS:
  TagTool does not support importing DXN directly. To import a bump/normal map,
  save the image as A8R8G8B8 format first (to preserve quality), then import
  using the linear curve and DXN conversion flag:

  GenerateBitmap <tagname> <path> linear DXN


================================================================================
3. PORTING A WEAPON MODEL FROM HALO 3 MCC
================================================================================

TagTool reads MCC map files directly -- no conversion tools needed. It auto-
detects whether the source is an original Xbox 360 or MCC PC map file.

When you port a render model, TagTool automatically ports ALL dependencies
recursively -- the model geometry, all shaders, and all bitmaps including
bump maps, normal maps, and PBR textures. The recursive flag is on by default.

--------------------------------------------------------------------------------
WHY NameBlamTag IS IMPORTANT
--------------------------------------------------------------------------------

If a tag with the same path already exists in ElDewrito's cache, PortTag will
silently skip it. The solution is to rename the tag in the source cache first
using NameBlamTag, giving it a unique name that doesn't conflict.

This is the correct approach -- do NOT use the replace flag. Using replace can
break existing tags that other parts of the game depend on.

--------------------------------------------------------------------------------
THE CORRECT PORTING WORKFLOW
--------------------------------------------------------------------------------

IMPORTANT: Open the pak FIRST, then open the MCC cache from inside the pak
context. Doing it in reverse causes PortTag to silently fail.

  # Step 1: Open your pak first
  OpenModPackage "C:\Path\To\ElDewrito\mods\my_skin.pak"

  # Step 2: Open the MCC map as a porting source
  OpenCacheFile "C:\Path\To\Halo MCC\halo3\maps\salvation.map"

  # Step 3: Verify the tag exists (optional)
  ListBlamTags render_model contains:battle_rifle

  # Step 4: Rename the tag in the source cache to avoid conflicts
  NameBlamTag objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle.render_model objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx

  # Step 5: Port the renamed tag
  # recursive is on by default -- all shaders and bitmaps port automatically
  PortTag objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx.render_model

  # Step 6: Exit the porting context
  Exit

  # Step 7: Wire the weapon to use the newly ported model
  EditTag objects\weapons\rifle\battle_rifle\battle_rifle.weapon
  SetField FirstPerson[0].FirstPersonModel objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx.render_model
  SetField FirstPerson[1].FirstPersonModel objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx.render_model
  SaveTagChanges
  Exit

  SaveModPackage

--------------------------------------------------------------------------------
WHAT PORTTAG IMPORTS AUTOMATICALLY
--------------------------------------------------------------------------------

When porting a render model, TagTool recursively ports everything it needs:

  - The render model geometry
  - All shader tags (.rmsh) and shader templates (.rmt2)
  - All bitmap tags (.bitmap) including:
      * Main diffuse/color maps
      * Bump/normal maps (automatically converted to ElDewrito format)
      * PBR spec/roughness maps (automatically converted)
      * Self-illumination maps
      * Detail maps

You do NOT need to manually export or import these textures -- TagTool handles
all format conversion automatically during the port.

--------------------------------------------------------------------------------
MCC MAP FILES
--------------------------------------------------------------------------------

Default Steam location:
  C:\Program Files (x86)\Steam\steamapps\common\
    Halo The Master Chief Collection\halo3\maps\

  salvation.map   contains first-person weapon models and their assets
  shared.map      contains compiled asset data referenced by other maps
                  (does not contain browsable tags -- use salvation.map
                  for weapon porting)

--------------------------------------------------------------------------------
SEARCHING TAGS IN THE MCC CACHE
--------------------------------------------------------------------------------

After OpenCacheFile, use ListBlamTags to search. Tag groups have both
shorthand and longhand forms -- both work:

  Shorthand   Longhand        Asset type
  ---------   ------------    ----------
  mode        render_model    3D models
  bitm        bitmap          textures
  rmsh        shader          shaders
  weap        weapon          weapon tags
  snd!        sound           sounds

Examples:
  ListBlamTags render_model contains:battle_rifle
  ListBlamTags mode contains:sniper
  ListBlamTags bitm contains:battle_rifle


================================================================================
4. APPLYING A CUSTOM TEXTURE SKIN
================================================================================

After porting the model, you can replace specific textures with your own.
The most common target is the main diffuse (color) texture. Bump maps, PBR
maps, and other textures are already correctly set by the port.

--------------------------------------------------------------------------------
EDITING SHADERS -- USE SETBITMAP AND LISTBITMAPS
--------------------------------------------------------------------------------

When editing shader tags use the dedicated shader commands. These are cleaner
and more reliable than the generic EditBlock + SetField approach:

  ListBitmaps              Lists all texture slots and their current bitmaps
  ListArguments            Lists all value arguments (roughness, tint etc.)
  SetBitmap <slot> <tag>   Assigns a bitmap to a named texture slot
  SetArgument <name> <v>   Sets a value argument

Always run ListBitmaps first after entering a shader tag to see the available
slot names and what is currently assigned to each one.

Example:

  EditTag objects\weapons\[weapon]\shaders\[weapon]_metal_custom.rmsh
  ListBitmaps
  SetBitmap base_map objects\weapons\[weapon]\bitmaps\[weapon]_custom.bitmap
  SaveTagChanges
  Exit

--------------------------------------------------------------------------------
IDENTIFYING MATERIAL SLOTS
--------------------------------------------------------------------------------

The render model has multiple material slots each pointing to a shader. Shader
names are usually self-explanatory:

  Shader name contains...    Part of weapon
  -------------------------  ------------------
  metal                      Main metal body
  rubber                     Rubber grip parts
  lens                       Scope lens
  ones / tens                Bullet counter digits
  decal                      Decal overlay
  halogram                   Hologram effect

For most weapons, skinning the metal and rubber shaders covers the main visible
body. Use Epsilon's visual tag browser or RTE (see Section 5) to identify slots
quickly without rebuilding the pak each time.

--------------------------------------------------------------------------------
THE SKIN SCRIPT TEMPLATE
--------------------------------------------------------------------------------

  SetVariable working_directory "C:\MyProject\Textures"

  OpenModPackage "C:\Path\To\mods\my_skin.pak"

  # Import custom diffuse texture
  GenerateBitmap objects\weapons\[weapon]\bitmaps\[weapon]_custom "working_directory\my_texture.dds" xRGB

  # Duplicate metal shader
  DuplicateTag objects\weapons\[weapon]\shaders\[weapon]_metal_ogx.rmsh objects\weapons\[weapon]\shaders\[weapon]_metal_custom

  # Assign custom diffuse -- bump and other maps stay as ported from H3
  EditTag objects\weapons\[weapon]\shaders\[weapon]_metal_custom.rmsh
  SetBitmap base_map objects\weapons\[weapon]\bitmaps\[weapon]_custom.bitmap
  SaveTagChanges
  Exit

  # Repeat DuplicateTag + EditTag for rubber shader and any other body shaders

  # Wire shaders to render model
  EditTag objects\weapons\[weapon]\fp_[weapon]\fp_[weapon]_ogx.render_model
  SetField Materials[0].RenderMethod objects\weapons\[weapon]\shaders\[weapon]_metal_custom.rmsh
  SetField Materials[1].RenderMethod objects\weapons\[weapon]\shaders\[weapon]_rubber_custom.rmsh
  SaveTagChanges
  Exit

  SaveModPackage

--------------------------------------------------------------------------------
ADDING CUSTOM BUMP AND PBR MAPS (ADVANCED)
--------------------------------------------------------------------------------

If you want to replace the bump or PBR textures with custom ones, note that
TagTool does not support importing DXN format directly. The workflow is:

  1. Export your normal map image as A8R8G8B8 format (not DXT)
  2. Import with linear curve and DXN conversion flag:
       GenerateBitmap <tagname> <path> linear DXN
  3. Assign to the bump_map slot:
       SetBitmap bump_map objects\weapons\[weapon]\bitmaps\[weapon]_bump_custom.bitmap

For PBR spec/roughness maps use xRGB curve and assign to material_texture slot.


================================================================================
5. USING EPSILON
================================================================================

Epsilon is a visual tag editor that works alongside TagTool. The recommended
workflow is to use both together -- browse and test in Epsilon, script in
TagTool.

--------------------------------------------------------------------------------
KEY EPSILON FEATURES
--------------------------------------------------------------------------------

TAG BROWSER
  The left panel shows all tags organized by folder. Use the search bar to
  find tags by name. Click any tag to open it in the visual editor.

TAGTOOL SHELL TAB
  A built-in TagTool console inside Epsilon. Run any TagTool command while
  browsing tags visually at the same time. Recommended over standalone TagTool
  for interactive work.

COMMAND LOG
  A panel on the right side (Command Log tab) that records every change you
  make in the visual editor and shows the equivalent TagTool command for each
  change. Copy these commands directly into your mod.cmds script.
  This saves significant time -- Epsilon writes the commands for you.

RTE (REAL-TIME EDITING)
  Epsilon can connect to a running ElDewrito process and push tag changes
  directly into game memory. Changes appear in-game instantly without
  rebuilding the pak or restarting.

  To use RTE:
    1. Launch ElDewrito and load into a game or forge
    2. Open Epsilon -- an RTE target selector appears in the toolbar
    3. Select the eldorado.exe process to connect
    4. Edit any field and click Poke to push the change live
    5. Enable Auto-Poke to apply changes automatically as you edit

  RTE is useful for identifying material slots, testing shader values, and
  fine-tuning textures live without rebuilding.

  IMPORTANT: RTE changes are temporary -- they are lost when the game closes.
  Always write final values into your mod.cmds script.


================================================================================
6. BUILDING A SCRIPT
================================================================================

Complete template combining model port + custom skin:

  # ============================================
  # [Weapon Name] Model Port + Custom Skin
  # ============================================

  SetVariable working_directory "C:\MyProject\Textures"
  SetVariable mcc_maps "C:\Path\To\Halo MCC\halo3\maps"

  CreateModPackage my_weapon_skin


  # ---- PORT THE MODEL ----
  OpenCacheFile "mcc_maps\salvation.map"
  NameBlamTag objects\weapons\[weapon]\fp_[weapon]\fp_[weapon].render_model objects\weapons\[weapon]\fp_[weapon]\fp_[weapon]_ogx
  PortTag objects\weapons\[weapon]\fp_[weapon]\fp_[weapon]_ogx.render_model
  Exit


  # ---- IMPORT CUSTOM DIFFUSE TEXTURE ----
  GenerateBitmap objects\weapons\[weapon]\bitmaps\[weapon]_custom "working_directory\my_texture.dds" xRGB


  # ---- DUPLICATE AND CONFIGURE METAL SHADER ----
  DuplicateTag objects\weapons\[weapon]\shaders\[weapon]_metal.rmsh objects\weapons\[weapon]\shaders\[weapon]_metal_custom
  EditTag objects\weapons\[weapon]\shaders\[weapon]_metal_custom.rmsh
  SetBitmap base_map objects\weapons\[weapon]\bitmaps\[weapon]_custom.bitmap
  SaveTagChanges
  Exit


  # ---- DUPLICATE AND CONFIGURE RUBBER SHADER ----
  DuplicateTag objects\weapons\[weapon]\shaders\[weapon]_rubber.rmsh objects\weapons\[weapon]\shaders\[weapon]_rubber_custom
  EditTag objects\weapons\[weapon]\shaders\[weapon]_rubber_custom.rmsh
  SetBitmap base_map objects\weapons\[weapon]\bitmaps\[weapon]_custom.bitmap
  SaveTagChanges
  Exit


  # ---- WIRE SHADERS TO RENDER MODEL ----
  EditTag objects\weapons\[weapon]\fp_[weapon]\fp_[weapon]_ogx.render_model
  SetField Materials[0].RenderMethod objects\weapons\[weapon]\shaders\[weapon]_metal_custom.rmsh
  SetField Materials[1].RenderMethod objects\weapons\[weapon]\shaders\[weapon]_rubber_custom.rmsh
  SaveTagChanges
  Exit


  # ---- WIRE WEAPON TO MODEL ----
  EditTag objects\weapons\[weapon]\[weapon].weapon
  SetField FirstPerson[0].FirstPersonModel objects\weapons\[weapon]\fp_[weapon]\fp_[weapon]_ogx.render_model
  SetField FirstPerson[1].FirstPersonModel objects\weapons\[weapon]\fp_[weapon]\fp_[weapon]_ogx.render_model
  SaveTagChanges
  Exit


  # ---- SAVE ----
  SaveModPackage


================================================================================
7. BATTLE RIFLE COMPLETE REFERENCE
================================================================================

MCC MAP:      salvation.map
MODEL TAG:    objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle.render_model
WEAPON TAG:   objects\weapons\rifle\battle_rifle\battle_rifle.weapon

RENAME TO:    objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx

SHADERS PORTED AUTOMATICALLY:

  objects\weapons\rifle\battle_rifle\shaders\battle_rifle_metal.shader
  objects\weapons\rifle\battle_rifle\shaders\battle_rifle_rubber.shader
  objects\weapons\rifle\battle_rifle\shaders\battle_rifle_lens.shader
  objects\weapons\rifle\battle_rifle\shaders\ones.shader
  objects\weapons\rifle\battle_rifle\shaders\tens.shader
  objects\weapons\rifle\battle_rifle\shaders\battle_rifle_metal_pbr.shader
  objects\weapons\rifle\battle_rifle\shaders\battle_rifle_rubber_pbr.shader

BITMAPS PORTED AUTOMATICALLY:

  objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle.bitm       main diffuse
  objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle_bump.bitm  normal map
  objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle_illum.bitm self-illum
  objects\weapons\rifle\battle_rifle\bitmaps\numbers_plate.bitm      bullet counter
  objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle_pbr_diffuse.bitm
  objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle_pbr_spec_rough.bitm

METAL SHADER TEXTURE SLOTS (from ListBitmaps):

  [0] base_map        main color texture        <- replace this with your skin
  [1] detail_map      surface detail overlay
  [2] bump_map        normal/bump map            <- ported from H3 automatically
  [3] bump_detail_map fine surface detail
  [4] material_texture PBR spec/roughness
  [5] self_illum_map  self-illumination/glow

COMPLETE BR mod.cmds:

  SetVariable working_directory "C:\MyProject\Textures"

  CreateModPackage br_ogx_skin

  # Port H3 MCC BR model with all dependencies
  OpenCacheFile "C:\Path\To\Halo MCC\halo3\maps\salvation.map"
  NameBlamTag objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle.render_model objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx
  PortTag objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx.render_model
  Exit

  # Import custom diffuse texture
  GenerateBitmap objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle_ogx "working_directory\my_texture.dds" xRGB

  # Duplicate and configure metal shader
  DuplicateTag objects\weapons\rifle\battle_rifle\shaders\battle_rifle_metal.rmsh objects\weapons\rifle\battle_rifle\shaders\battle_rifle_metal_ogx
  EditTag objects\weapons\rifle\battle_rifle\shaders\battle_rifle_metal_ogx.rmsh
  SetBitmap base_map objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle_ogx.bitmap
  SaveTagChanges
  Exit

  # Duplicate and configure rubber shader
  DuplicateTag objects\weapons\rifle\battle_rifle\shaders\battle_rifle_rubber.rmsh objects\weapons\rifle\battle_rifle\shaders\battle_rifle_rubber_ogx
  EditTag objects\weapons\rifle\battle_rifle\shaders\battle_rifle_rubber_ogx.rmsh
  SetBitmap base_map objects\weapons\rifle\battle_rifle\bitmaps\battle_rifle_ogx.bitmap
  SaveTagChanges
  Exit

  # Wire shaders to render model
  EditTag objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx.render_model
  SetField Materials[0].RenderMethod objects\weapons\rifle\battle_rifle\shaders\battle_rifle_metal_ogx.rmsh
  SetField Materials[1].RenderMethod objects\weapons\rifle\battle_rifle\shaders\battle_rifle_rubber_ogx.rmsh
  SaveTagChanges
  Exit

  # Wire weapon to model
  EditTag objects\weapons\rifle\battle_rifle\battle_rifle.weapon
  SetField FirstPerson[0].FirstPersonModel objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx.render_model
  SetField FirstPerson[1].FirstPersonModel objects\weapons\rifle\battle_rifle\fp_battle_rifle\fp_battle_rifle_ogx.render_model
  SaveTagChanges
  Exit

  SaveModPackage


================================================================================
8. COMMANDS QUICK REFERENCE
================================================================================

PAK MANAGEMENT:
  CreateModPackage <name>              Create a new pak (works in scripts)
  OpenModPackage <path>                Open an existing pak
  SaveModPackage                       Write pak to disk

PORTING:
  OpenCacheFile <map path>             Open MCC map as porting source
  ListBlamTags <group> contains:<name> Search tags in MCC cache
  NameBlamTag <original> <newname>     Rename tag in source cache
  PortTag <tag path>                   Port tag + all dependencies
  Exit                                 Close porting context

TAG EDITING:
  EditTag <tagpath>                    Enter tag editing context
  ListFields                           Show all fields
  SetField <field> <value>             Set a field value
  SaveTagChanges                       Save tag (inside EditTag only)
  Exit                                 Exit tag context

SHADER COMMANDS (use inside EditTag on a shader):
  ListBitmaps                          List all texture slots and assignments
  ListArguments                        List all value arguments
  SetBitmap <slot> <tag path>          Assign bitmap to a named texture slot
  SetArgument <name> <value>           Set a value argument

BITMAP IMPORT:
  GenerateBitmap <tag> <dds> <curve>         Import DDS as new bitmap (color)
  GenerateBitmap <tag> <dds> linear DXN      Import DDS as bump/normal map
                                             (save source as A8R8G8B8 first)

OTHER:
  DuplicateTag <source> <newname>      Copy a tag with a new name
  GetTagInfo <tagpath>                 Get index and info for a tag
  ListTags <pattern>                   Search tags in base cache
  SetVariable <name> <value>           Create a reusable variable
  DumpLog <path>                       Save session log to file


================================================================================
9. COMMON MISTAKES & GOTCHAS
================================================================================

1. NOT USING NameBlamTag BEFORE PORTTAG
   If a tag with the same path already exists in the cache, PortTag silently
   skips it. Always rename the tag first with NameBlamTag to avoid conflicts.
   Do NOT use the replace flag -- it can break existing tags.

2. WRONG ORDER -- PAK MUST BE OPEN BEFORE MCC CACHE
   Always open the pak with CreateModPackage or OpenModPackage FIRST, then
   open the MCC cache with OpenCacheFile. Reverse order causes silent failure.

3. SAVETAGCHANGES MUST BE INSIDE EDITTAG
   SaveTagChanges only works inside an EditTag context. If you get
   "unrecognized command", you exited the tag too early. Re-enter with EditTag.

4. EDITTAG CANNOT BE CALLED INSIDE ANOTHER EDITTAG
   Always Exit the current tag before opening another one.

5. USE TAG PATHS NOT INDICES IN SCRIPTS
   Tag indices are deterministic but differ between different base caches and
   map files. Always use full tag paths in scripts for portability.

6. SAVEMODPACKAGE WRITES TO DISK -- EVERYTHING BEFORE IS IN RAM
   Changes are only saved to the .pak file when SaveModPackage is called.
   If TagTool closes before SaveModPackage, all changes are lost.

7. USE SETBITMAP AND LISTBITMAPS FOR SHADERS
   When editing shader tags, use SetBitmap and SetArgument instead of
   EditBlock + SetField. They are cleaner and designed specifically for shaders.
   Always run ListBitmaps first to see available slot names.

8. YOU DON'T NEED TO MANUALLY EXPORT BUMP/PBR TEXTURES
   When you port a render model, TagTool automatically ports and converts all
   dependent bitmaps including bump maps and PBR textures. Only import custom
   textures if you want to replace the originals with your own versions.

9. BUMP MAPS REQUIRE A8R8G8B8 SOURCE FORMAT
   TagTool cannot import DXN directly. Save your bump map as A8R8G8B8 before
   importing, then use the linear DXN flags with GenerateBitmap.

10. EPSILON COMMAND LOG SAVES TIME
    Every change you make in Epsilon's visual editor is recorded in the Command
    Log panel as a ready-to-use TagTool command. Copy these directly into your
    mod.cmds script instead of writing commands manually.

--------------------------------------------------------------------------------
Created with TagTool Epsilon Fork (MtnDewIt) + Epsilon | ElDewrito 0.7.1 | 2026
================================================================================
