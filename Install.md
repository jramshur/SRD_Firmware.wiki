# SRD Firmware Installation and Setup

Include some info about how to get started with setting up and editing the SRD Firmware.

## Quick Install/Setup:
1. Install Cypress PSoC Creator 3.0 or higher
2. Download or clone the SRD Firmware repository [https://github.com/jramshur/SRD_Firmware](https://github.com/jramshur/SRD_Firmware)
3. Open the main PSoC Creator workspace file 'SRD_Firmware.cywrk'
4. The primary SRD project is the 'SRD_Main' project

## Sub Projects in the Workspace
1. SRD_Blinky - Simple program to blink the on board LED's
2. SRD_Diagnositcs - program to help diagnose communication with Intan chip
3. SRD Diagnostics_DEV_BOARD - program to help diagnose communication with Intan chip using the PSoC 3 development board.
4. SRD_Main - Main firmware project
5. SRD_Main_DEV_BOARD - Main firmware project, but ported for use on the PSoC 3 development board
6. SRD_Stim_Test - program to test the stimulation output of the SRD