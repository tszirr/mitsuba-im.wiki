# Overview of branches

This repository provides several branches with updates to the upstream mitsuba:

* **master / experimental-*:** the interactive fork with live preview, camera movement, reduced dependencies and simplified programming interfaces

* **v(f)-backport0.5.0-*:** Upstream backported to CMake (original package, not the interactive fork!), with Qt4 and Qt5 variants. These branches exist mainly to facilitate the merging and running of previous work based on old mitsuba versions

* **vanilla, vanilla-future, vanilla-cream:** Pure upstream master (also not the interactive fork!), additional fixes, and extras (like DBOR)

Most branches are continuously checked to compile on stock Ubuntu and VS 2017 (see green checkmarks / AppVeyor badge links). See build logs for the required steps on each respective platform.

## Build Status / Details

**master:** 
[![Build status](https://ci.appveyor.com/api/projects/status/5x9me6a6wtihtojl/branch/master?svg=true&passingText=linux:passing&failingText=linux:failing&pendingText=linux:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-im/branch/master)
[![Build status](https://ci.appveyor.com/api/projects/status/0gvs85hfv3rmv2sm/branch/master?svg=true&passingText=windows:passing&failingText=windows:failing&pendingText=windows:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-im-win/branch/master)

(Immediate-mode fork, CMake, dependencies from source)

**experimental-cream:** 
[![Build status](https://ci.appveyor.com/api/projects/status/5x9me6a6wtihtojl/branch/experimental-cream?svg=true)](https://ci.appveyor.com/project/tszirr/mitsuba-im/branch/experimental-cream)

(+ DBOR framebuffers working with many integrators, MLT or PSSMLT for configurations compatible with responsive interfaces. Currently command line only.)

***

**vf-backport0.5.0-qt5:** 
[![Build status](https://ci.appveyor.com/api/projects/status/l334bpgpxbepw5r4/branch/vf-backport0.5.0-qt5?svg=true&passingText=linux:passing&failingText=linux:failing&pendingText=linux:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports5/branch/vf-backport0.5.0-qt5)
[![Build status](https://ci.appveyor.com/api/projects/status/l334bpgpxbepw5r4/branch/vf-backport0.5.0-qt5?svg=true&passingText=windows:passing&failingText=windows:failing&pendingText=windows:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports5-win/branch/vf-backport0.5.0-qt5)

**v-backport0.5.0-qt5:** 
[![Build status](https://ci.appveyor.com/api/projects/status/l334bpgpxbepw5r4/branch/v-backport0.5.0-qt5?svg=true&passingText=linux:passing&failingText=linux:failing&pendingText=linux:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports5/branch/v-backport0.5.0-qt5)
[![Build status](https://ci.appveyor.com/api/projects/status/l334bpgpxbepw5r4/branch/v-backport0.5.0-qt5?svg=true&passingText=windows:passing&failingText=windows:failing&pendingText=windows:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports5-win/branch/v-backport0.5.0-qt5)

(Upstream w/ and w/o fixes, CMake and SCons)

***

**vanilla-future:** 
[![Build status](https://ci.appveyor.com/api/projects/status/qucloe6x2xnok4x8/branch/vanilla-future?svg=true)](https://ci.appveyor.com/project/tszirr/mitsuba-vanilla/branch/vanilla-future)

(Upstream w/ fixes, SCons. Some of the included fixes are required for compilation on Linux)

**vanilla-cream + _git merge vanilla-fixes_:** 
[![Build status](https://ci.appveyor.com/api/projects/status/qucloe6x2xnok4x8/branch/vanilla-cream?svg=true)](https://ci.appveyor.com/project/tszirr/mitsuba-vanilla/branch/vanilla-cream)

(+ DBOR framebuffers working with many integrators, not MLT or PSSMLT. Command line only.)

***

**vf-backport0.5.0-qt4:** 
[![Build status](https://ci.appveyor.com/api/projects/status/u12powry2w5fnjct/branch/vf-backport0.5.0-qt4?svg=true&passingText=linux:passing&failingText=linux:failing&pendingText=linux:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports/branch/vf-backport0.5.0-qt4)
[![Build status](https://ci.appveyor.com/api/projects/status/u12powry2w5fnjct/branch/vf-backport0.5.0-qt4?svg=true&passingText=windows:passing&failingText=windows:failing&pendingText=windows:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports-win/branch/vf-backport0.5.0-qt4)

**v-backport0.5.0-qt4:** 
[![Build status](https://ci.appveyor.com/api/projects/status/u12powry2w5fnjct/branch/v-backport0.5.0-qt4?svg=true&passingText=linux:passing&failingText=linux:failing&pendingText=linux:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports/branch/v-backport0.5.0-qt4)
[![Build status](https://ci.appveyor.com/api/projects/status/u12powry2w5fnjct/branch/v-backport0.5.0-qt4?svg=true&passingText=windows:passing&failingText=windows:failing&pendingText=windows:pending)](https://ci.appveyor.com/project/tszirr/mitsuba-backports-win/branch/v-backport0.5.0-qt4)

(Upstream w/ and w/o fixes, pinned on Qt4, CMake and SCons)
