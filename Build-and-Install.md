## Build for Linux 
  - install qt and qt QtInstallFrameWork from [qtInstaller](https://www.qt.io/download-qt-installer?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5)
  - qmake -r
  - make -j$(nproc)
  - make deploy # this command requires the installed [cqtdeployer](https://github.com/QuasarApp/CQtDeployer/releases) 
  - ./Distro/CQtDeployerInstaller.run

## Build for Windows
  - install qt and qt QtInstallFrameWork from [qtInstaller](https://www.qt.io/download-qt-installer?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5)
  - qmake -r
  - make -j$(nproc)
  - make deploy # this command requires the installed [cqtdeployer](https://github.com/QuasarApp/CQtDeployer/releases) 
  - ./Distro/CQtDeployerInstaller.exe
  
## Install 
You can download the latest version of the application [here](https://github.com/QuasarApp/CQtDeployer/releases).
