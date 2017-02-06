## Adding a submodule
Github enable to add repository as third party library. The modules are indexed and they could be update by auto-downloading latest commit of the source repository. The following command add submodules to a project

```
git submodule add https://.......
```

For the ardupilot project :
```
cd ~/ardupilot/modules
git submodule add https://github.com/eclipse/paho.mqtt.c
```
A list of the modules attach to the project is stored in the file [.gitmodules](https://github.com/aptj-dev/ardupilot/blob/master/.gitmodules). As of today (02/06/2017), the `.gitmodules` file is:
```
[submodule "modules/PX4Firmware"]
        path = modules/PX4Firmware
        url = git://github.com/ArduPilot/PX4Firmware.git
[submodule "modules/PX4NuttX"]
        path = modules/PX4NuttX
        url = git://github.com/ArduPilot/PX4NuttX.git
[submodule "modules/uavcan"]
        path = modules/uavcan
        url = git://github.com/ArduPilot/uavcan.git
[submodule "modules/waf"]
        path = modules/waf
        url = git://github.com/ArduPilot/waf.git
[submodule "modules/gbenchmark"]
        path = modules/gbenchmark
        url = git://github.com/google/benchmark.git
[submodule "modules/mavlink"]
        path = modules/mavlink
        url = git://github.com/ArduPilot/mavlink
[submodule "gtest"]
        path = modules/gtest
        url = git://github.com/ArduPilot/googletest
[submodule "modules/paho.mqtt.c"]
        path = modules/paho.mqtt.c
        url = https://github.com/eclipse/paho.mqtt.c
```