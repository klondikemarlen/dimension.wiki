Installing Kivy on Windows 10 is an arduous process.

You will need at least:
- WSL (Windows Subsystem for Linus) - I'm using Ubuntu Bash.
- Python3.5 on Windows (try other version at your own risk :P) - I installed it through the python msi installer and double checked the System Environmental variables myself.
- Python2.7 + pip on WSL

General Steps (these will become more specific every time I reinstall everything and can't read my own directions):
1. [Install Kivy on Windows via pip](https://github.com/kivy/buildozer#installing-buildozer-with-python2-support). I used Python 3.5.4
2. [Try to run a Hello World with Kivy on Windows](https://kivy.org/docs/guide/basic.html). Once that is working move on to installing Buildozer on WSL.
3. [Try to install Buildozer on WSL via pip](https://buildozer.readthedocs.io/en/latest/installation.html). You will also need to install the dependencies.
4. Install a local version of Kivy via pip via Python2.7. NOTE: kivy and cython versions must be compatible. See https://kivy.org/docs/installation/deps-cython.html I used Kivy 1.10.0 -> Cython==0.25.2
5. Try and run Buildozer in Bash: $ `buildozer -v android debug` This will fail. 
6. Try and fix it with help from https://stackoverflow.com/a/8555197 Lots of `unzip ___` then `cd ..` then `rm -rf tools` and finally `mv temp/tools .` (period is part of the last command). Once Buildozer debug doesn't fail move on to the next step.
7. ADB must be the same version in Windows and WSL.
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
