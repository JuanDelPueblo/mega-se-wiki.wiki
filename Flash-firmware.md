A new firmware can have many benefits for your printer, such as:

* Linear advance (Reduces bulging on corners and improves print quality in general)
* Mesh bed leveling (either manually or using a probe like the BLTouch)
* More options in the printer menu (configure e-steps without the need to connect it to a computer)
* Thermal Runaway Protection fully enabled (protects your printer in case of any overheating issues)

There are a couple choices for a new firmware, with two main options to choose from. The firmware for the Mega Zero 2.0 is essentially identical to that of the Mega SE, and will work just fine. The two options are:

* [KAD firmware](https://github.com/kad/Marlin/releases) - Based off Marlin 2.0, this firmware is best used if you decide to upgrade your printer with a leveling probe, filament sensor, or a new board. It is not recommended for printers using the stock board as it lacks linear advance on them, which is a pretty significant downside. You will want to download the file that correspond to the `amz2_` printer, and `melzi` for the stock board.
* [Compiled Marlin 2.0.9.3 firmware](https://drive.google.com/file/d/1W5jNvA9XZyV6Kvuwr6U4H6cSTwl9jKzj/view?usp=sharing) - This version of Marlin 2.0 has been compiled by Srcery#5380 on the Mega SE Discord, and is the recommended version for stock unmodified printers, as it contains manual mesh bed leveling and linear advance. It also adds tells you an estimate of the remaining time for the current print, which is a nice bonus.

The following guide is meant for the stock Melzi board using the compiled Marlin firmware as an example, as different boards will have different flashing methods.

## Requirements

* Anycubic Mega SE printer with the stock board
* A Mini-USB cable (the printer comes with one in the box)
* A computer (while the guide will focus on Windows, it can be done on MacOS and Linux as well)
* The firmware you will be flashing (pick one from above or compile your own)

## Step 1 - Install AVRDUDE

On this guide we will be using the GUI version known as AVRDUDESS, which can be [downloaded here](https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/). If preferred you may use the command line version for any OS, [found here](http://download.savannah.gnu.org/releases/avrdude/), but it has given me trouble on Windows, so your mileage may vary.

## Step 2 - Plug in your printer using the Mini-USB cable

There is no need to install a bootloader to flash the firmware, so do not bother with it.

## Step 3 - Open AVRDUDESS and set the following options from below

* Programmer (-c) = Arduino
* Port (-P) = The COM port your printer is on (check Device Manager if on Windows to find it, should be named CH340)
* Baud rate (-b) = 115200 if on stock or KAD firmware (after flashing the compiled Marlin firmware this changes to 250000)
* MCU (-p) = ATmega1284P
* Flash = The firmware you're flashing

![image](https://user-images.githubusercontent.com/49998039/167159775-2c178524-3120-406e-a338-7c94b285d4e6.png)

## Step 4 - Press the **Program!** button

This will begin the flashing process for your printer, it will take a little while so be patient. You can always restore the stock firmware if you decide to go back, so do not worry if the new firmware ends up not meeting your expectations.

## Final step

Once the flashing process is done, check the printer, as will say that there is a version mismatch and needs to initialize the EEPROM. Allow it to, and you are done! You can now use the printer as normal and configure the newly enabled settings like bed leveling and linear advance.