LibreCAD is written in C++11 and is mostly using  
the Qt 4 framework with a bit of Qt 5.  
Hopefully we will be dropping Qt 4 by the end of the year (2016);  
so that we can take advantage of Qt 5 features and C++14.  

### Git... the source

- https://github.com/LibreCAD/LibreCAD/wiki/Git-and-GitHub

### Requirements

Other than Qt the only requirement is [boost](http://www.boost.org/);  
although you need freetype for the tff2lff command line tool.

**Windows Specific**  
On Windows you will need to add the boost path to librecad/src/custom.pro (or .pri):  
```
BOOST_DIR = C:/boost/boost_1_60_0/
BOOST_LIBDIR = C:/boost/boost_1_60_0/
```

**OS X Specific**  
On OS X you also need to download [XCode][1] to build with Qt Creator / Clang.  
After installing you need to accept the license by opening the OS X terminal and inputing:

[1]:https://developer.apple.com/xcode/download/

```
$ sudo xcode-select -switch /Applications/Xcode-beta.app/Contents/Developer
$ sudo xcodebuild -license
```

Remove `-beta` if you are not using a beta version.

You can suppress the 50k compiler warnings by adding   
`QMAKE_CXXFLAGS_WARN_ON = -Wno-inconsistent-missing-override`  
to custom.pri (a file you make and save in librecad/src).

You can get the latest version of Boost by using [Homebrew][2].
[2]:http://brew.sh/

`brew install boost`

You will need to run `macdeployqt` after building to complete the App.  
http://doc.qt.io/qt-5/osx-deployment.html

**openSUSE specific**

1. https://wiki.qt.io/Install_Qt_5_on_openSUSE
2. Use YaST or zypper to get boost (boost-devel).
3. Use YaST or zypper to get freeglut-devel.

### Qt

Download an appropriate offline installer from http://www.qt.io/download-open-source/  
hint: look for the "view all downloads" link  
Windows users will want to get the [MinGW version.]
(http://download.qt.io/official_releases/qt/5.6/5.6.0/qt-opensource-windows-x86-mingw492-5.6.0.exe)

Open librecad.pro in Qt Creator.  
It's easiest to just accept the default configuration,  
and then go to the 'Projects' side tab, and uncheck 'Shadow build'.  
You can improve build speed by adding [-j][3] to the make arguments.  
Using -j3 on a quad core i5 builds in a little under 3 minutes with clang.
[3]:http://unix.stackexchange.com/a/208569

Qt Assistant also comes with the package and is documentation in the form of a program.

**Essential concepts**

- http://doc.qt.io/qt-4.8/qmake-manual.html
- http://doc.qt.io/qt-4.8/resources.html
- http://doc.qt.io/qt-4.8/objecttrees.html
- http://doc.qt.io/qt-4.8/signalsandslots.html
- http://doc.qt.io/qt-4.8/widgets-and-layouts.html
- http://doc.qt.io/qt-4.8/internationalization.html
- http://doc.qt.io/qt-5/qtdesigner-manual.html

**Essential classes**

- http://doc.qt.io/qt-4.8/qapplication.html
- http://doc.qt.io/qt-4.8/qmainwindow.html
- http://doc.qt.io/qt-4.8/qmdiarea.html
- http://doc.qt.io/qt-4.8/qsettings.html
- http://doc.qt.io/qt-4.8/qaction.html
- http://doc.qt.io/qt-4.8/qobject.html
- http://doc.qt.io/qt-4.8/qwidget.html
- http://doc.qt.io/qt-4.8/qpainter.html

### Code navigation

http://doc.qt.io/qtcreator/creator-editor-locator.html

Useful in the text area's context menu:
- Switch Header/Source
- Follow symbol under cursor
- Find usages

Ctrl+F has an "Advanced" section that can search all files in the project.

The bar above the text area drops down and has sorted symbols;  
and the Outline in the sidebar shows them in order of appearance.

It can be helpful to use bookmarks.
http://doc.qt.io/qtcreator/creator-coding-navigating.html

Doxygen: http://wiki.librecad.org/lc2doc/main.html

### Check for updates

- https://github.com/orgs/LibreCAD/dashboard
- http://forum.librecad.org/
- https://sourceforge.net/p/librecad/_list/tickets?source=navbar