The application builds on x86 and x86-64 architectures for Windows only. The application based on [Java](http://java.com/en/). This application is used to display hidden files or folders due to virus attack.

### Download and Compile
This is a tutorial to build and compile this application from the source code (see https://github.com/imron02/SMF)

### Prerequisites
* [Java JDK/JRE](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (Version >= 1.8.0_60)
* [Git](http://git-scm.com)
* [Netbeans](https://netbeans.org/downloads/)

### Get the Source Code

    git clone git@github.com:imron02/SMF.git

### Building Application
Open Your netbeans and create new project and select `Java Project with Existing Sources`

![Netbeans new project](https://lh3.googleusercontent.com/-joQuUbHUy-g/Vfj2piikPII/AAAAAAAACjU/kMBQPdoxFFw/s737-Ic42/Untitled.png)

Then click next and create new project with project name is `ShowMyFiles`

![Netbeans new project](https://lh3.googleusercontent.com/-ceodVTHL4LY/Vfj3XQFdoeI/AAAAAAAACjw/hoENK2JTphY/s737-Ic42/Untitled.png)

Click next again and on next popup windows, click Add folder button to add existing source (the source code is from previous SMF clone github). Example I clone SMF from github and save it `E:\workspaces\SMF`:

![Add Existing Source](https://lh3.googleusercontent.com/-y5pAU1f4yic/Vfj4iK21yjI/AAAAAAAACkI/UPvv4M5k1QY/s640-Ic42/Untitled.png)

Then click next until finish button. If you get and error on your project, that is because we must add some library to the project, so right click the project and click properties and click tab libraries. Then click button add Jar/Folder and add library `weblaf-complete-1.28.jar` from SMF/lib source:

![Netbeans add library](https://lh3.googleusercontent.com/-nmF9ChPHSLo/Vfj6KkM1CsI/AAAAAAAACkg/rbKiFBWS71g/s640-Ic42/Untitled.png)

And click ok and now run the project and dont forget to build. If no error, so you can get SMF binary/jar file in `ShowMyFiles\dist`:
```
ShowMyFiles:.
E:\WORKSPACES\SHOWMYFILES\DIST
│   README.TXT
│   ShowMyFiles.jar
│
└───lib
        weblaf-complete-1.28.jar

```

Now you can run jar file (^_^).
> **Note:** If you want build installer package, you must read and install [launch4j](http://launch4j.sourceforge.net/) and [Inno Setup](http://www.jrsoftware.org/isinfo.php).