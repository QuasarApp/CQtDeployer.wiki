## Общие правила использования Qt Installer Framwork

### Что такое Qt Installer Framwork

**Qt Installer Framework** (QIF) предоставляет набор инструментов и утилит для создания установщиков для поддерживаемых настольных платформ Qt: Linux, Microsoft Windows и OS X.
В **CQtDeployer** QIF доступен в виде опции qif.

### Как использовать опцию qif

Опция qif является булевским параметром для создания Установочного файла.

#### Пример:

``` bash
    cqtdeployer ... qif
```

Где:
* **...** - список других опций.
* **qif** - опция для использования qt installer framework с шаблоном по умолчанию.


По умолчанию cqtdeployer создаст установочный файл с одним пакетом в котором будет лежать весь ваш дистрибутив.
Если вы хотите его настроить вы должны использовать [параметр c поддержкой выбора пакета](https://github.com/QuasarApp/CQtDeployer/wiki/Параметры.md)
Для создание нового пакета используйте флаг -targetPackage [package;tar1]


Где:

* **package** - это имя пакета
* **tar1** - это название таргета который должен попасть в этот пакет.

Или вы можете описать пакеты в [конфигурационном файле](https://github.com/QuasarApp/CQtDeployer/wiki/DeployConfigFileRu.md)

```json
{
"targetPackage": [
    [
        "package",
        "tar1"
    ]
],
}
```



