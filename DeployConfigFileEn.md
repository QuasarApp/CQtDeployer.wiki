## Deployment file
**Deployment file** - it's a json file containing the parameters for cqtdeployer. This file supports all parameters except confFile, since this parameter is responsible for connecting and initializing the file itself.
An example of file's content:
```json
{
    "bin": "myProgramm",
    "binOut": "mybin",
    "deploySystem": true,
    "extraPlugin": [
        "sqldrivers",
        "audio",
        "mediaservice"
    ],
    "force-clear": true,
    "libOut": "mylib",
    "noOverwrite": true,
    "noStrip": true,
    "noTranslations": true,
    "pluginOut": "myplugins",
    "qmlOut": "myqml",
    "recursiveDepth": "5",
    "targetDir": "./test/"
}
```

The purpose of file is to simplify the cqtdeployer's call and move some of the parameters into a file. The parameters specified in the file have a lower priority than the parameters added to the console at the run.

#### Limitations in version 1.3


* All the paths in the file should be relative to the file itself. For example, the path /usr/lib/ will be read as path/to/confFile/usr/lib/,
* It's better not to use the parameter -qmake if it doesn't exist in the project.
* The parameter ignore should not contain separators '/' since it can be mistakenly perceived as a path. It will be changed during the deployment process.In the result cqtdeployer wil fail to function in a normal manner.
This list will decrease over time.


### Creating of the file

#### The first method
1. Create an empty deploy.json file.
2. Enter all the parameters you need into the file.

#### The second method
Call the cqtdeployer with a set of parameters you need and specify the path to the file using -confFile flag (the file should be absent). If the file exists, cqtdeployer will start unloading the parameters from it.
An example:
``` bash
cqtdeployer -confFile deploy.json -bin CQtDeployerInstaller -targetDir ./test -qmlOut myqml -binOut mybin -libOut mylib -pluginOut myplugins noStrip noTranslations -recursiveDepth 5 -extraPlugin sqldrivers,audio,mediaservice force-clear deploySystem noOverwrite
```

Where:

* cqtdeployer - the call of cqtdeployer
* -confFile deploy.json - the path to the file,that should be created
* "-bin CQtDeployerInstaller -targetDir ./test -qmlOut myqml -binOut mybin -libOut mylib -pluginOut myplugins noStrip noTranslations -recursiveDepth 5 -extraPlugin sqldrivers,audio,mediaservice force-clear deploySystem noOverwrite" - necessary parameters.


### Using of the deployment file.
 Use the flag -confFile [path to the file] to make cqtdeployer start reading the parameters from the file

#### An example:
cqtdeployer -qmake ~/Qt/bin/qmake -confFile ./deploy.json

