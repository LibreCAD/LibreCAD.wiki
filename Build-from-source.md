Both wikis need updating; therefore, it is recommended that you also check:  
http://wiki.librecad.org/index.php/Build_from_source

If you want to become a developer you will also want to read:  
https://github.com/LibreCAD/LibreCAD/wiki/Becoming-a-developer

**Clone the repository**

If you will be making changes to the code:  
https://github.com/LibreCAD/LibreCAD/wiki/Git-and-GitHub

If you will not be making changes to the code:

1. create a folder for repositories
2. open a terminal in this folder
3. `git clone https://github.com/LibreCAD/LibreCAD.git`

When you want to update:

1. open a terminal in repositories folder
2. `git pull -r`

And you can download the LibreCAD source from the official [LibreCAD repository](https://github.com/LibreCAD/LibreCAD).


**Table of Contents**

1. [Debian, Ubuntu and other derivatives](#debian-ubuntu-and-other-derivatives)
2. [openSUSE](#opensuse)
3. [Red Hat and similar distributions](#red-hat-and-similar-distributions)
4. [FreeBSD](#freebsd)
5. [Generic Unix](#generic-unix)
6. [macOS](#macos)
7. [Windows](#windows)

## Debian, Ubuntu and other derivatives

- Install

```bash
apt install g++ gcc make cmake git-core qtchooser libmuparser-dev librsvg2-bin libboost-dev libfreetype6-dev libicu-dev pkg-config libgl-dev libxcb-cursor0 libssl-dev libssl3 imagemagick libfuse2 rsync
```

* Building with Qt5:
- Install

```bash
apt install qtbase5-dev libqt5svg5-dev qttools5-dev qttools5-dev-tools qt5-default
```

You also have to either install the qt5-default package (```apt-get install qt5-default```) or use qtchooser prior to running qmake (e.g., ```qtchooser -qt5```).

* Building with Qt6:
- Install

You need install qt6 packages:

```bash
apt install qmake6 qt6-base-dev qt6-declarative-dev qt6-image-formats-plugin-pdf qt6-pdf-dev linguist-qt6 qt6-svg-dev libqt6svgwidgets6 qt6-l10n-tools qt6-wayland-dev qt6-tools-dev
```

or download and run [on-line](https://download.qt.io/official_releases/online_installers/qt-online-installer-linux-x64-online.run) installer for Qt6.

Then run the following commands in the folder of the LibreCAD source code:

```bash
qmake6 -r
make
```

Work directory with all files is generated at __unix/librecad__

## openSUSE

- `zypper in boost-devel freeglut-devel gcc make`
- `zypper in libqt5-qtbase-devel libqt5-qtbase-common-devel`
- `zypper in libQt5Core5 libQt5Gui5 libQt5PrintSupport5 libQt5Svg5 libQt5Widgets5`
- `zypper in libQt5Core-devel libQt5Gui-devel libQt5PrintSupport-devel libqt5-qtsvg-devel libQt5Widgets-devel`

```
cd path_to_local_repository
qmake-qt5 -r
make
```

If you want to use Qt Creator:
- `zypper in libqt5-creator`
- open librecad.pro 
- accept the default configuration
- go to the 'Projects' side tab
- choose the 'release' or 'debug' configuration, and uncheck 'Shadow build'
- optional: add -j or -j3 to the make arguments to improve build speed
- make sure the 'run configuration' is on src (as opposed to ttf2lff)
- Build -> Run (or the big green triangle at the bottom left) 

You can look at the official openSUSE [librecad.spec file](https://build.opensuse.org/package/view_file/openSUSE:Factory/librecad/librecad.spec?expand=1) for more information.

## Red Hat and similar distributions

Install Qt, Boost and muParser development packages for your respective distribution;
[EPEL](https://fedoraproject.org/wiki/EPEL) and similar repositories may come handy if
your base OS does not include the necessary packages.

As an example, for CentOS 6.4, after adding the EPEL repository,

```bash
yum groupinstall 'Desktop Platform Development' 'Development tools'
```

```bash
yum install qt-devel boost-devel muParser-devel
yum builddep librecad
```

will install the necessary build dependencies.

Building of LibreCAD in Red Hat is similar to the building procedure described in the [Ubuntu](#Users of Ubuntu/Debian and derivatives) section.

## FreeBSD

* Building with Qt version5:
- Install
```
databases/qt5-sql devel/qt5-core devel/qt5-help graphics/qt5-svg math/muparser
net/qt5-network print/qt5-printsupport textproc/clucene-qt5 x11-toolkits/qt5-gui
x11-toolkits/qt5-widgets
```
- Run
```
/usr/local/lib/qt5/bin/qmake QMAKE_CXXFLAGS="-I /usr/local/include" QMAKE_LIBS="-L /usr/local/lib" && make
```

* Building with Qt version 4:
- Install
```
databases/qt4-sql devel/qt4-corelib devel/qt4-help graphics/qt4-svg math/muparser
net/qt4-network textproc/clucene-qt4 x11-toolkits/qt4-gui
```
- Run
```
qmake-qt4 -r && make
```

The executable is generated at __unix/librecad__


## Generic Unix

Install necessary dependecy: Qt, boost, muParser (see [http://wiki.librecad.org](http://wiki.librecad.org/index.php/LibreCAD_Installation_from_Source) for details).

Unzip or checkout a version of LibreCAD into a directory LibreCAD.

```bash
cd LibreCAD
```

```bash
qmake -r librecad.pro
```

```bash
make
```

The executable is generated at __unix/librecad__

## macOS

### Homebrew (with LLVM)

Install the latest versions of `boost` and `qt5` from Homebrew.

```bash
brew install boost qt5
```

Clone the LibreCAD repository and change to its directory.

```bash
git clone https://github.com/LibreCAD/LibreCAD
cd LibreCAD
```

Run `qmake`. Note that during the installation step above (`brew install qt5`), the binaries have not been linked to `/usr/local`, so in order to use `qmake`, you can either

* use the full path (e.g. `/usr/local/Cellar/qt5/5.7.0/bin/qmake`), or
* run `brew link qt5 --force`, which will allow you to simply write `qmake` at the prompt.

```bash
qmake librecad.pro -r -spec macx-clang
```

Now you are ready to build the application.

```bash
make -j4
```

If the previous step did not result in any errors, you should now have an application named `LibreCAD.app` in your build directory. You can run it by typing either

* `open LibreCAD.app`, or
* `LibreCAD.app/Contents/MacOS/LibreCAD`.

### Homebrew (with GCC)

Install Homebrew from [http://brew.sh/](http://brew.sh/).

```bash
gcc --version # you'll need gcc 4.4 or newer. If yours is older:
```

```bash
brew tap homebrew/versions
```

```bash
brew options gcc48
```

```bash
brew install [flags] gcc48
```

```bash
mkdir ~/bin
```

```bash
cd ~/bin
```

```bash
ln -s /usr/local/bin/gcc-4.8 gcc
```

```bash
ln -s /usr/local/bin/g++-4.8 g++
```

```bash
ln -s /usr/local/bin/gcc-ar-4.8 gcc-ar
```

```bash
ln -s /usr/local/bin/gcc-nm-4.8 gcc-nm
```

```bash
ln -s /usr/local/bin/gcc-ranlib-4.8 gcc-ranlib
source ~/.bashrc
gcc --version # make sure it's 4.8, as installed and configured in the previous step. if it's not, ~/bin might not be on your path
```

```bash
brew install boost qt5
```

Unzip or checkout a version of LibreCAD into a directory.
```bash
cd LibreCAD
```

Run the following command: 
```
./scripts/build-osx.sh
```

If the ./qmake directory cannot be found, run this command first: 

```
brew link qt5 --force
```

This creates an executable "LibreCAD.app/Contents/MacOS/LibreCAD" and package "LibreCAD.dmg".


### MacPorts

install MacPorts from [http://www.macports.org/](http://www.macports.org/)

You can install LibreCad using MacPorts by:
`$ sudo port install librecad`

You can build LibreCAD manually by following steps:

Install QT and a new gcc, which should have a version 4.4 or later.

Install a version of Qt and boost, for example
`$ sudo port install gcc46 qt5-creator qt5 boost`

Select the right compiler, as LibreCAD doesn't build with the default llvm-gcc42,
`$ sudo port select --set gcc mp-gcc46`

Unzip or checkout a version of LibreCAD into a directory.

```
cd LibreCAD
./scripts/build-osx.sh

```

This creates an executable "LibreCAD.app/Contents/MacOS/LibreCAD" and package "LibreCAD.dmg".


## Windows

Building steps are also given at our wiki page:

[LibreCAD Installation from Source](http://wiki.librecad.org/index.php/LibreCAD_Installation_from_Source)

A sample build batch file is included as scripts/build-windows.bat. If successful, this building script generates a Windows installer file using [NSIS](http://nsis.sourceforge.net/Main_Page). 

- Download the [MinGW version](http://download.qt.io/official_releases/qt/5.8/5.8.0/qt-opensource-windows-x86-mingw530-5.8.0.exe.mirrorlist) of Qt from http://www.qt.io/download-open-source/

- Download boost, from https://sourceforge.net/projects/boost/files/boost/
- unzip into C:\boost\, for example C:\boost\1_60_0 (in this directory you will find boost root directory, INSTALL, index, Jamroot etc.. etc).

Start Qt Creator and load LibreCAD.pro, from the build menu select "Build All".

### Visual Studio 2013+

* Follow all of the instructions for [building LibreCAD 2.0 on Windows](https://wiki.librecad.org/index.php?title=Build_from_source#Building_LibreCAD_2.0_on_Windows). The steps for "Building LibreCAD in Qt-Creator" may be omitted.
* Install the appropriate [Qt Visual Studio Tools](https://marketplace.visualstudio.com/items?itemName=TheQtCompany.QtVisualStudioTools-19123) plugin for your version of Visual Studio. 
* [RTFM](https://doc.qt.io/qtvstools/qtvstools-managing-projects.html). Set it up. 
* Qt VS Tools > Open Qt Project File > librecad.pro 
* Build

Any future changes needed for the Visual Studio project files, should instead be made in the Qt .pro project files.  If you are planning to contribute, please do not check any of the Visual Studio project files in.  They will contain the personalized settings from your "custom.pro".

### Windows Building from Command Line
__scripts/build-windows.bat__ batch file for automatic building is supplied. Read [Building Windows by command line](http://wiki.librecad.org/index.php/LibreCAD_Installation_from_Source#Building_Windows_by_command_line) for more details.
