# Awesome 3D Printing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome 3D printing software, tools and resources.

Slicers, firmware, printer control, CAD, mesh tools, model libraries and guides for FDM and resin printing.

Entries marked *by the list maintainer* are free tools made by [AVDEB](https://avdeb.com), who maintains this list. Everything else is independent.

## Contents

- [Slicers](#slicers)
- [Firmware](#firmware)
- [Printer Control and Monitoring](#printer-control-and-monitoring)
- [CAD and Modeling](#cad-and-modeling)
- [Mesh Viewing and Repair](#mesh-viewing-and-repair)
- [Online Generators](#online-generators)
- [Model Repositories](#model-repositories)
- [Open-Source Hardware](#open-source-hardware)
- [Calibration and Guides](#calibration-and-guides)
- [Communities](#communities)
- [Related Lists](#related-lists)

## Slicers

*Turn 3D models into G-code.*

- [Bambu Studio](https://github.com/bambulab/BambuStudio) - Open-source slicer for Bambu Lab printers, based on PrusaSlicer.
- [Cura](https://github.com/Ultimaker/Cura) - UltiMaker's open-source slicer with a large plugin marketplace.
- [Kiri:Moto](https://grid.space/kiri/) - Browser-based slicer for FDM, SLA, CNC and laser.
- [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) - Community slicer with built-in calibration tests and profiles for many printers.
- [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) - Feature-rich open-source slicer from Prusa Research with broad printer support.
- [Slic3r](https://github.com/slic3r/Slic3r) - The original open-source G-code generator many modern slicers are based on.
- [SuperSlicer](https://github.com/supermerill/SuperSlicer) - PrusaSlicer fork with extra settings and calibration tools.

## Firmware

- [ESP3D](https://github.com/luc-github/ESP3D) - Firmware for ESP8266/ESP32 used with 3D printers.
- [kiauh](https://github.com/dw-0/kiauh) - Helper for installing and updating Klipper firmware.
- [Klipper](https://github.com/Klipper3d/klipper) - Firmware that offloads motion planning to a host computer for faster, smoother printing.
- [Marlin](https://github.com/MarlinFirmware/Marlin) - The most widely used firmware for RepRap-style 3D printers.
- [Prusa Firmware](https://github.com/prusa3d/Prusa-Firmware) - Firmware for Prusa i3 MK3-series printers.
- [RepRapFirmware](https://github.com/Duet3D/RepRapFirmware) - Firmware for Duet electronics with a web interface and G-code macros.

## Printer Control and Monitoring

- [bambuddy](https://github.com/maziggy/bambuddy) - Self-hosted command center for managing Bambu Lab printers.
- [Fluidd](https://github.com/fluidd-core/fluidd) - Responsive web interface for Klipper.
- [KlipperScreen](https://github.com/KlipperScreen/KlipperScreen) - Touchscreen interface for Klipper.
- [Mainsail](https://github.com/mainsail-crew/mainsail) - Lightweight web interface for Klipper.
- [Moonraker](https://github.com/Arksine/moonraker) - API web server that connects Klipper to front ends and integrations.
- [Obico](https://github.com/TheSpaghettiDetective/obico-server) - Self-hostable AI print failure detection and remote access for OctoPrint and Klipper.
- [OctoPrint](https://github.com/OctoPrint/OctoPrint) - Web interface to control and monitor a printer, with hundreds of plugins.
- [Spoolman](https://github.com/Donkie/Spoolman) - Self-hosted filament spool inventory that integrates with Klipper and OctoPrint.

## CAD and Modeling

- [Blender](https://www.blender.org) - Open-source 3D creation suite, good for sculpted and organic models.
- [BOSL2](https://github.com/BelfrySCAD/BOSL2) - Library of shapes, threads and attachments for OpenSCAD.
- [build123d](https://github.com/gumyr/build123d) - Python CAD framework built on the OpenCascade kernel.
- [CADAM](https://github.com/Adam-CAD/CADAM) - Open source text-to-CAD web application for creating CAD models.
- [CadQuery](https://github.com/CadQuery/cadquery) - Python library for building parametric CAD models.
- [dune3d](https://github.com/dune3d/dune3d) - 3D CAD application for modeling and design.
- [dust3d](https://github.com/huxingyi/dust3d) - Cross-platform software for creating low poly 3D models.
- [FreeCAD](https://www.freecad.org) - Open-source parametric 3D CAD modeler.
- [OpenSCAD](https://openscad.org) - Script-based solid CAD modeler for parametric parts.
- [SolveSpace](https://solvespace.com) - Lightweight parametric 2D and 3D CAD.
- [Tinkercad](https://www.tinkercad.com) - Free browser-based beginner CAD from Autodesk.

## Mesh Viewing and Repair

- [ADMesh](https://github.com/admesh/admesh) - Command-line tool and library for processing and repairing STL files.
- [F3D](https://github.com/f3d-app/f3d) - Fast, minimalist 3D viewer for STL, 3MF, OBJ and more.
- [MeshLab](https://www.meshlab.net) - Open-source system for processing and editing triangle meshes.
- [sdf](https://github.com/fogleman/sdf) - Simple SDF mesh generation tool in Python.
- [STL Repair Tool](https://avdeb.com/tools/stl-repair/) - Fills holes and fixes non-manifold edges and flipped normals to return a watertight STL. Free, *by the list maintainer*.
- [STL Viewer](https://avdeb.com/tools/stl-viewer/) - Preview STL, 3MF or OBJ files in the browser with measurements; files are not uploaded. Free, *by the list maintainer*.

## Online Generators

*Make printable models in the browser without CAD.*

- [3D Text Generator](https://avdeb.com/tools/text-to-stl/) - Make name plates, desk wedges or loose 3D letters from up to three lines of text. Free, *by the list maintainer*.
- [Cookie Cutter Generator](https://avdeb.com/tools/cookie-cutter-generator/) - Build a cookie cutter STL from an image or text. Free, *by the list maintainer*.
- [Image to STL Converter](https://avdeb.com/tools/image-to-stl/) - Turn a logo or drawing into a raised 3D model on a base plate. Free, *by the list maintainer*.
- [Lithophane Maker](https://avdeb.com/tools/lithophane-maker/) - Convert a photo into a lithophane STL. Free, *by the list maintainer*.

## Model Repositories

- [Cults](https://cults3d.com) - Marketplace for free and paid printable models.
- [MakerWorld](https://makerworld.com) - Bambu Lab's model library with ready-to-print profiles.
- [manyfold](https://github.com/manyfold3d/manyfold) - Self-hosted digital asset manager for 3D print files.
- [NIH 3D](https://3d.nih.gov) - Free scientific and medical models from the US National Institutes of Health.
- [Printables](https://www.printables.com) - Prusa's model library with remixes, contests and rewards.
- [Smithsonian 3D](https://3d.si.edu) - Scanned museum objects you can download and print.
- [Thangs](https://thangs.com) - Model search engine with geometric search across repositories.
- [Thingiverse](https://www.thingiverse.com) - One of the oldest and largest free model libraries.

## Open-Source Hardware

- [Enraged Rabbit Carrot Feeder](https://github.com/Carrot-collective/ERCF_v2) - Open-source multi-material unit for Klipper printers.
- [Voron Design](https://vorondesign.com) - Open-source, high-speed CoreXY printers you build yourself.

## Calibration and Guides

- [Ellis' Print Tuning Guide](https://ellis3dp.com/Print-Tuning-Guide/) - Detailed guide to tuning and calibrating FDM printers.
- [RepRap Wiki](https://reprap.org/wiki/RepRap) - Home of open-source 3D printing, with documentation on hardware and firmware.
- [Simplify3D Print Quality Guide](https://www.simplify3d.com/resources/print-quality-troubleshooting/) - Picture-based troubleshooting of common print problems.
- [Teaching Tech Calibration](https://teachingtechyt.github.io/calibration.html) - Interactive generator for calibration G-code.

## Communities

- [r/3Dprinting](https://www.reddit.com/r/3Dprinting/) - Large community for questions, troubleshooting and show-and-tell.
- [r/FixMyPrint](https://www.reddit.com/r/FixMyPrint/) - Get help diagnosing failed or ugly prints.

## Related Lists

- [awesome-3d-printing](https://github.com/ad-si/awesome-3d-printing) - Another curated list of 3D printing resources.
- [awesome-maker](https://github.com/digitalhackerspace/awesome-maker) - Curated list of maker resources.

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.
