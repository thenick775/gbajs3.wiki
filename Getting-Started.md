This guide is meant to be a concise starting point describing where essential emulator functionality lives.

## Opening the Menu

<img width="392" height="844" alt="Screenshot 2026-05-25 at 10 25 34 PM" src="https://github.com/user-attachments/assets/85f76c3b-913c-4273-86e6-b69a51efa23c" />

<img width="388" height="847" alt="Screenshot 2026-05-25 at 10 25 43 PM" src="https://github.com/user-attachments/assets/e914dd5c-8c89-461e-8db6-3a8ed927d3bb" />

Use the menu button here or where you position it to open the side menu. If open, click the X icon or the blurred area to close.

## Loading Files

Use this menu item to upload files from your device:

<img width="394" height="846" alt="Screenshot 2026-05-25 at 10 17 06 PM" src="https://github.com/user-attachments/assets/973304e5-8c32-4c46-8faa-ae16c64e06d5" />

<img width="391" height="842" alt="Screenshot 2026-05-25 at 10 30 18 PM" src="https://github.com/user-attachments/assets/b706d918-0fe0-446b-a3cd-ee39ecb2e580" />

- You can upload multiple save, save state, cheat, patch, and rom files at once from your device.
   - save, cheat, and patch files must be named the same as your rom file
   - zipped rom files are also accepted by the core


- Files can be loaded from urls as well, such as this [rom file](https://raw.githubusercontent.com/vbaemulator/GBA-Roms/main/Pokemon%20-%20Ruby%20Version%20(USA%2C%20Europe)%20(Rev%202).zip)

<img width="390" height="844" alt="Screenshot 2026-05-25 at 10 32 45 PM" src="https://github.com/user-attachments/assets/3785a484-05d3-45c6-9882-dba2c7aa684c" />

- When you load a rom file, the selected game will boot and you are ready to play!

Use this menu item to load rom files that have already been uploaded to your file system:

<img width="390" height="844" alt="Screenshot 2026-05-25 at 11 12 42 PM" src="https://github.com/user-attachments/assets/d7398435-6347-4134-94f8-761a455d4b97" />

## In Game Actions

After you load a rom file and your game has booted, the following menu items will become available:

<img width="390" height="843" alt="Screenshot 2026-05-25 at 11 13 56 PM" src="https://github.com/user-attachments/assets/66c48008-fbee-4fd0-a57d-f881e742de88" />

Here you can:
- Save screenshots to your local file system
- Enter full screen mode on desktop
- Download the current save file
- Quick reload the last used rom file
- Create and manage save states in your local file system
- Manage in game cheats saved to your local file system

## Saving the file system

As you play and save your game, create save states, add cheats, add new roms etc. you will want to periodically save the files in your virtual file system to your device.

All files are stored in IndexedDB (browser storage), which will save if:
- you explicitly save the file system using the button shown below
- you save in game (automatic if the file system setting is enabled, ON by default)
- you create/edit/delete a file (automatic if the file system setting is enabled, ON by default)

When your files are saved to your device, and you close and reopen the emulator, your files will be there right where you left off!

This feature removes the need to download and re-upload files manually 😎 

Use the menu item shown below to save your file system:

<img width="388" height="844" alt="Screenshot 2026-05-25 at 11 16 35 PM" src="https://github.com/user-attachments/assets/13004eb6-5119-45b3-a462-1973fb5e5e31" />

<img width="389" height="845" alt="Screenshot 2026-05-25 at 11 16 26 PM" src="https://github.com/user-attachments/assets/7c3ed6c4-f5b4-4061-a091-ed1fd46de471" />

In this menu item you will find:
- A tree view of your virtual emulator file system
   - Download files from the file system using the cloud download button
   - Delete files from the file system using the trash can button
- Optional settings for the file system behavior
- A button to save your file system to your device

## Control Panel

The control panel provides basic emulator controls, as well as some extended functionality:

<img width="389" height="840" alt="Screenshot 2026-05-25 at 11 27 57 PM" src="https://github.com/user-attachments/assets/fa31299e-c0ba-491d-adce-5ec9b6bdc5ee" />

From left to right, top to bottom:
- Pause/resume emulator
- Quit Game
- Move controls, control panel, menu button, and screen
- Resize control panel and screen
- Rewind Game
- Change emulator volume
- Change emulator fast forward speed

## Virtual Controls

The buttons highlighted below are the classic Game Boy Advance controls:

<img width="296" alt="Virtual controls (classic GBA)" src="https://github.com/user-attachments/assets/15ee53e5-8ade-4927-a5e7-b865f7130ca1">

From left to right, top to bottom:
- Left shoulder button
- Right shoulder button
- O-pad (a fancy D-pad)
- B button
- A Button
- Select
- Start

The O-Pad supports dragging to change directions.

## Additional Virtual controls

These additional controls provide extra functionality:

<img width="296" alt="Additional virtual controls" src="https://github.com/user-attachments/assets/f79fc52b-d542-4900-b592-6b798b9e6c12">


From left to right, top to bottom:
- Quick reload the last used rom file
- Upload save to the server (for logged in users only)
- Save state
- Load save state
