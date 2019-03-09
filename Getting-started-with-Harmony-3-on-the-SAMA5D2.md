## Getting started with Harmony 3 on the SAMA5D2

The SAMA5D2's ROM boot loader looks for a second stage boot loader in external
NVM, relocates it to internal SRAM, and executes it.  Harmony uses the
AT91Bootstrap as its second stage boot loader.  The AT91Bootstrap initializes
clocks, PIO, and DDR prior to relocating the application image from NVM to DDR
and starting it.

As of the 3.2 release of Harmony only loading the AT91bootstrap and Harmony
application from an external SD card has been tested.  To boot your Harmony
application for the SD card, first format the card with the FAT file system.
Next, download the AT91Bootstrap binary from
[here](https://github.com/Microchip-MPLAB-Harmony/at91bootstrap/blob/master/boot.bin)
and place the boot.bin on the SD card.

The next step is to download the Harmony 3 framework.  This process can be
automated using the MPLAB Harmony Framework Management Tool.  First clone the
MHC repository found [here](https://github.com/Microchip-MPLAB-Harmony/mhc) and launch
the harmony-downloader.jar `java -jar harmony-downloader.jar`.  The downloader
will clone the Harmony 3 repositories that you select.

Once you've cloned the Harmony 3 framework launch MHC by running:
`java -jar mhc.jar -fw="(path to where you downloaded harmony)" -mode=gui`.  With
the MHC running create a new Harmony project under `File->New Configuration`.

![Project Configuration](./images/a5d2_guide/project_configuration.png)

NOTE: As of the 3.2 release using relative paths in MHC causes issues when
generating code.  Please uncheck the box marked "Convert to Relative Path for
Configuration"

Add the desired plibs, drivers, and system services your application requires
and configure them accordingly, then generate the code.

To compile your project launch IAR Embedded Workbench for ARM.  (Harmony has
been tested with version 8.30.1 of IAR EW.)  Make sure you have IAR
configured to use project connections by going to
`Tools->Options->Project->Enable project connections`.

![Enable Project Connections](./images/a5d2_guide/project_connections.png)

Create a new empty project under the firmware directory created by MHC (e.g. `HarmonyProjects/myApp/firmware/sam_a5d2_xult.IAR/myApp_sam_a5d2_xult.ewp`).

![New Projct](./images/a5d2_guide/new_project.png)

Under the Project menu bar select `Add Project Connection`

![Add Connection](./images/a5d2_guide/add_connection.png)

Browse to the ipcf file MHC generated.

![IPCF Selection](./images/a5d2_guide/ipcf_browse.png)

Since the AT91Bootstrap is looking to load a raw binary, we need to have IAR
convert the ELF it builds into a raw binary.  Right click on the project name
and select options.  Under Output Converter select the `Generate additional
output` box, select Raw binary as the Output format, select the `Override
default` box and type `harmony.bin` in the text field.

![Output Converter](./images/a5d2_guide/output_converter.png)

Now build your application.  Once the application is built copy the harmony.bin
file that was generated to the SD card.  Insert the SD card into the board, apply
power, and your Harmony application should boot and run.

###### Debugging your application:
IAR supports source-level debugging of your application.  First connect the
SAM-ICE JTAG debugger to the JTAG header on the development board.  Go to
`Options->Debugger` and select `J-Link/J-Trace` as the Driver.  If the application
has booted from the SD card, simply load your project in IAR and select
`Project->Attach to Running Target`.  This will allow you to halt the running
program, set breakpoints, view and change memory and registers, etc.
