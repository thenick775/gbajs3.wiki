This guide is meant to be a concise starting point describing where essential emulator functionality lives.

## Tours

Each feature listed here, and many more, have an associated product tour.

Use the _About_ modal to re-trigger product tours at any time!

Click the red beacons shown below to get further information on each feature:

<img width="296" alt="Screenshot 2024-09-20 at 7 53 25 PM" src="https://github.com/user-attachments/assets/05027dfc-1caa-4076-bffa-f66ae522030d">

## Loading Files

Use these three menu items to upload files from your device:

<img width="296" alt="Screenshot 2024-09-20 at 7 39 41 PM" src="https://github.com/user-attachments/assets/a78bd989-e496-4c0a-8d00-8a4f9ffd88cf">

- You can upload multiple save and cheat files at once from your device.

- You can load one rom file at a time, either from your device or from a url such as this [one](https://raw.githubusercontent.com/vbaemulator/GBA-Roms/main/Pokemon%20-%20Ruby%20Version%20(USA%2C%20Europe)%20(Rev%202).zip).

- When you load a rom file, the game will boot and you are ready to play!

Use this menu item to load rom files that have already been uploaded to your file system:

<img width="297" alt="Screenshot 2024-09-20 at 7 46 10 PM" src="https://github.com/user-attachments/assets/25641439-92e9-426c-9ab9-4e425214fc10">


## In Game Actions

After you load a rom file and your game has booted, the following menu items will become available:

<img width="293" alt="Screenshot 2024-09-20 at 8 43 48 PM" src="https://github.com/user-attachments/assets/c34f08e9-ea75-48d0-a74e-d3282363fe4f">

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
- you explicitly save the file system
- you save in game (will automatically save just the save file)
- save all files when you save in game (automatic if the file system setting is enabled, it is ON by default)

When your files are saved to your device, and you close and reopen the emulator, your files will be there right where you left off!

This feature removes the need to download and re-upload files manually 😎 

Use the menu item shown below to save your file system:

<img width="293" alt="Screenshot 2024-09-21 at 12 05 55 AM" src="https://github.com/user-attachments/assets/d92cb91f-851b-4b18-8f8a-f8389d88de28">

In this menu item you will find:
- A tree view of your virtual emulator file system
   - Download files from the file system using the cloud download button
   - Delete files from the file system using the trash can button
- Optional settings for the file system behavior
- A button to save your file system to your device

## Control Panel

The control panel provides basic emulator controls, as well as some extended functionality:

<img width="294" alt="Screenshot 2024-09-21 at 1 49 36 AM 1" src="https://github.com/user-attachments/assets/c6748d3a-63a2-4322-ae18-ce76a7f6ddc2">

From left to right, top to bottom:
- Pause/resume emulator
- Quit Game
- Move controls, control panel, and screen
- Resize control panel and screen
- Change emulator volume
- Change emulator fast forward speed

## Virtual Controls

The buttons below are the classic Game Boy Advance controls:

<img width="295" alt="Screenshot 2024-09-20 at 11 52 54 PM" src="https://github.com/user-attachments/assets/b26cbd24-b966-4bb4-a93f-f7afce07a228">

From left to right, top to bottom:
- Left shoulder button
- Right shoulder button
- O-pad (a fancy D-pad)
- B button
- A Button
- Start
- Select

The O-Pad supports dragging to change directions.

## Additional Virtual controls

These additional controls provide extra functionality:

<img width="295" alt="Screenshot 2024-09-21 at 11 44 41 AM" src="https://github.com/user-attachments/assets/262eba91-b30d-45df-955b-b7f386f0e5ef">

From left to right, top to bottom:
- Quick reload the last used rom file
- Upload save to the server (for logged in users only)
- Save state
- Load save state
