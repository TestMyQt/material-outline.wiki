## Week 1 - Qt essentials (18,5h)

_!NB: Page numbers refer to the Qt Essentials Edition Slide Set!_

_This page contains all of the suggested topics of interest for the course week.  
Each topic title will link to the related page (in this Wiki) on which the course material for said topic is being worked on.  
The topic title also includes the suggested priority (0 = high, 1 = medium, 2 = low) and suggested amount of work the student will use on each topic (this may also be seen as a relative amount of hours/time spent on topics compared to other topics of the week).  
On this page under each topic is also included the learning objectives planned as well as relevant material and links which may be of use for writing material and working on exercises related to each topic._

### [1.00 Creating and debugging Qt projects](https://github.com/TestMyQt/material-outline/wiki/1.00) (P0 | 0,5h)  

_Objective: Being able to build, debug and run a trivial Qt project_

* Pages: 38
* d00.en.pdf Ass 00
* http://wiki.qt.io/Basic_Qt_Programming_Tutorial
* http://wiki.qt.io/Getting_Started_on_the_Commandline
* http://doc.qt.io/qt-5/qdebug.html

### [1.01 QString, QStringLiteral, Value Types](https://github.com/TestMyQt/material-outline/wiki/1.01) (P0 | 2h)

_Objective: Basic String manipulation_

* Pages: 113-123, 90-108
* d00.en.pdf Ass 02
* http://doc.qt.io/qt-5/qstring.html
* http://doc.qt.io/qt-5/qstring.html#QStringLiteral

### [1.02 Item Containers](https://github.com/TestMyQt/material-outline/wiki/1.02) (P2 | 2h)

_Objective: Adding, iterating, manipulating data in some containers_

* Pages: 133
* d00.en.pdf Ass 07
* http://doc.qt.io/qt-5/containers.html

### [1.03 QObject - Subclassing](https://github.com/TestMyQt/material-outline/wiki/1.03) (P0 | 2h)

_Objective: Custom QObjects with properties, enums_

* Pages: 91->, ??
* d00.en.pdf Ass 01
* http://doc.qt.io/qt-5/qobject.html
* http://doc.qt.io/qt-5/qobject.html#Q_OBJECT
* http://doc.qt.io/qt-5/qobject.html#Q_ENUM
* http://doc.qt.io/qt-5/properties.html

### [1.04 Parent-Child relationship](https://github.com/TestMyQt/material-outline/wiki/1.04) (P0 | 0,5h)  

_Objective: Qt memory management_

* Pages: 49
* d00.en.pdf Ass 01
* http://doc.qt.io/qt-5/objecttrees.html

### [1.05 Object communicating: Signals & Slots](https://github.com/TestMyQt/material-outline/wiki/1.05) (P0 | 1h)  
  _Objective:_

* Pages: 58 ->
* d00.en.pdf Ass 03
* http://wiki.qt.io/How_to_Use_Signals_and_Slots
* http://doc.qt.io/qt-5/signalsandslots.html
* http://doc.qt.io/qt-5/qobject.html#Q_OBJECT

### [1.06 Object communicating: Queued Connections](https://github.com/TestMyQt/material-outline/wiki/1.06) (P2 | 1h)  
  _Objective: Different to direct connections_

* Pages: ...
* http://doc.qt.io/qt-5/qt.html#ConnectionType-enum

### [1.07 Object communicating: Event Handlers](https://github.com/TestMyQt/material-outline/wiki/1.07) (P1 | 1h)  
  _Objective:_

* Pages: ...
* d00.en.pdf Ass 05
* http://doc.qt.io/qt-5/eventsandfilters.html
* http://doc.qt.io/qt-5/events.html

### [1.08 Object communicating: Custom Events](https://github.com/TestMyQt/material-outline/wiki/1.08) (P2 | 1,5h)  
  _Objective: Synthetic events and event handling_

* Pages: -> 88
* d00.en.pdf Ass 05
* http://doc.qt.io/qt-5/eventsandfilters.html
* http://doc.qt.io/qt-5/events.html

### [1.09 Smart Pointers - QPointer, QScopedPointer](https://github.com/TestMyQt/material-outline/wiki/1.09) (P1 | 1h)
  _Objective:_

* Pages: 54
* http://doc.qt.io/qt-5/qpointer.html
* http://doc.qt.io/qt-5/qscopedpointer.html

### [1.10 Shared Pointers](https://github.com/TestMyQt/material-outline/wiki/1.10) (P2 | 2h)

_Objective: Inter-Thread memory management_

* Pages: 54?
* http://doc.qt.io/qt-5/qsharedpointer.html

### [1.11 Streaming](https://github.com/TestMyQt/material-outline/wiki/1.11) (P2 | 2h)

_Objective: Meta-Object System, File handling_

* Pages: 129, 92?
* d00.en.pdf Ass 06
* http://doc.qt.io/qt-5/qmetaobject.html#details
* http://doc.qt.io/qt-5/io-functions.html

### [1.12 Implicitly Shared Custom Type](https://github.com/TestMyQt/material-outline/wiki/1.12) (P2 | 2h)

_Objective: Qt value type memory management_

* Pages: 102, 91->
* http://doc.qt.io/qt-5/implicit-sharing.html
* https://stackoverflow.com/questions/47289282/implicit-sharing-for-custom-classes-in-qt

### Exercise for Part 1 - Directory Browser

Complete the implementation of a trivial directory browser. You are provided with a simple browser QML UI and your task is to complete the implementation. Comment in the lines in the UI, when you add the required functionality. The UI shows a directory name and number of file entries and a list of all entries. If the gird at the top is clicked, the application should sort the files to descending or ascending order, depending on the current order. Clicking on the file will show the files in that folder or open a text editor, if the file is a text file.

* Derive QObject to implement the requested functionality. Instantiate and expose your object to QML in main.cpp lines 13 and 14. 
* When a program is started, read at least file names and sizes of a directory, e.g. home, into a container. Note that the container must be a string list, so concatenate the name and size to a single string. 

The QML UI expects the following API from your QObject sub-class.

* There must be two properties: dirName of type String and filesInDir of type int. The values should correspond the real values of the current directory. 
* Provide the slot functions to be called from the UI.
* model() returns the container.
* fileContent() returns the content of a text file as String.
* sort() will sort entries in ascending or descending order. 
* entryChanged(QString) is called from the UI. You should check, whether the entry is a directory or a file. In the former case, you should read new entries from the new directory and in the latter case, you should read content of the file and use fileContent() to return the content to the UI.

The UI is heavily based on signals. 

* dirNameChanged() indicates the directory name has changed, i.e. the user has clicked on the directory name on the UI.
* Similarly, filesInDirChanged() indicates that the filesInDir value has changed.
* fileContentChanged() is similar, indicating the user has clicked on the file name in the UI and new data has been read from the file.
* dataChanged() notifies the container content has changed.
* entryClicked(QString) signal is emitted from the UI. You should handle this by checking the type of the entry and by reading either a directory content to the container or file content to the String, used in the UI. 