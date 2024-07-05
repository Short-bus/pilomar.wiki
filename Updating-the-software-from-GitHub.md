Updating pi-lomar from the GitHub repository

This applies to updating from the _main_ branch and also from other development branches.

Backup your current build (3 options).
* You can use scripts/zip-pilomar script to make a .zip file of your current software. Rename or save this somewhere safe.
* If you have disk imaging software you could create an .img backup of your entire SD card.
* Save your current SD card and build an entirely new operating system and fresh installation following the original instructions.

Update your software.
* Go to the GitHub repository and save the zip file from GitHub onto your RPi.
* Unzip without renaming the zip file. You'll get a folder like "_pilomar-main_" or "_pilomar-2024-01-issues_"
* Copy the _circuitpython_ and _src_ folders from the new folder into the existing pilomar folder. Overwrite any files that already exist there.
* Start pilomar as usual.
* You can now delete the .zip file that you downloaded.
* You can now delete the unzipped folder you just generated.

If you want to use any new parameters.
* Run the program and get to the main menu. (This will update your parameter file to the latest version)
* Exit the program to save the new parameter file contents.
* You can now edit the parameter file on disc.
* Restart the program to take your new values into use.

If you want to take new target data files into use.
* Copy the _data_ folder from the new folder into the existing pilomar folder. Overwrite any files that already exist there.

If the version needs additional packages installing.
* You can run the latest build scripts from the _scripts_ folder again.