## Файл развертывания
**Файл развертывания** - это json файл, содержащий в себе параметры для cqtdeployer. Данный файл поддерживает все параметры кроме confFile, так как данный параметр отвечает за подключение и инициализацию самого файла.
Пример содержимого данного файла:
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

Цель файла- упростить вызов cqtdeployer и переместить часть параметров в файл. Все параметры, указанные в файле, имеют более низкий приоритет, чем параметры, добавленные в консоль при запуске.

#### Ограничения на момент версии 1.3

* Все пути в файле должны быть относительны самому файлу. Например, путь /usr/lib/ будет считан как path/to/confFile/usr/lib/,
* параметр -qmake лучше не использовать в файле, если он находится не в проекте.
* параметр ignore не должен содержать разделители '/' так как может быть ошибочно воспринят как путь и в процессе развертывания будет изменен, что в свою очередь, приведет к неправильной работе cqtdeployer

Даннай список будет со временем уменьшаться.


### Создание файла

#### Cпособ 1
1. Создайте пустой deploy.json файл.
2. Впишите в него все интересующие вас параметры.

#### Cпособ 2
Вызовите cqtdeployer с нужным вам набором параметров и укажите путь к файлу при помощи флага -confFile (файл должен отсутствовать). Если файл будет существовать, то cqtdeployer начнет выгружать из него параметры.

Пример:
``` bash
cqtdeployer -confFile deploy.json -bin CQtDeployerInstaller -targetDir ./test -qmlOut myqml -binOut mybin -libOut mylib -pluginOut myplugins noStrip noTranslations -recursiveDepth 5 -extraPlugin sqldrivers,audio,mediaservice force-clear deploySystem noOverwrite
```
Где:

* cqtdeployer - вызов cqtdeployer
* -confFile deploy.json - путь к файлу, который нужно создать
* "-bin CQtDeployerInstaller -targetDir ./test -qmlOut myqml -binOut mybin -libOut mylib -pluginOut myplugins noStrip noTranslations -recursiveDepth 5 -extraPlugin sqldrivers,audio,mediaservice force-clear deploySystem noOverwrite" - необходимые параметры.


### Использование файла развертывания.
Чтобы cqtdeployer начал читать параметры из файла, используйте флаг -confFile [путь к файлу]

#### Пример:
cqtdeployer -qmake ~/Qt/bin/qmake -confFile ./deploy.json

