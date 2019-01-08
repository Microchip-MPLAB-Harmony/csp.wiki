This document describes how to install, configure, and use the MPLAB® Harmony Configurator (MHC) software tool before developing an embedded application designed with PIC® and SAM® microcontrollers.
# Recommended Reading
This user's guide provides references to MHC operation only. The following Microchip documents are available and recommended as supplemental reference resources, which are available for download from the Microchip web site: http://www.microchip.com.

* MPLAB® Harmony Configurator Release Notes
* MPLAB® X IDE User’s Guide

# Introduction
The MPLAB® Harmony is a software framework consisting of compatible and interoperable libraries that include Peripherals, Drivers, Middleware, System Services, and Third-Party Libraries. The MPLAB® Harmony Configurator (MHC) is a GUI-based tool that provides an easy way to enable and configure various MPLAB® Harmony library components. The MHC is a plug-in to the MPLAB® X IDE and is included as part of the MPLAB® Harmony Software Framework installation. The MHC provides a GUI to:

* Enable and configure MPLAB® Harmony libraries
* Configure the system clock
* Assign pins to peripherals and configure various options available on the I/O pins
* Design a UI for displays using the Graphics Composer Suite
* Configure a new display using the Display Manager, and many more functionalities

The generated PLIBs or Drivers can be used in any Microchip PIC® and SAM® device application program. MHC requires a MPLAB®X IDE project to be created, or an existing project opened, before launching the MHC plugin. This is necessary as the MHC needs to know the device used in the project, to have access to device-specific information like registers, bits and configurations, and to set up the MHC GUI.

The MHC generates source and header files based on selections made in the GUI. The generated files are added to the active project of MPLAB® X IDE.

# Installation
The MPLAB® Harmony Configurator can be installed in two ways: via the Microchip Plugins Update Center, or from the Microchip website. The following chapters describe these procedures and the MHC plugin update process.

## Installing MPLAB® Harmony Configurator from the Microchip Plugins Update Center
By default, MHC is not installed with MPLAB® X IDE, hence users need to download and install it separately. Follow these steps to download MHC through Microchip Plugins Update Center:

1. In the MPLAB® X IDE, go to Tools → Plugins.
2. In the Plugins window, click Available Plugins.


