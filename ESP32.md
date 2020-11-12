## Setup
Development is done in VirtualBox running Lubuntu 20.04.1 LTS on Windows 10.
### VirtualBox + Lubuntu
Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and the USB Extension Pack for USB 2.0/3.0 support. [Guide](https://techbland.com/how-to-install-lubuntu-on-virtualbox-on-windows/).
>Settings:
>4GB RAM, 
>20GB Memory, 
>Proccessors: 2, 
>Video Memory: max(128mb), 
>bidirectional clipboard

Download [Lubuntu](https://lubuntu.me/downloads/) and mount the iso in VB.
Run: `sudo apt-get update && sudo apt-get upgrade`

### VSCode & ESP-IDF
To start programming the ESP32 you need to Install the Toolchain, Build tools and ESP-IDF manually or use the [ESP-IDF VS Code Extension](https://github.com/espressif/vscode-esp-idf-extension). [Click](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html) for more details.  
**Prerequisites**  
* [Download VS Code](https://code.visualstudio.com/docs/setup/linux) and run:
`sudo apt install ./<file>.deb`  
* Next, install the missing linux packages. Official [documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/linux-setup.html).  
`sudo apt-get install git wget flex bison gperf python python-pip python-setuptools cmake ninja-build ccache libffi-dev libssl-dev dfu-util`  
* remove python-pip and rerun the command if the package is not found. Since python 2.7 is outdated, we will install python3 via:  
`sudo apt-get install python3 python3-pip python3-setuptools`  
* Make python3 the default interpreter:  
`sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10`  

**ESP-IDF Extension**  
To prevent an error during installation, first run:  
`sudo apt-get install python3-venv`  
Install the VSCode Extension and follow their onboarding [guide](https://github.com/espressif/vscode-esp-idf-extension/blob/master/docs/ONBOARDING.md).  
To remove include related errors, build the project once and then replace the contents of `c_cpp_properties.json` with the following code:
```
{
    "configurations": [
        {
            "name": "Linux",
            "cStandard": "c11",
            "cppStandard": "c++17",
            "compileCommands": "${workspaceFolder}/build/compile_commands.json"
        }
    ],
    "version": 4
}
```
