### Introduction
In this article we will look at how to properly collect all qt dependencies for your application, which was collected dynamically.

This problem is easily solved in systems running windows and mac, since the framework developers have prepared special utilities [windeployqt](http://doc.qt.io/qt-5/windows-deployment.html) and [macdeployqt]( http://doc.qt.io/qt-5/osx-deployment.html)

### For a start, a little theory.

### Why is this needed?

There are several ways to build applications, the main ones are:
 * Static build
Static assembly implies the creation of a binary, in which all the components it needs are linked. In other words, all that is needed for his work will lie in it. This approach is suitable for small console applications that have few dependencies, otherwise the size of the final binary will be extremely large.

* Dynamic build
It differs from static in that only the source code of your application will be in the binary (the size of the binary will be minimal), but when you run such an application it will need third-party libraries that were used when writing it.

### Now a little description.

Console-QtDeployer is a simple utility similar to [windeployqt](http://doc.qt.io/qt-5/windows-deployment.html) and [macdeployqt](http://doc.qt.io/qt-5/osx-deployment.html).

This utility is statically linked, which means that all you need is to put it next to your binary and call it, passing as parameters the path to your application and the path to the qt sources.

### Let's take an example.

For example, I wrote a simple qt application using qml - MyApp.
### MyApp (main.cpp)
```C ++
#include <QGuiApplication>
#include <QQmlApplicationEngine>

int main (int argc, char * argv [])
{
    QCoreApplication :: setAttribute (Qt :: AA_EnableHighDpiScaling);

    QGuiApplication app (argc, argv);

    QQmlApplicationEngine engine;
    engine.load (QUrl (QStringLiteral ("qrc: /main.qml")));
    if (engine.rootObjects (). isEmpty ())
        return -1;

    return app.exec ();
}

```
### MyApp (main.qml)
```qml
import QtQuick 2.9
import QtQuick.Controls 2.2

ApplicationWindow {
    visible: true
    width: 640
    height: 480
    title: qsTr ("Scroll")

    ScrollView {
        anchors.fill: parent

        ListView {
            width: parent.width
            model: 20
            delegate: ItemDelegate {
                text: "Item" + (index + 1)
                width: parent.width
            }
        }
    }
}

```

MyApp is linked dynamically, that is, it needs qt libraries to work.
If we try to start the application, right after the build we get an error:
``` bash
~/build-MyApp-Desktop_Qt_5_11_1_GCC_64bit4-Release $ ./MyApp ./MyApp: /usr/lib/x86_64-linux-gnu/libQt5Qml.so.5: version `Qt_5 'not found (required by ./MyApp)
./MyApp: /usr/lib/x86_64-linux-gnu/libQt5Gui.so.5: version `Qt_5 'not found (required by ./MyApp)
./MyApp: /usr/lib/x86_64-linux-gnu/libQt5Core.so.5: version `Qt_5.11 'not found (required by ./MyApp)
./MyApp: /usr/lib/x86_64-linux-gnu/libQt5Core.so.5: version `Qt_5 'not found (required by ./MyApp)
```

From similar texts, we see that the application depends on the GUI qt libraries and qml libraries. Search and build all resources (libraries and plugins) will take a lot of time.
To save time and effort, we will use the CQtDeployer utility (you can download it [here] (https://github.com/QuasarApp/Console-QtDeployer/releases))
``` bash
./CQtDeployer -bin MyApp -qmake ~ /Qt/5.11.1/gcc_64/bin/qmake -qmlDir ~/MyApp
```

After executing this command, you will receive a fully ready application for work with a ready launcher, which will configure all the necessary environments for your application to work on all machines running Linux.

Let's take a closer look at some of the [parameters of CQtDeployer](https://github.com/QuasarApp/Console-QtDeployer/wiki/Options)

### Total
After running the QtDeployer Console, the contents of the folder with your application should look like this:
``` bash
~ / build-MyApp-Desktop_Qt_5_11_1_GCC_64bit-Release $ ll
total 56
drwxrwxr-x 5 endrii endrii 4096 Sep 22 17:43 ./
drwxr-xr-x 61 endrii endrii 4096 Sep 22 17:25 ../
-rwx --- rwx 1 endrii endrii 363 Sep 22 17:44 AppRun.sh *
drwxr-xr-x 2 endrii endrii 4096 Sep 22 17:44 lib /
-rwxrwxr-x 1 endrii endrii 30144 Sep 22 17:25 MyApp *
drwxr-xr-x 6 endrii endrii 4096 Sep 22 17:43 plugins /
drwxr-xr-x 26 endrii endrii 4096 Sep 22 17:43 qml /

```
![](https://habrastorage.org/webt/1x/2t/8o/1x2t8omu8j0spy0lgdilvu9lwoq.png)

* AppRun.sh - your application launch script
* lib - a folder with all the necessary dependencies of your application.
* plugins - qt plugins needed for the application to work
* qml - qml dependencies.

In this way, you can prepare your application for packaging in a deb or snap package, after which you can start distributing it. Note that after running the QtDeployer Console, your application must be launched using the sh script, which will set up the necessary environment for your application. The default is RunApp.sh, but it can be changed using the -runScript flag.
