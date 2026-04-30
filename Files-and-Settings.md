The **Files/Settings** tab in the fighter editor allows you to configure the various files and settings associated with a fighter.

<img width="1185" alt="image" src="https://github.com/user-attachments/assets/c44af3cf-0104-4b7b-aeb1-ae912b689150" />

# Fighter Files
<img width="571" alt="image" src="https://github.com/user-attachments/assets/fd53c45a-9b74-48a9-9512-f8fc213dd59e" />

This section allows you to configure the files associated with your fighter

### Files
- **Pac Files** - PAC files associated with fighter that are not associated with a specific costume. When saved, these files will be included in the fighter folder.
- **File Name** - File name to use for PAC file when saved. Dropdown allows you to select first part of file name, and textbox allows you to fill in what should be appended to the name. The dropdown on the textbox lets you select between valid suffixes supported by the game. 
    - If your build supports tag costumes, you can also enter `$` and type in a tag name. Upon save, the file name will be updated to a format that can be read by the game for tag costumes. If you then use the tag while playing as that fighter in-game, the PAC file should be loaded.
- **Module** - Module to use for the fighter. When saved, this module will be renamed according to the module file name setting and saved to your module folder.
- **Soundbank** - Soundbank to use for fighter. When saved, this will be renamed according to your settings.
    - **Current ID** - ID currently used for fighter's soundbank. On save, fighter pac files will be updated to change all references to this ID to the value in the "New ID" field. This field can only be edited if it is already set to a custom soundbank ID and your fighter has fighter attributes.
    - **New ID** - ID to use for installed soundbank. On save, fighter pac files will be updated to use the new ID. This field can only be edited if it is already set to a custom soundbank ID and your fighter has fighter attributes.
- **Kirby Soundbank** - Soundbank to use for fighter's Kirby hat. When saved, this will be renamed according to your settings.
    - **Current ID** - ID currently used for fighter's Kirby hat soundbank. On save, Kirby hat pac files will be updated to change all references to this ID to the value in the "New ID" field. This field can only be edited if it is already set to a custom soundbank ID and your fighter has fighter attributes.
    - **New ID** -  ID to use for installed soundbank. On save, Kirby hat pac files will be updated to use the new ID. This field can only be edited if it is already set to a custom soundbank ID and your fighter has fighter attributes.
- **Classic Intro** - Classic intro to use for your fighter. When saved, this file will be renamed, as will textures and models inside, based on your fighter's IDs.
- **Ending PAC Files** - Ending PAC files for Classic and All-Star mode. When saved, these files will be renamed, as will textures and models inside, based on your fighter's ending ID.
- **Ending Movie** - The ending movie to use for Classic/All-Star mode for your fighter. On save, this file will be renamed with your fighter's name.

### Music
Both victory and credits themes have the same fields. Victory themes can only be edited if fighter has slot attributes.
- **Theme** - Name to use for theme within tracklist. On save, track will be named this within tracklist.
- **Search Button** - Click this button to select an existing track from your build to use for the fighter.
- **Path** - Path to save theme to within build. On save, file will be renamed and put in the correct folder to match this.
- **File Box** - Select a .brstm file to use for your theme. File will be renamed according to the path field. File will only be installed if a custom ID (above 0xF000) is used.
- **ID** - ID to use for theme. By default, filled in with custom ID (0xF000). If ID is below the custom ID, program will assume you want a vBrawl track, so no song files will be installed. If you use 0xF000 or greater, song files will be installed and the first available custom ID will be used in the event of a conflict.
- **Share tracklist entry?** - When enabled, if the song ID matches any song already present in the tracklist, the fighter's song details will replace the existing tracklist entry instead of generating a new one, allowing multiple fighters to share one tracklist entry.

