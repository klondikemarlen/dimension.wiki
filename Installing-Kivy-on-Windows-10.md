Installing Kivy on Windows 10 is an arduous process.

You will need at least:
- WSL (Windows Subsystem for Linus) - I'm using Ubuntu Bash.
- Python3.5 on Windows (try other version at your own risk :P) - I installed it through the python msi installer and double checked the System Environmental variables myself.
- Python2.7 + pip on WSL

General Steps (these will become more specific every time I reinstall everything and can't read my own directions):
1. [Install Kivy on Windows via pip](https://kivy.org/docs/installation/installation-windows.html). I used Python 3.5.4
2. [Try to run a Hello World with Kivy on Windows](https://kivy.org/docs/guide/basic.html). Once that is working move on to installing Buildozer on WSL.
3. [Try to install Buildozer on WSL via pip](https://buildozer.readthedocs.io/en/latest/installation.html). You will also need to install the dependencies.
4. Install a local version of Kivy via pip via Python2.7. NOTE: kivy and cython versions must be compatible. See https://kivy.org/docs/installation/deps-cython.html I used Kivy 1.10.0 -> Cython==0.25.2
5. Try and run Buildozer in Bash: 
  - `$ buildozer -v android debug` This will fail. 
6. Try and fix it with help from https://stackoverflow.com/a/8555197
`Lots of unzip ___`
`cd ..`
`rm -rf tools`
`mv temp/tools .`
