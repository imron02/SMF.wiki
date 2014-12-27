The application builds on x86 and x86-64 architectures for Windows only. The application based on [Qt5](http://www.qt.io/qt-framework). This application is used to display hidden files or folders due to virus attack.

### Download and Compile
This is a tutorial to build and compile this application from the source code (see https://github.com/imron02/SMF)

### Prerequisites
* [Qt Framework](http://www.qt.io/download) (Version >= 5.3)
* [Git](http://git-scm.com)
* [Cmake](http://www.cmake.org)

### Get the Source Code

    git clone git@github.com:imron02/SMF.git

### Building Application
If you using MSVC (example version 12), then open Developer Command Prompt for VS2013 shortcut:
![MSVC Command Line](https://lh5.googleusercontent.com/-rdYKzWW_D_s/VJ6xG-m_gNI/AAAAAAAACZQ/y-cgpuGXxI4/s640/a.jpg)

Then go to the <SMF DIRECTORY\> (example the project locate on D:) with this command:

    cd D:\SMF
    mkdir build

Now compile the source using Cmake:

    cmake ../

If no error, now build using msvc compiler:

    If using windows 32 bit
    msbuild SMF.sln /t:Build /p:Configuration=Release;Platform=Win32
    
    if using windows 64 bit
    msbuild SMF.sln /t:Build /p:Configuration=Release;Platform=x64

If no error, so you can get SMF binary in `SMF/build/Release`:
```
SMF:.
│   .gitignore
│   app.rc
│   CMakeLists.txt
│   LICENSE
│   main.cpp
│   mainwindow.cpp
│   mainwindow.h
│   mainwindow.ui
│   README.md
│   resource.qrc
│   SMF.pro
│   SMF.pro.user
│
├───build
│   ├───Release
│   │   │   icudt52.dll
│   │   │   icuin52.dll
│   │   │   icuuc52.dll
│   │   │   libEGL.dll
│   │   │   libGLESv2.dll
│   │   │   msvcp120.dll
│   │   │   msvcr120.dll
│   │   │   Qt5Core.dll
│   │   │   Qt5Gui.dll
│   │   │   Qt5Widgets.dll
│   │   │   SMF.exe
│   │   │
│   │   └───platforms
│   │           qwindows.dll
└───resources
        app.ico
        bookmark.png
        exit.png
```

> **Note:** If you want using Qt Creator, just open it and open SMF.pro and you can build using that.