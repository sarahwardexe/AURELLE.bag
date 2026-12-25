# AURELLE.bag

An interactive desktop purse for your files and folders, for Windows 11.

![AURELLE.bag](images/aurelle-bag-front.png)

AURELLE.bag sits on your desktop as a small animated purse. Drop files or folders onto it and they are moved into the bag. Click the purse to open it, search what's inside, and take things back out whenever you like.

## Download

Go to the [**Releases**](https://github.com/sarahwardexe/AURELLE.bag/releases/latest) page and download one of these:

| File | What it is |
| --- | --- |
| `AURELLE.bag.msi` | Installer. Adds AURELLE.bag to the Start menu. Recommended. |
| `AURELLE.bag.exe` | The app on its own. Run it directly, no install step. |

Requirements: Windows 11 (64-bit) and graphics that support OpenGL. The download is about 134 MB.

## Important: dropping a file *moves* it

When you drop files onto the purse, the **originals are moved** out of their source folder and into the bag's storage folder. They are not copied. They stay fully accessible in File Explorer, and you can get them back at any time with **Undo last move**, **Move out**, or **Copy out**.

## Features

- **Drag and drop in.** Drag files or folders from File Explorer onto the purse. It opens slightly to show how many items are coming, then a card or stack slides in after the move succeeds.
- **Undo last move.** Returns the most recent batch to its original folders during the current session.
- **Search and retrieve.** Search by name (Ctrl+F), sort by name, modified time or size, then Move out or Copy out. Drag from the list to an Explorer folder to copy files out.
- **Five purse styles.** Noir, Black Croc, Dark Green Croc, Pink Croc, and Beige & Black. Right-click the bag and open **Charms** to choose **Cœur**, **Horse** or **None**. Your selection stays with you across all five styles. Noir has a plain leather flap with no foil stamp.
- **Four sizes.** Extra Large is the default. Choose 2XL, 3XL or 4XL for a bigger purse.
- **Orbit view.** Right-drag to turn the purse, tip it, or roll it. Flick to coast. Press Home to return to the front view.
- **Light and dark.** Follows your Windows theme, or choose champagne glass (light) or smoked glass (dark).
- **Remembers your setup.** Charm, style, size, position, orientation and Always on top are saved.

![Purse styles](images/purse-styles.png)

## Where your files go

Stored files live in the **AURELLE.bag** folder inside your Windows Documents folder. On first launch the app pins that folder to File Explorer Quick Access. Use **Open storage folder** in the right-click menu to jump straight to it.

Settings are stored in `%LOCALAPPDATA%\AURELLE.bag`.

After its first launch, AURELLE.bag starts automatically when you sign in. Turn that off with **Start with Windows** in Settings or the right-click menu.

## Uninstalling

Quit the purse, then uninstall it from **Settings > Apps > Installed apps**. Your stored files, saved preferences and any Quick Access pin are left in place.

## Verify your download

This build is unsigned. Windows may display an unknown publisher warning. Download it from this repository's Releases page and compare its SHA-256 hash with the release notes before opening it. If the hashes differ, discard the download.

## Reporting a problem

Open an [issue](https://github.com/sarahwardexe/AURELLE.bag/issues) and include your Windows version, what you were doing, and what you expected to happen. Please don't attach files from your bag.

## Leather credits

Sarah Ward designed and coded AURELLE.bag. The five handbag styles use the following leather finishes.

| Style | Material | Creator and source | License or origin |
| --- | --- | --- | --- |
| Noir | Original leather finish | Sarah Ward, created with Meshy | Author's own model |
| Black Croc | [Dark Black Croco Leather](https://www.blendkit.com/asset-gallery-detail/d17f907c-d5ce-43e8-ae7a-03bc1b9f8a33/) | antoine f, BlendKit | Royalty-free |
| Dark Green Croc | Deep Green Croco Leather | antoine f, BlendKit | Royalty-free |
| Pink Croc | [Burgundy croc leather](https://www.meshy.ai/textures/leather/burgundy-croc-leather) | Meshy texture library | CC0 |
| Beige & Black | [Beige leather](https://www.meshy.ai/textures/leather/beige-leather) | ambientCG via the Meshy texture library | CC0 |

## Additional Blender material credits

The editable Blender models also use these materials. The credits below refer to the modeling files. The finished app can use different textures and finishes.

| Material | Creator | License in the Blender file |
| --- | --- | --- |
| Dark Green Croco Leather | antoine f | Royalty-free |
| Leather Fabric - Black 70 | James Middleton | Royalty-free |
| Leather | Infeeq | Royalty-free |
| Fine Gold | Nobody | Royalty-free |
| Polished 24k Gold | Abin Suresh | Royalty-free |
| Procedural Silver | Matheus Godoi | Royalty-free |