### Build Patches
[Build patches](https://github.com/squidgy617/BrawlInstaller/wiki/Files#build-patches) can be included with your fighter package. When the fighter is installed, users will be asked which build patches they want to install with it.
- **Build Patch List** - On the left-side of the section is a list of the build patches included in the package. The `+` and `-` buttons can be used to add or remove patches from the list.
- **Name** - The name of the selected build patch. This will be displayed to users installing the fighter package when they are prompted to select which build patches to apply.
- **Description** - The description of the selected build patch. Users installing the fighter will be able to view this description as a tooltip when hovering over the option during installation.

### Alternate Files
![image](https://github.com/user-attachments/assets/8e6c0eb6-128b-4a29-8919-665459214a55)

Expand this field to specify alternate files for your fighter. Mainly used for fighter packages if you want to provide alternate file options when users install your fighter, such as including different moveset files for different types of builds or different soundbanks for different languages. You can add or remove entries with the `+` and `-` buttons. Each entry consists of the following fields:
- **Type** - The type of file. If there are multiple entries of the same type, when the fighter is saved, you will be prompted to select which entry you would like to use for the fighter.
- **Name** - The name to display for this entry when the user is prompted to select one.
- **Description** - The description to display for this entry when the user is prompted to select one.
- **File** - The file to use for this entry. When the fighter is saved and this entry is selected, the file in this box will be used in place of the file normally included with the fighter.

# Fighter Settings
<img width="615" alt="image" src="https://github.com/user-attachments/assets/e6a36e98-ad6d-4275-8ac4-4b19abaf78b9" />

This section allows you to modify various settings for the fighter.

- **Fighter File Name** - Name used for files associated with fighter. Editing this field will automatically update the other name fields to match. This field is only editable if the fighter has fighter attributes.
- **Pac File Name** - Naming pattern to use for PAC files associated with fighter. This field is only editable if the fighter has fighter attributes.
- **Kirby Pac File Name** - Naming pattern to use for Kirby hat PAC files associated with fighter. This field is only editable if the fighter has fighter attributes.
- **Module Name** - Name of module associated with fighter. This field is only editable if the fighter has fighter attributes.
- **Internal Name** - Internal name of fighter. This field is only editable if the fighter has fighter attributes.
- **Display Name** - Display name for fighter in-game. Used on results screen. This field is only editable if the fighter has cosmetic attributes.
- **Current Effect PAC** - Effect PAC currently used by fighter. On save, fighter PAC files will be automatically updated to change all references to this Effect PAC to the value in the "New Effect PAC" field.
- **New Effect PAC** - Effect PAC to use for fighter. On save, fighter PAC files will automatically be updated to use the new Effect.pac, although traces/sword trails can only be updated if you are switching from one custom Effect.pac to another.
- **Current Kirby Effect PAC** - Effect PAC currently used by fighter Kirby hat. On save, Kirby hat PAC files will be automatically updated to change all references to this Effect PAC to the value in the "New Kirby Effect PAC" field.
- **New Kirby Effect PAC** - Effect PAC used by fighter's Kirby hat. On save, Kirby hat PAC files will automatically be updated to use the new Effect.pac, although traces/sword trails can only be updated if you are switching from one custom Effect.pac to another.
- **Kirby Hat Data** - Kirby hat data to use for fighter. This field only does anything if your build uses the Kirby Hat EX system from P+Ex 1.5 and later. You can import an XML file exported from lavaKirbyHatManager V2 for this. On save, this data is saved into the ft_kirby.rel module.
- **Kirby Hat Load Type** - How Kirby hats are loaded for the fighter. Select "None" if fighter does not have a Kirby hat, "Single" if they use the same hat for all costumes, and "PerColor" otherwise. This updates a field in the fighter's fighter config. Can only be edited if fighter has fighter attributes.
- **Throw Release Point** - Throw release point X and Y values for fighter. On save, values are stored in throw release table, if it exists.
- **L-Load ID** - ID of fighter to use as an L-Load for this fighter. If you don't wish to use an L-Load, use the same ID as your fighter. On save, updates the L-Load table, if it exists.
- **SSE Unlock ID** - The door ID to use for unlocking the fighter in SSE mode. Only does anything if build uses Subspace Ex. On save, updates the SSE module to use the specified door ID for your fighter.
- **SSE Subcharacter ID** - The ID to use as a sub-character for this fighter in SSE mode. If you don't wish to use a sub-character, use the same ID as your fighter. On save, updates the SSE module to use the specified sub-character.
- **Disable slippery walk anims** - When checked, disables the sped up walking animations on ice with the code `Slippery Walk Animation Speed Change [DukeItOut]`.
- **Disable slippery run anims** - When checked, disables the sped up running animations on ice with the code `Slippery Run Animation Speed Change [DukeItOut]`.
- **Disable slippery dash speed** - When checked, disables the dash speed alterations on ice with code `Slippery Walk Animation Speed Change [DukeItOut]`.
- **Alternate Slots** - IDs to use for Pokemon Trainer-styled multi-slot characters, where you click different parts of the portrait to select different fighters. Each corner can have a different ID. If you don't want to have alternate characters, keep all of them as 0xFF.

### Attributes
Various attributes that are usually controlled by fighter's ex configs are located here. If the fighter does not have an ex config, attributes will not be loaded, but you can generate them by clicking the "Generate" button. If attributes are generated, they will be saved as a new ex config when the fighter is saved. Alternatively, you can load attributes from ex configs using the "Import Configs" button.

### Custom Physics Modifiers
<img width="329" alt="image" src="https://github.com/user-attachments/assets/f49e821d-8f28-41ed-a098-34d5d1f3e7a7" />

Expand this section to display all custom physics modifiers defined for the fighter. Modifiers are saved to the table defined in the "Physics Data File" setting. The `-` button next to an entry can be used to remove it, while the `+` button at the bottom can be used to add a new entry.
- **IC-Basic** - The IC-Basic to be modified.
- **Action** - The action or subaction in which the IC-Basic should get modified.
- **Value** - The value to change the IC-Basic to.
- **Comment** - Comment to be displayed next to the generated code.

### Victory Camera Modifiers
<img width="349" alt="image" src="https://github.com/user-attachments/assets/0eb40e57-6fcf-4ded-9d52-7dfb81f8f9a1" />

Expand this section to display all victory camera modifiers defined for a fighter. Modifiers are saved to the table defined in the "Victory Camera Data File" setting. The `-` button next to an entry can be used to remove it, while the `+` button at the bottom can be used to add a new entry.
- **Win ID** - The win ID to be modified.
- **Scene ID 1** - The first scene ID to use.
- **Scene ID 2** - The second scene ID to use.
- **Comment** - Comment to be displayed next to the generated code.

### Clone-Specific Settings
This section contains settings that are specific to clones of certain characters, generally pertaining to specific codes that perform specialized fixes for those fighters.

#### Lucario Clone Settings
- **Aura Sphere Bone IDs** - List of bone IDs to use for the code `Lucario Clone Aura Sphere Bone ID Fix`.
- **Use GFX Fix** - Check to use the GFX fix code `Lucario Clone Aura Sphere GFX Fix` for this fighter.
- **EFLS ID** - The EFLS ID to use for the aura sphere GFX. Can only be entered if "Use GFX Fix" is checked. Only use this if your version of the code supports specifying EFLS IDs.
- **Use Kirby Hat GFX Fix** - Check to use the GFX fix code `Kirby Lucario Clone Aura Sphere GFX Fix` for this fighter's Kirby Hat.
- **Kirby EFLS ID** - The EFLS ID to use for the aura sphere GFX for the fighter's Kirby hat. Can only be entered if "Use Kirby Hat GFX Fix" is checked. Only use this if your version of the code supports specifying EFLS IDs.

#### Samus Clone Settings
- **Use GFX Fix** - Check to use the GFX fix code `Samus Clone Charge Shot GFX Fix` for this fighter.
- **Use Kirby Hat GFX Fix** - Check to use the GFX fix code `Kirby Samus Clone Charge Shot GFX Fix` for this fighter's Kirby hat.

#### Jigglypuff Clone Settings
- **Bone ID Fields** - Bone IDs to use for the code `Jigglypuff Clone Rollout Bone Fix`.
- **EFLS ID** - EFLS ID to use for the code `Jigglypuff Clone Rollout Max Charge GFX Fix`.
- **SFX ID Fields** - SFX IDs to use for the code `Jigglypuff Clone Rollout SFX Fix`.

#### Dedede Clone Settings
- **Use Fix** - Check to use the fix code `Dedede Clones Fix` for this fighter.

#### Bowser Clone Settings
- **Fire Breath Bone ID** - Bone ID to use for the code `Bowser Clone Fire Breath Bone Fix`.