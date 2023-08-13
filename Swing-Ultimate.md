# Swing Ultimate
### An interface to open and edit swing xml files for Smush modding. Written for Blender 3.x
- PRC to XML converter by BenHall-7 can be found here: https://github.com/BenHall-7/paracobNET/releases
- Param Labels can be found here: https://github.com/ultimate-research/param-labels/blob/master/ParamLabels.csv

*\*Key Points and Troubleshooting at bottom of page\**

# Install
1) [Download the addon from the repository.](https://github.com/Dreamer13sq/DmrBlenderTools/blob/main/DmrBlender_Ult/dmr_swingult.py) Click `Raw` > Right Click Page > Save Page As 
2) In Blender, go to `Edit` > `Preferences` > `Add-ons`
3) Click `Install` on the top right of the Preferences window
4) Navigate to the `dmr_swingult.py` file. Select it and click `Install Add-on`
5) Enable the `Smash Swing Editor` addon  

The panel can be found in the `3D View` > `SwingUlt`, and `Properties` > `Scene`

---

# Swing Edit Panel
![Panel](https://github.com/Dreamer13sq/DmrBlenderTools/blob/main/images/swingult_panel.png)

Use the "Swing Scene" panel to change active swing data or add new.  

Structs can be added, edited, and transferred from other swing data.  

Load data from XML file with the `Load From XML` operator.  

Export to XML file with the `Serialize` operator.  

---

# Scripting
Swing data can be modified using Blender's script editor.  
All data is stored in `Scene.swing_ultimate`.  
Variables take their names from XML format.  
    * The list of collision groups at the end of the XML file is named `groups`

Class information and functions can be found on this page: [(TODO)](https://youtu.be/ynQsDFxTSU4)  

Scripting example:

    import bpy
    
    def SetHairParams():
        scene = bpy.context.scene
        swing_scene = scene.swing_ultimate
        swing_data = swing_scene.GetActiveData()
               
        # Types are {'BONE', 'SPHERE', 'OVAL', 'ELLIPSOID', 'CAPSULE', 'PLANE', 'CONNECTION', 'GROUP'}
        sbone = swing_data.FindStruct('BONE', "s_hair1")
        
        # Check if bone exists before setting values
        if sbone != None:
            # Set params by bone index
            for i, param in enumerate(sbone.params):
                param.minanglez = -10
                param.maxanglez = 10
                param.minangley = -10
                param.maxnangley = 10
                param.goalstrength = 100 / (i+1) # (100, 50, 25, 12.5, ...)
    
    SetHairParams()

---

# Key Points and Troubleshooting  
### Rotation Key (Blender -> Smash)
* X -> Y
* Y -> X
* Z -> Z

### Valid Armature Checklist  
* All swing bones start with the "S_" prefix  
* Swing bone name is a valid string as defined in ParamLabels.csv (See top of page): 
* ALL swing bone chains end with a bone that has a "_null" suffix, and are not reused.
    * Valid Chain: "S_Hair1" -> "S_Hair2" -> "S_Hair3" -> "S_Hair4_null"
    * Invalid (No Null): "S_Hair1" -> "S_Hair2" -> "S_Hair3"
    * Invalid (Labels not in ParamLabels.csv): "S_HairA" -> "S_HairB" -> "S_HairC"
    * Invalid (Same chain used twice): "S_HairL1" -> "S_HairL2_null" and "S_HairL3" -> "S_HairL4_null"
* ~~Roots of swing bones are parented to vanilla bones (not Exo bones)~~
* All bones in skeleton have unique case-insensitive names.

### Troubleshooting
* "colonells"? "colonellm"? What do they correspond to?
    * colonells -> claviclel
    * colonellm -> clavicler
* "There aren't enough labels for the bone chain I want" (Ex: "s_bust1l" exists, but no "s_bust2l", "s_bust3l", so on...)
    * Consider changing to a different label set that has more indices, like "s_vest" or "s_belt".
    * Be sure to update your armature's bone names to match
* "My ovals are gone!"
    * Oval editing is not currently supported. (I need an example of a character with oval shapes in their swing.prc)
* "Game freezes when loading battle"  
    * A swing bone chain is missing a "_null" bone, or
    * A swing bone entry has more param entries than number of bones in chain
* "Battle loads but no swing bones physics are working"  
    * There is an invalid string in your exported file. Use the `Validate` operator to validate strings  
    * If you're using one of the server file transfer methods (ex: sys-ftp), sometimes the game needs to be restarted to see changes.
    * If some bones get "stuck", try deleting connections for that bone. Some work better without connections present.
* "Vertices attached to swing bones stick to base of model!"
    * ~~Swing bone roots cannot be parented to Exo bones. That is, all swing bone roots must be parented to a vanilla bone.~~ (Further testing shows that this is not the case)
* "My bones aren't following my model. They teleport to location on some moves, though."
    * Check that your swing bones do not share the same case-insensitive name.
        * For example, having two bones named "S_hairbl1" and "S_HairBL1" will cause this error.
        * Null bones must also have unique indices, meaning having "S_hairbl2_null" on one chain and "S_hairbl2" somewhere else will cause this error.
    * Check that you do not use the same bone chain in multiple places.
        * For example, using "S_HairBL1", "S_HairBL2_null" in one spot and "S_HairBL3", "S_HairBL4_null" in another will cause this error.
