Welcome to the build guide for the launcher. It is recommended to read through the [Launcher Operation](https://github.com/harrislab-brown/particle_launcher/wiki/Launcher-Operation) page prior to building the launcher to get a sense of how it works and what all the components are for. If you are curious about the design of the launcher, the [Thesis](https://github.com/harrislab-brown/particle_launcher/tree/main/Thesis) directory contains a document and a presentation which elucidate the design process.

# Requirements
Some tools, skills, and materials are necessary for building this launcher.

## Required Skills
This build guide assumes some familiarity with 3D printing, computer-aided design (CAD), rotary tools (Dremel), laser cutter operation, and heat set inserts. If you are not familiar with any one or more of these, some learning on YouTube and Google may be necessary.

## Required Tools
1. FDM 3D Printer. The slicer files in the repo and the clearances in the CAD are for the Bambu Lab X1-Carbon printer, but any printer capable of producing similar quality prints should suffice.
2. Handheld electric drill. Battery-powered drills with a flat surface that the drill can stand upright on are preferable.
3. Sandpaper. 240-320 grit or similar.
4. Superglue.
5. Soldering iron or heat-set insert iron.
6. Appropriate screwdrivers for your M2.5 and M3 screws.



## Required Materials
link the BOM from the thesis here.


# 3D Printing
The majority of the launcher components are 3D printed. The components were originally designed to be printed on a Bambu Lab X1-Carbon MEX/FDM printer. The components can of course be printed on a different FDM printer (or perhaps even resin/SLS/MJF/etc.), but some modifications to the CAD files may be necessary to ensure that all the fits and clearances are correct.

## CAD Preparation
If printing a launcher for one of the sphere sizes for which files already exist in this repository, and if using a Bambu Lab X1-Carbon MEX/FDM printer, no modification to the CAD files should be necessary. However, if you are using a different printer, printing a different launcher, or if you already tried printing and some parts did not fit, you may need to make some changes. This section will walk you through how to modify the requisite dimensions in the CAD files.

### Hole Size Tester
The first step is to print the hole size testing jig(s). The stl files for these jigs are found in the [Tooling](https://github.com/harrislab-brown/particle_launcher/tree/main/Launcher%20CAD%20%26%20Fabrication%20Files/Tooling) directory in the repo. There is one [for checking bore sizes to acommodate the various pieces of hypodermic tubing](https://github.com/harrislab-brown/particle_launcher/blob/main/Launcher%20CAD%20%26%20Fabrication%20Files/Tooling/PL%20Hypodermic%20Needle%20Hole%20Sizer.stl), and one [for checking the bore size for the compliant retainer](https://github.com/harrislab-brown/particle_launcher/blob/main/Launcher%20CAD%20%26%20Fabrication%20Files/Tooling/PL%20Flex%20Tube%20Hole%20Sizer.stl). 

Print one or both of these as necessary. If printing the jig for hypodermic tubing, make sure to print it in two orientations, with the holes both parallel and perpendicular to the layer lines, as shown in the slicer screenshot in the figure below.


## slicer setup, print settings
## post processing

# Hypodermic Tubing

# Final Assembly