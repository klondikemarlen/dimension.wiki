Installing Kivy on Windows 10 is an arduous process.

You will need at least:
- Python3.5 on Windows (try other version at your own risk :P) - I installed it through the python msi installer and double checked the System Environmental variables myself. (Easy)
- WSL (Windows Subsystem for Linus) - I'm using Ubuntu Bash. (Easy, install through Windows Store).
- `lsb_release -a`
```
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 16.04.4 LTS
Release:        16.04
Codename:       xenial
```
- Python2.7 + pip on WSL
- Installed via [apt, list of packages](https://github.com/klondikemarlen/Dimension/blob/master/installed_packages.txt), installed in virtualenv via [pip, list of packages](https://github.com/klondikemarlen/Dimension/blob/master/pip_installed_packages.txt).
## Android stuff
- `ls build-tools/` -> 19.1.0  25.0.2  28.0.1
- `platform-tools/adb --version` -> Android Debug Bridge version 1.0.40
- `tools/bin/sdkmanager --version` -> 26.1.1 (migrated to "tools_r25.2.5-linux.zip" manually, then to 26.1.1 via sdkmanager)

General Steps (these will become more specific every time I reinstall everything and can't read my own directions):
1. [Install Kivy on Windows via pip](https://github.com/kivy/buildozer#installing-buildozer-with-python2-support). I used Python 3.5.4
2. [Try to run a Hello World with Kivy on Windows](https://kivy.org/docs/guide/basic.html). Once that is working move on to installing Buildozer on WSL.
3. [Try to install Buildozer on WSL via pip](https://buildozer.readthedocs.io/en/latest/installation.html). You will also need to install the dependencies.
4. Install a local version of Kivy via pip via Python2.7. NOTE: kivy and cython versions must be compatible. See https://kivy.org/docs/installation/deps-cython.html I used Kivy 1.10.0 -> Cython==0.25.2
5. Try and run Buildozer in Bash: $ `buildozer -v android debug` This will fail.
## Debuging
6. Note infromation here: https://github.com/kivy/kivy/wiki/Android-SDK-NDK-Information. This tells you how to avoid breaking everything.
7. `/home/marlen/.buildozer/android/platform/android-sdk-20/tools/android update sdk --no-ui`
8. `cd /home/marlen/.buildozer/android/platform/android-sdk-20`
9. `rm -rf tools`
10. `cd temp`
11. `unzip tools_r22.6.2-linux.zip` -> or whatever the highest r* is in this folder. 
12. Then `cd ..` -> '/home/marlen/.buildozer/android/platform/android-sdk-20"  
13. and finally `mv temp/tools .` (period is part of the last command). 
14. Repeat last 7 steps until no more updates are available. `buildozer -v android debug` should now pass.
15. Eventually `tools/android update sdk --no-ui` will return "No more updates available". When that happens try using `tools/bing/sdkmanager "build-tools;28.0.1" "platforms;android-28"` It may or may not be useful?
15. Now before using `buildozer -v android deploy` ... update the adb version on Windows and WSL until they match.
15. ADB must be the same version in Windows and WSL.
I used C:\> `choco install adb` -> "adb 28.0.0" -> C:\> `adb version` and on Bash $ `buildozer android adb --version`. Both should produce a "version 1.0.40":
```
    Android Debug Bridge version 1.0.40
    Version 4797878
    Installed as C:\ProgramData\chocolatey\lib\adb\tools\platform-tools\adb.exe
```
8. Next `adb start-server` in Windows. `adb devices` in Windows which should detect your plugged in device. Next test it out in Bash $`buildozer android adb --devices` this should also work and display your device id. Move on to the next step.
9. You are now ready to deploy. In Bash $ `buildozer -v android deploy`.
10. When that inevitably fails work out how to allow remote install on your device. On my device a MIUI I found this: [ADB install cancelled by user](https://stackoverflow.com/a/37997122). Turn on Wifi then: 
```
On Latest Redmi Device
Settings > Additional Settings > Developer Options > Developer options: Check the Install via USB option.
```
You should now be able to run $ `buildozer -v android debug deploy` Then on phone -> "Install" when the popup appears.

NOTE: on my phone I sometimes needed to restart the device to get the latest deploy to be active. I found as long as I kept the name the same I only had to tap the install popup the first time.
