User profiles are equivalent to user accounts, allowing users to send and receive save and rom files from the backend file server.

This is designed primarily as a backup, and as a way to share files between devices. All of logged-in functionality is available without an account, as files are saved to your local device.

Users must already have a login and password setup for them by the admin.

Do not attempt to log into the server unless you are the server owner or an approved user, your IP may be banned.

## Add a gba user

First, log into the admin panel as described in the [README](https://github.com/thenick775/gbajs3?tab=readme-ov-file#getting-started).

To add a new gbajs3 user, go to the _gbajs3 Users_ tab, and then click the _New_ button:

<img width="1150" alt="Screenshot 2024-09-22 at 12 17 32 AM" src="https://github.com/user-attachments/assets/dee14744-b555-4d0a-9455-02464d9987f1">

Now, as an admin, you can fill out the details and create users:

<img width="1155" alt="Screenshot 2024-09-22 at 12 22 01 AM" src="https://github.com/user-attachments/assets/e878827d-1694-4fc9-967b-b778b218bd6a">

Once saved the user can log into the emulator frontend.

## Profile Menu Items

The following menu items give the user access to server based features that require an account:

<img width="294" alt="Screenshot 2024-09-22 at 12 28 57 AM" src="https://github.com/user-attachments/assets/d9dd27a2-6481-4ddc-9af6-f1a31226e147">

Here the user can:
- Login using their account credentials
- Logout of their account
- Load save files from the server
- Load rom files from then server
- Send the current save file to the server, overwriting the previous save file of the same name if one exists
- See the current rom file to the sever, overwriting the previous rom file of the same name if one exists
