## Adding a submodule
Github enable to add repository as third party library. The modules are indexed and could be update by auto-downloading latest commit on the source repository. The following command add submodules to a project

```
git subomodule add https://.......
```

For the ardupilot project :
```
cd ~/ardupilot/modules
git submodule add https://github.com/eclipse/paho.mqtt.c
```
A list of the modules attach to the project is stored in the file `.gitmodule`. As for today (02/06/2017), the `gitmodule` file is:
```
```