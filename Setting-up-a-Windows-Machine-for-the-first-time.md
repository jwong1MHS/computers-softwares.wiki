## Initial Setup

Going through the Windows installation was a little annoying since all I wanted was the barebone OS to run the game. I followed a guide at https://www.ghacks.net/2023/01/26/how-to-bypass-the-microsoft-account-requirement-during-windows-setup/

These are the *optional* steps that you can take:

### Setting up Windows 11 without a Microsoft account

1. Disconnect from the internet. However, this is not enough, as the you’ll get the screen that says “Oops, you’ve lost internet connection” with the only option being Retry

2. Open Command Prompt during setup `Shift+F10` and type `OOBE\BYPASSNRO` . This will give you the additional option to select “I don’t have internet”, skipping the step to put in a Microsoft account

### Setting up Windows 11 with minimal Bloatware

1. Select the Keyboard language as English (World). The installation will throw an error saying that the region was not found, forcing it to not download any regional bloatware.

### Skipping the password security questions
1. Just leave the password field blank

## BIOS Configurations

### XMP/EXPO Enable

Extreme Memory Profiles (XMP) is a technology developed by Intel to overclock your RAM. It allows for higher data transfer rates and improved memory bandwidth, resulting in faster data access and retrieval, and quicker response times for loading files, multitasking, and running applications. There are no downsides to enabling this.

The AMD equivalent to XMP is the Extended Profiles for Overclocking (EXPO) for Ryzen 7000 systems and above.

Consult your motherboard specifications sheet if it is a feature that can be enabled. If given the option to choose between one of two XMP profiles, choose the first profile which is generally more stable.

### Resizable Bar

If your graphics card is an NVIDIA RTX, chances are you probably have Resizable BAR. Consult your motherboard specifications sheet to see how to enable it. You can check if it is on by navigating to the NVIDIA Control Panel and looking at the System Information.

## Windows Optimizations

### Telemetry Disable

Turn off all the options in the Privacy tab in Settings. None of them are needed.

### Turning off Startup Apps

You can turn them off either in Settings > Apps > Startup or in the Startup Apps tab in Task Manager. This will reduce the time taken upon initial startup.

### Turning off Mouse Acceleration

For most aim-related games, I like to turn off Mouse Acceleration and have my mouse movement be linear.

Go to Settings > Bluetooth & devices > Mouse and turn off Enhance Pointer Precision.

### Partitioning

Depending on the size of the OS drive, I may have some games/large files on that drive. When it comes to resetting my pc, rather than deleting all my game files, I have them in a separate partition. For example, in a 1TB drive, I partition 500GB for my Steam games so that I do not have to redownload them when I reset my pc.

Under Disk Management, shrink the partition to how much you want to allocate, and after shrinking create a new volume with that space. I made it an NTFS filesystem, and then assigned it a drive letter.
