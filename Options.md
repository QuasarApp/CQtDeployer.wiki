### How to use

#### Usage: cqtdeployer <-bin    [params]> [options]

#### Options:
| Option                      | Descriptiion                                              |
|-----------------------------|-----------------------------------------------------------|
|   help / h                  | show help.                                                |
|   always-overwrite          | Copy files even if the target file exists.                |
|   -bin    [params]          | deployment binry.                                         |
|   -qmlDir [params]          | qml datadir. for example -qmlDir ~/my/project/qml         |
|   deploy-not-qt             | deploy all libs                                           |
|   -qmake  [params]          | qmake path. for example                                   |
|                             | -qmake ~/Qt/5.11.1/gcc_64/bin/qmake                       |
|   -ignore [list,params]     | ignore filter for libs                                    |
|                             | for example -ignore libicudata.so.56,libicudata2.so.56    |
|   clear                     | delete all old deploy data                                |
|  -runScript [params]        | set new name of out file (AppRun.sh by default)           |
|                             | for example -runScript myApp.sh                           |
|  allQmlDependes             | This flag will force to extract all qml libraries.        |
|                             | (not recommended, as it takes up a lot of memory)         |
|  -libDir [list,params]      | set additional path for extralib of app                   |
|                             | for example -libDir ~/myLib,~/newLibs                     |
|  -extraPlugin [list,params] | set additional path for extraPlugin of app                |



#### Example: cqtdeployer -bin myApp -qmlDir ~/MyAppProject/qml -qmake ~/Qt/5.11.1/gcc_64/bin/qmake clear