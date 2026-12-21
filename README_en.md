# Rigify & Motion Toolset (RiM)

![Rigify & Motion Toolset (RiM)](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/main_en.png)

English | [日本語](README.md)

**A Blender add-on that bundles six small tools to help you make animations for game models, mainly with Rigify.**

Rigify is a great rig for animation, but using it with a game engine like Unity means setting up a lot first: rotation modes, locks, Bendy Bones and more.
Run RiM's setup and your Rigify rig is ready for game models with little effort. RiM also includes a few tools that make animating a little easier afterwards.

*I originally made these tools for my own work and am sharing them for free. I can't promise individual support or feature requests, and updates are irregular.*



## What RiM Does

1. **Rigify Setup**: sets up a generated Rigify rig for Unity and other game engines in one click
2. **Rigify Picker**: shows a bone picker with buttons laid out in the shape of a body in the Sidebar (N panel). Non-humanoid rigs and custom bones are supported in a list view
3. **Toolbar Transform**: shows the active bone's transform (location, rotation and scale) below the Toolbar
4. **Select Attributes**: shows only the curves you want to see in the Graph Editor (like Maya's Select Attributes)
5. **Slot Cleaner**: safely deletes unused slots left in an action
6. **Unlocked Transforms**: a keying set that keys only the unlocked transform channels

Each of the six tools can be turned on or off in Preferences.

## Requirements

- Blender 5.0 or later
- Rigify, used by Rigify Setup and Rigify Picker

## Download

- [BOOTH](https://tohawork.booth.pm/items/9421495)
- [Gumroad](https://tohawork.gumroad.com/l/rigify-motion-toolset)


## Installation

1. Drag and drop the zip file onto the Blender window (don't unzip it)
2. Click "OK" in the dialog that appears to install it

You can also find the add-on by searching for "RiM".

### Turning Tools On or Off

Open the Rigify & Motion Toolset entry in Edit > Preferences > Add-ons to turn each of the six tools on or off with its checkbox. No restart needed.

![Tool list in Preferences](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/preferences_en.png)


## Tool Details

### 1. Rigify Setup (3D Viewport > Sidebar > RiM Setup)

![RiM Setup](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/setup_en.png)

Sets up a generated Rigify rig so it's easier to use with Unity and other game engines. Only the checked items are applied when you click "Run Setup".

- **Change Rotation Mode**: changes Rigify's default rotation mode (mostly Quaternion) to XYZ Euler or another mode
- **Lock Transforms by Control Type**: locks location, rotation and scale to suit each type of control
- **Set Bendy Bone Segments to 1**: sets Bendy Bone segments, which can't be exported to FBX, to 1
- **Recommended Rig Settings**: applies easy-to-use settings such as arms in FK, Pole Target on and IK Stretch off

Click the "?" button next to each item for a detailed description.

> **Change the rotation mode before you start animating.**
> Rotation keys made before the change stop working.

Also included:

- **Restore Rigify Locks**: puts the transform locks back to how Rigify generated them
- **Details (bone name patterns)**: adjust which bones get which locks using bone name patterns
- **Rig Settings**: change IK/FK, IK Stretch, Pole Target, FK Isolate and more for both arms or both legs at once
- The RiM Setup tab (Rigify Setup) opens automatically when you generate a rig with Rigify
- Once setup is done, hide the tab with "Close RiM Setup Tab". You can show it again from the Armature tab in the Properties editor. It also reappears when you regenerate the rig

### 2. Rigify Picker (3D Viewport > Sidebar > RiM Picker)

![RiM Picker](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/picker_en.png)
![RiM Picker](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/picker_en.gif)

A bone picker for Rigify rigs. No setup needed: just select the armature and switch to Pose Mode to start using it. You can select and move bones with the picker even when they're hidden.

- **Body**: buttons laid out in the shape of a body (humanoid Rigify rigs)
- **List**: buttons grouped by bone collection (quadrupeds and other non-humanoid rigs, and armatures with custom bones)
- Click a picker button to select only that bone, Ctrl+Click to add or remove, Shift+Click to select a range
- Buttons of selected bones are shown pressed
- IK/FK switch slider, with buttons for the inactive side dimmed
- Buttons to flip the selection, select all bones of the rig, and toggle bone display

### 3. Toolbar Transform (3D Viewport > below the Toolbar)

![Toolbar Transform](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/toolbar_transform_en.png)

Shows the location, rotation and scale of the active bone (or object) below the Toolbar. You can check and edit values and locks while keeping the Sidebar on the RiM Picker tab.

### 4. Select Attributes (Graph Editor > Sidebar > RiM Tools)

![Select Attributes](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/select_attributes_en.png)

Shows only the curves of the checked items (e.g. Rotation Y). It works much like Maya's Select Attributes.

- Check X/Y/Z of Translate, Rotate and Scale, plus Other (custom properties and more)
- "Selected Bones Only" narrows the curves to the selected bones
- Automatically frames all visible curves when you change a check
- "Show All" brings every curve back

### 5. Slot Cleaner (Dope Sheet / NLA > Sidebar > RiM Tools)

![Slot Cleaner](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/slot_cleaner_en.png)

Deletes unused "slots" left in an action.

- Shows each slot's type, number of curves and the data using it
- Slots in use (including those used in the NLA) can't be deleted
- A confirmation dialog appears before deleting, and Ctrl+Z undoes it

### 6. Unlocked Transforms Keying Set (Shift+K in the 3D Viewport)

![Unlocked Transforms](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/unlocked_transforms_en.png)

Keys only the unlocked channels of the selected bones' location, rotation and scale.

1. In Pose Mode, press Shift+K and choose "Unlocked Transforms (Selected)"
2. Then just press I. Only the unlocked channels get keyed

Custom properties, Bendy Bone values and Rigify's internal bones (DEF, MCH, ORG) are never keyed. Setting up locks with Rigify Setup first keeps extra curves from piling up.

## Support

This is a free tool I made for my own work, so I can't promise individual support or feature requests. Updates are irregular.

## License

GPL-3.0-or-later

## Author

tohawork

Website: https://tohawork.com/
