# Building the Driver

You'll first need to clone the OpenVR repo here: https://github.com/ValveSoftware/openvr

After, open the fngrs project in Visual Studio. Right click on the `fngrs` project in Visual Studio, click `properties`, then click `C++`. In the `Additional Include Directories`, add the location of the OpenVR repo `\headers` folder

Click on `Linker`. In `Additional Library Dependencies`, add the location of the OpenVR repo `lib\win64` folder.

In `Configuration Properties->Advanced` set `Character Set` to `Use Multi-Byte Character Set`

You should now be able to build the dll required for OpenVR. Press `Ctrl+Shift+B` to build the project.

If all went well, there should be no errors and `1 succeeded` should show in the console window.

Navigate to the `fngrs_driver` directory, `x64/Debug`. You should see a `driver_fngrs.dll` in the files created there. Copy it to `fngrs_driver/fngrs/bin/win64/`, where there should already be a placeholder file. Delete the placeholder file, and paste the built dll there.

Go back to the `fngrs_driver` folder, and copy the `fngrs` folder (where you just came from). Navigate to your Steam directory (typically: `C:\Program Files(x86)\Steam`), then `\steamapps\common\SteamVR\drivers`. Paste the `fngrs` directory here.

You should now be able to start SteamVR like you normally would, and the icons for fngrs should show up to the left side of the SteamVR window.

# Configuration

Configuration options can be found in `settings/default.vrsettings`. For setting the com ports, replace the values found in `right_arduino_port` and `left_arduino_port` with the respective com ports.

The offsets for the controller are currently set to the offsets you would expect to find on an oculus touch controller (with the controller clamp over the grip button), but further adjustment can take place here.