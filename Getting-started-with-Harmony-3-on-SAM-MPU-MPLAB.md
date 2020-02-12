## Getting started with MPLAB® Harmony 3 on Microchip SAM MPU's

The SAM MPU's, like the SAMA5D2 and SAM9X60, have a ROM based boot loader that
looks for a second stage boot loader in external NVM, relocates it to internal
SRAM, and executes it. Harmony uses the AT91Bootstrap as its second stage boot
loader. The AT91Bootstrap initializes clocks, PIO, and DDR prior to relocating
the application image from NVM to DDR and starting it.

To make development easier, rather than loading the AT91Bootstrap and Harmony
images into NVM, we can use MPLAB X to load both the bootloader and application
via the debug interface (e.g. JTAG/JLINK).  The github page for the
[bootloader](https://github.com/linux4sam/at91bootstrap) has instructions on how
to configure and build on both Windows and Linux platforms.  For now, we'll just 
focus on only the configuration changes needed to build an image for use with MPLAB X.
Some of our existing boards already have a defconfig for use with MPLAB X.  Look
for a defconfig with the name bkptnone in it, e.g, sama5d2\_xplained\_bkptnone\_defconfig.
You can then simply run:
>`make sama5d2_xplained_bkptnone_defconfig`

If your board doesn't already have a defconfig, not to worry, we can easily
create one.  To start, pick the defconfig for your board that runs out of some
NVM, like an SD card, e.g. sama5d2\_xplainedsd\_uboot\_defconfig.  Run:

```
make sama5d2_xplainedsd_uboot_defconfig
make menuconfig
```

Select "Image Loading Strategy"
Select "Do not load any image after bootstrap run"

![Boot Config](./images/a5d2_guide/no_load.png)

Select "Build image for use with debuggers"

![Debuggers Config](./images/a5d2_guide/debuggers.png)

Save the configuration and exit kconfig.  Compile the bootloader.  You'll need
the boot.bin file created as part of the build process.

Prebuilt binaries are also available in this repository.
* SAMA5D2
    * [SAMA5D2 XULT HARMONY](./binaries/sama5d2/xplained/sdcard/boot.bin)
    * [SAMA5D2 XULT MPLAB](./binaries/sama5d2/xplained/mplab/boot.bin)
* SAM9X60
    * [SAM9X60 EK HARMONY](./binaries/sam9x60/ek/sdcard/boot.bin)
    * [SAM9X60 EK MPLAB](./binaries/sam9x60/ek/mplab/boot.bin)

Next we need to tell MPLAB X how to use the boot.bin image we just created or
downloaded.  We do this by creating a python script named autoload.py in the
root folder of the MPLAB X project.  For example, if we want to run the pit
led\_toggle\_interrupt project we would create the autoload.py file in

>`.../csp/apps/pit/led_toggle_interrupt/firmware/sam_a5d2_xult_xc32.X`

The contents of a typical autoload.py are shown below.

```
global g_mpu_config

g_mpu_config = {'type':'application',

    'entry_addr':0x26f00000,

    'bootstrap_entry_addr':0x200000,

    'bootstrap_bin_path':'./boot.bin'}

def on_pre_program():

    pass
```
Note that for the SAM9X60 the entry\_addr is 0x23f00000 and the
bootstrap\_entry\_addr is 0x300000.
Now copy the boot.bin file from the AT91Bootstrap build done previously to the
same directory where the autoload.py script is.

Now that the autoload.py and bootstrap are in place, we can use MPLAB X to
download and debug our Harmony application.  Start by loading the project in
MPLAB X. Right click on the project name and select "Properties".

![properties](./images/a5d2_guide/properties.png)

Select the correct HW debugging tool and Compiler.  In this example the SAM-ICE
and XC-32 v2.30 are used.  Simply hit the debug image button

![debug image](./images/a5d2_guide/debug_image.png) 

The IDE will connect to the hardware, load the bootloader, wait for it to enter
debug mode, then load the Harmony application into DDR and execute it.  You can
set breakpoints, examine variables, and debug the hardware as you normally
would.
