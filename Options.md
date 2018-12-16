### How to use

#### Usage: cqtdeployer <-bin    [params]> [options]

#### Options:
| Option                      | Descriptiion                                                    |
|-----------------------------|-----------------------------------------------------------------|
|   help / h                  | show help.                                                      |
|   always-overwrite          | Copy files even if the target file exists.                      |
|   -bin    [list, params]    | deployment binry or directory. example -bin ~/my/project/bin/,~/my/project/bin.exe|
|   -binDir [params]          | folder with deployment binaries with recursive search. WARNING this flag support only 'so', 'dll' and 'exe' files. If you want deploy linux binary then use '-bin' flag |
|   -qmlDir [params]          | qml datadir. for example -qmlDir ~/my/project/qml               |
|   deploy-not-qt             | deploy all libs                                                 |
|   -qmake  [params]          | qmake path. for example                                         |
|                             | -qmake ~/Qt/5.11.1/gcc_64/bin/qmake                             |
|   -ignore [list,params]     | ignore filter for libs                                          |
|                             | for example -ignore libicudata.so.56,libicudata2.so.56          |
|   clear                     | delete all old deploy data                                      |
|  -runScript [params]        | set new name of out file (AppRun.sh by default and) (linux omly)|
|                             | for example -runScript myApp.sh                                 |
|  allQmlDependes             | This flag will force to extract all qml libraries.              |
|                             | (not recommended, as it takes up a lot of memory)               |
|  -libDir [list,params]      | set additional path for extralib of app                         |
|                             | for example -libDir ~/myLib,~/newLibs                           |
|  -extraPlugin [list,params] | set additional path for extraPlugin of app                      |
|  -recursiveDepth [params]   | set Depth for recursive search of libs (default 0)              |
|  -targetDir [params]        | set target Dir for binaryes (default is path of first target)   |
|  verbose                    | show debug log                                                  |



#### Example: cqtdeployer -bin myApp -qmlDir ~/MyAppProject/qml -qmake ~/Qt/5.11.1/gcc_64/bin/qmake clear

