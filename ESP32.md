## Setup
Development is done in VirtualBox running Lubuntu 20.04.1 LTS on Windows 10. Board: [ESP-WROVER-KIT V4.1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-wrover-kit.html)
### VirtualBox + Lubuntu
Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and the USB Extension Pack for USB 2.0/3.0 support. [Guide](https://techbland.com/how-to-install-lubuntu-on-virtualbox-on-windows/).
>Settings:
>2GB RAM, 
>20GB Memory, 
>Proccessors: 2, 
>Video Memory: max(128mb), 
>bidirectional clipboard

Download [Lubuntu](https://lubuntu.me/downloads/) and mount the iso in VB.
Run: `sudo apt-get update && sudo apt-get upgrade` 
 
**Shared Clipboard/Drag&Drop**  
*  In VirtualBox go to Devices and Select Mount GuestAdditions. Iso will be mounted at  
     `/media/username/VBox**GuestAdditions/Vbox..`  
*  Cd to that folder and run  
    * `sudo apt-get install -y dkms build-essential linux-headers-generic linux-headers-$(uname -r).`  
    * `sudo su; ./VBoxLinuxAdditions.run`  
*  unmount the iso and restart the system (`sudo shutdown -r now`)  
***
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
To remove include related [errors](https://github.com/espressif/vscode-esp-idf-extension/blob/master/docs/C_CPP_CONFIGURATION.md), build the project once and then replace the contents of `c_cpp_properties.json` with the following code:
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
**Run tools from commandline**  
To run the tools from the commandline e.g. `idf.py menuconfig` you have to add the tools to the PATH env variable via:  
`. $HOME/esp-idf/export.sh` //docs give wrong installation path
***
### Flashing the device
*  Connect the ESP32-Board to the host machine. Click the USB symbol in the bottom right corner in VirtualBox and add the USB FTDI Dual RS323-HS Device. (Set a USB-filter in VBOX to auto connect) Open a terminal and run:  
`ls -l /dev/ttyUSB*`  
Output should look like this:  
```
user-name@computer-name:~/esp$ ls -l /dev/ttyUSB*
crw-rw---- 1 root dialout 188, 0 Jul 10 19:04 /dev/ttyUSB0
crw-rw---- 1 root dialout 188, 1 Jul 10 19:04 /dev/ttyUSB1
```
*  The first device is connected to the JTAG port, the second to the UART port.
Read and write access of the serial port is needed. [doc](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/establish-serial-connection.html):  
`sudo usermod -a -G dialout $USER` -> Relog!    
Alternativ: `sudo chmod 666 both_usb_devices`
*  In VSCode to flash and monitor the ESP32 press F1 and click  
`ESP-IDF: Select port to use` and select `/dev/ttyUSB1`.  
Now press F1 and select `ESP-IDF: Flash your device`. Pressing F1 again and selecting `ESP-IDF: Monitor your device` will open the serial monitor.  
***
### JTAG Debugging
The ESP-WROVER-Kit's FTDI FT2232HL chip allows to use [JTAG debugging](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/jtag-debugging/configure-ft2232h-jtag.html) through the USB interface. To enable JTAG debugging set the following jumpers on your board:  
[wrover gpio mapping](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-wrover-kit.html#allocation-of-esp32-pins)  
![](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/_images/esp-wrover-kit-v4.1-jp2-jtag.jpg)  
* OpenOCD needs access to both USB ports. Running `lsusb` should yield:  
> Bus 001 Device 002: ID 0403:6010 Future Technology Devices International, Ltd FT2232C/D/H Dual UART/FIFO IC  
> Vendor ID: 0403 and Product ID: 6010  

There are predefined permission rules for our target(esp32). Searching openocd `contrib/60-openocd.rules` gives:  
> \#Espressif dev kit FTDI  
> ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", MODE="660", GROUP="plugdev", TAG+="uaccess"  

Just copy the file to `/etc/udev/rules.d` by running the following command:  
`scp /home/USER/.espressif/tools/openocd-esp32/v0.10.0-esp32-20191114/openocd-esp32/share/openocd/contrib/60-openocd.rules /etc/udev/rules.d`  
* make sure the current user is part of the plugdev group. run: `groups $User` and `sudo useradd -G plugdev $User` if needed.  

**OpenOCD + ESP Debug Adapter**  
* add the following settings to your local or global settings.json (.config/Code/User/settings.json):  
```
  "idf.port": "/dev/ttyUSB1",
  "idf.openOcdConfigs": [
    "interface/ftdi/esp32_devkitj_v1.cfg",
    "board/esp32-wrover-kit-3.3v.cfg"
  ]
```  
* build(CTRL+E B) and flash(CTRL+E F) your device. set breakpoints in VSCode and press **F5**.  

**OpenOCD + GDB**  
* you should now be able to [run OpenOCD](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/jtag-debugging/index.html#jtag-debugging-run-openocd) via:  
`openocd -f board/esp32-wrover-kit-3.3v.cfg`
* GDB isn't [_**yet**_](https://github.com/espressif/esp-idf/issues/5284#issuecomment-632754358) build with Python 3 libaries. For now you need to install the python 2.7 libararies via:  
`apt-get install libpython2.7-dev`  
* Before [using](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/jtag-debugging/using-debugger.html#jtag-debugging-using-debugger-command-line) gdb create a configuration file in you project folder `touch gdbinit` and paste the following:  
```
target remote :3333
set remote hardware-watchpoint-limit 2 //two hardware breakpoints
mon reset halt //reset chip and halt CPUs
flushregs // get new state
thb app_main //hardware breakpoint at app_main
c //resume program. will stop at hw breakpoint
```  
**TODO**  
* edit launch.json to use gdb in vscode
***
* build and flash as usual (USB1 UART) or through JTAG via `. $HOME/esp-idf/export.sh` and:  
`openocd -f board/esp32-wrover-kit-3.3v.cfg -c "program_esp ./build/filename.bin 0x10000 verify exit"`  
press the enable button on your board to start the program
***

**Start Debugging**  
* simply press **F5** (default esp idf debug adapter)
* OR gbd:  
`xtensa-esp32-elf-gdb -x gdbinit build/YOURFILENAME.elf`
## Error handling
### OpenOCD
* if you cant start OpenOCD type `lsof -nP -i4TCP:6666 | grep LISTEN` to check if there is an old instance running. Use `kill` to terminate.

# ESP-IDF Windows
added later