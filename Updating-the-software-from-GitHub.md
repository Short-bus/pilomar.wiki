Updating pi-lomar from the GitHub repository

This applies to updating from the _main_ branch and also from other development branches.

* Save the zip file from GitHub onto your RPi.
* Unzip without renaming. You'll get a folder like "_pilomar-main_" or "_pilomar-2024-01-issues_"
* Copy the _circuitpython_ and _src_ folders from the new folder into the existing pilomar folder. Overwrite anything that already exists there.
* Start pilomar as usual.
* You can now delete the .zip file that you downloaded.
* You can now delete the unzipped folder you just generated.

If you want to use any new parameters you will then need to close the program before editing the parameter file. The new parameters are only created on disc as the program closes.