# Overview of branches

This repository provides several branches with updates to the upstream mitsuba:

* **master / experimental-*:** the interactive fork with live preview, camera movement, reduced dependencies and simplified programming interfaces

* **v(f)-backport0.5.0-*:** Upstream backported to CMake (original package, not the interactive fork!), with Qt4 and Qt5 variants. These branches exist mainly to facilitate the merging and running of previous work based on old mitsuba versions

* **vanilla, vanilla-future, vanilla-cream:** Pure upstream master (also not the interactive fork!), additional fixes, and extras (like DBOR)

Most branches are continuously checked to compile on stock Ubuntu and VS 2017 (see green checkmarks / AppVeyor badge links). See build logs for the required steps on each respective platform.