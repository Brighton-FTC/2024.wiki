This guide was made because the FTC official documentation is a confusing mess. 

You should follow the steps in this guide in the order they are written.

## Introduction
* [This link is mostly sufficient for a elementary understanding of the hardware.](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/control_system_intro/The-FTC-Control-System.html)
* However, it does not mention the Driver Hub, which is a replacement for the Driver Station smartphone that comes with all the software installed.
* This team does not use any smartphones, so ignore any documentation related to phones.

### Terminology
* Robot Controller - Control Hub 
* Driver Station - Driver Hub
The Robot Controller and Driver Station can also be a smartphone, hence the different naming, but we are not using smartphones.

### Minor Notes
* The Control Hub takes 18 seconds to turn on, where it will have a constant blue light.
* If you have a Expansion Hub connected to your Hub, it will flash blue occasionally. This is normal.

# Step by Step Process to Setup of Robot:

## Updating Control Hub
1. [Download the REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client/)
2. Turn on the Control Hub
3. Open the REV Hardware Client, and press Update on anything you see (except if it's the Robot Controller app and your repository is forked from the FtcRobotController repository (it should be, but isn't in 2023-2024), in which case [follow this guide](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/android_studio/fork_and_clone_github_repository/Fork-and-Clone-From-GitHub.html) to update.)

## Set up and Update Driver Station
1. Find a USB-A to USB-C cable (the ones we're using in 2023 to 2024 should be orange, but if you can't find this someone's phone charger is likely to be identical)
2. Charge the Driver Hub by connecting the USB-C end into the Driver Hub and the USB-A end into your computer or a charger
3. Turn the Driver Hub on with the power button
4. Swipe from the very top of the screen to down, and hold down the WiFi icon.
5. Connect to school WiFi 
6. Go to Software Manager and press Update All

[Source](https://docs.revrobotics.com/duo-control/driver-hub-gs)

## Pair the Driver Station to the Robot Controller 
* [Use the link](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/configuring_android/Configuring-Your-Android-Devices.html#pairing-the-driver-station-to-the-robot-controller)
* Ignore the content about smartphones.
* Our current Control Hub's password for the 2023 to 2024 season is TeddyBear (in pascal case) (Ask your senior for the WiFi password in later seasons.)
* If you cannot connect to the Control Hub at all and none of the passwords work, reset the Control Hub and use the default password. [Use this link to reset.](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/managing_control_hub/Managing-a-Control-Hub.html#resetting-a-control-hub) 

## Connect your devices to the Robot Controller with wiring 
Be not afraid of wiring - it seems like the hardest part of the process, but is one of the easiest and can be done in under half an hour.

* [Link that contains links to the official FTC documentation for wiring.](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/index.html)

The guide for motors is entirely wrong. 
* No adapter is necessary for FTC REV HD and Core motors. (which we are using in the 2023 to 2024 season, and will use for the foreseeable future)
* Simply plug a 4 pin JST cable and a JST VH cable into the motor and then connect them into the motor ports. 

## Connect two Hubs (If using two Expansion Hubs, or one Control Hub and one Expansion Hub) 

**Connect the two Hubs before you change the address of one of the Hubs!**
* The process is the same for two Expansion Hubs or one Control and one Expansion hub.

[Here is the link for this process on the FTC docs; however, read the above first](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_dual_hubs/configuring-dual-hubs.html)

## Create a Configuration File and Add Devices to it

1. [Create a configuration file](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/getting_started/getting-started.html#getting-the-control-hub-ready)

2. [Add your devices to the Configuration File](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/index.html)

Make sure to standardize the naming of your hardware devices, record the names somewhere, and then refer to them when writing code. 

## Connect Gamepad to Driver Station 
1. Connect the gamepad to driver station with the cable.
2. Press buttons displayed on screen (Options + Cross for first gamepad) (Options + Circle for second gamepad) (Follow instructions on the Driver Hub)
3. The Driver Hub displays if the gamepads are connected.

[Source](https://docs.revrobotics.com/duo-control/driver-hub-gs#connecting-gamepads)

## Installing code into Control Hub
1. Find a USB-A to USB-C cable (the ones we're using in 2023 to 2024 should be orange)
2. Connect the USB-C end into the Control Hub, and the USB-A end into your computer. (Use an adapter if necessary)
3. If done correctly, Android Studio should display "REV Control Hub v1.0" next to the green Run button.
4. Press green Run button
5. Look at the progress bar at the bottom of the screen - it's done when the "Launching on devices" bar disappears, NOT when it says "BUILD SUCCESSFUL".

[Source](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/android_studio/creating_op_modes/Creating-and-Running-an-Op-Mode-%28Android-Studio%29.html#building-and-installing-your-op-mode)

## Run OpMode from Driver Station 
1. Turn on the Driver Station.
2. Open the Robot Controller App.
3. Make sure the correct config file is selected.
4. Select the TeleOp or Autonomous OpMode you want to run.
5. Press the INIT button, and then the Play button.

[Source](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/android_studio/creating_op_modes/Creating-and-Running-an-Op-Mode-%28Android-Studio%29.html#running-your-op-mode)

## Supporting Links
[This link contains links to ALL of the hardware configuration guides in the FTC documentation.](https://ftc-docs.firstinspires.org/en/latest/programming_resources/onbot_java/config/config.html)