# Beeb-Bot - The Modern Retro Robot

## Overview

Beeb-Bot is a fully open hardware recreation of the 1983 Economatics BBC Buggy robot.  The robot was originally designed as a STEM educational tool to accompany the Acorn BBC Microcomputer that was popular in schools at the time.  Beeb-bot is designed for educational and hobby use; the robot can be printed, assembled and used with all stages providing different educational aspects into the design, construction and use of robotics (as well as programming, mathematics and geometry when using the robot).

The original robot was constructed from Fischertechnik, a building block system similar to lego but better suited for teaching engineering since it is possible to make strong, complex shapes with fewer parts.  The original BBC Buggy was made using a combination of standard hardware (motors, screws, nuts, etc.), standard Fischertechnik aluminium and plastics parts as well as a number of specific Fischertechnik compatible parts that were unique to the robot kit.

The Beeb-Bot design has two construction uses; either the 3D printed parts can be used to create a complete robot or the individual parts can be used as a direct one-to-one replacement in order to repair or complete an original BBC Buggy (as they are still used by organisations and individuals).

To cut down on the required amount of printing it is possible to source original Fischertechnik parts for those pieces still produced (or to source older parts second-hand).  Every part is designed to be as close as possible in function and appearance as the original parts, however there are variations in the design to make the parts more suitable for FFF 3D printing (which brings it's own limitations around shape and form when compared to injection moulded plastic parts).

Beeb-Bot is printed as a kit which must be [assembled](Robot-Assembly-Guide) in order to build the complete robot (an educational task in itself) and [full build instructions](Robot-Assembly-Guide) are provided in this wiki.  Some of the 3D printed parts require individual assembly, this is covered in the [Parts Assembly Guide](Parts-Assembly-Guide).

The original BBC Buggy stepper motors are no longer manufactured (although it is possible to source them second-hand).  Beeb-Bot provides a NEMA 17 compatible mounting bracket design and gears in order to use modern stepper motors interchangeably with the robot.

<img src="assets/images/home/complete_render.png" width="800">

## Status

The Beeb-Bot project is currently beta.  Both the design and the documentation is not yet complete and parts may be wrong and simply not work.

## Software tools

The Beeb-Bot hardware is created using OpenSCAD; an open-source CAD tool that uses a programmatic style interface and all source code for the project is provided under the GPLv3 license.  This allows anyone to freely use the design as well as adding new parts and modifying existing parts.  The OpenSCAD source also provides a 'customizer' interface allowing control of the software and the generation of STL files for printing without the need to modify the source-code directly.

## Documentation

The following documentation is available from the wiki:

- [Parts List](Parts-List) - The available parts including pictures and descriptions
- [Printing Guide](Printing-Guide) - A guide to 3D printing Beeb-Bot using FFF 3D printers
- [Parts Assembly Guide](Parts-Assembly-Guide) - A guide to assembling the printed parts
- [Robot Assembly Guide](Robot-Assembly-Guide) - A guide to constructing the Beeb-Bot
