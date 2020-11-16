## Setup
* To [install](http://www.steves-internet-guide.com/install-mosquitto-linux/) Mosquitto on Ubuntu simply run. [click](https://github.com/eclipse/mosquitto) for other OS.
```
    sudo apt-add-repository ppa:mosquitto-dev/mosquitto-ppa
    sudo apt-get update
    sudo apt-get install mosquitto
    sudo apt-get install mosquitto-clients
    sudo apt clean
```  
* mosquitto is installed as a service and autorun on startup. to disable:  
`systemctl disable mosquitto  // enable, start, stop, status`  
* to list all services use: `systemctl list-units --type=service --state=active`  
## Usage
* `systemctl stop mosquitto; mosquitto -v; mosquitto_sub -h localhost -t "test"; mosquitto_pub -h localhost -t "test" -m "hi"`
* To start mosquitto using a configuration file use the following command:  
    `mosquitto -c filename`
* default conf file **mosquitto.conf** is located in the /etc/mosquitto/ folder

