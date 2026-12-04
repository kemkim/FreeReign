# Free Reign

Free Reign is an early 3D city-building simulation project. This repository is a source-code preservation and migration of the historical **FreeReign 0.2.1** source package.

## Project status

This is an old, incomplete development snapshot, not a modern, ready-to-play Windows release. The original README describes terrain editing, residential/commercial/industrial zoning, roads, power lines, basic housing and micro-simulators. It also documents known rendering and tile-selection bugs.

The original `NEWS` file lists version 0.2.0 as its latest dated release, while the supplied archive is named 0.2.1. That historical version information has intentionally not been rewritten.

## Source tree

- `src/` — C++ source and headers
- `src/graphics/` — original TGA graphics
- `src/models/` — original 3D model data
- `AUTHORS` — original author and contributor credits
- `COPYING` — GNU General Public License text supplied with the source
- `ChangeLog`, `NEWS`, `FAQ`, `HACKING`, `PLANS` — original project history and developer notes
- `INSTALL`, `configure`, `Makefile.in`, `autogen.sh` — original build-system files

## Build requirements

The historical build configuration expects a Unix-like development environment with a C++ compiler, GNU make, X11, OpenGL, GLU and GLUT/freeglut development headers and libraries. The original build files are from an older toolchain era and may need changes before they work on a current operating system.

The original `INSTALL` file describes the traditional `./configure`, `make` and optional `make install` workflow. The original README says the game should be run from its source directory rather than installed.

No claim is made that this snapshot currently builds on modern Windows or Linux. A successful build has not yet been verified as part of this migration.

## Historical controls and gameplay notes

See the original `README` for the documented controls and gameplay notes, and `HACKING` for descriptions of the source files.

## Preservation notes

This migration keeps the original source, assets, documentation, build scripts and supplied license text. Only CVS administrative metadata and profiling-output artifacts have been removed. No gameplay code has intentionally been changed.

## License

The archive includes `COPYING` with the GNU General Public License, version 2. Several source headers explicitly refer to GPL version 2 or (at your option) any later version. Retain the original copyright notices and license files when redistributing or modifying the project. The archive also contains third-party console code with its own copyright notice; review individual file notices before making a new release.
