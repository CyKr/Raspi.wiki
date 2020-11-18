## Installation
* To [install](http://www.steves-internet-guide.com/install-mosquitto-linux/) Mosquitto on (L)Ubuntu simply run. [click](https://github.com/eclipse/mosquitto) for other OS.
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
## Config
* default conf file **mosquitto.conf** is located in the /etc/mosquitto/ folder
* mosquitto auto loads .conf files located in `/etc/mosquitto/conf.d/`
* To start mosquitto using a configuration file use the following command:  
    `mosquitto -c filename`
## Test Setup
* For testing purposes our ESP32-Wrover-V4.1 board is configured as an ACCESS POINT(AP) where the host machine connects to
* In VBox you have to add a bridge adapter(Netzwerkbrücke) for your Wireless Network Card. Click Expand and choose **Intel... MT Server** as adapter type.
* In your guest system: type `ifconfig` to see your wifi adapters IP. This IP is used to connect our ESP32 MQTT Client to Mosquitto.
* Bind Mosquitto to the correct IP by creating a .conf and placing it in `/etc/mosquitto/conf.d/`
`echo "bind_address CORRECT_IP" | cat - > test.conf ; sudo mv ./test.conf /etc/mosquitto/conf.d/"` 
* start and test your broker
`systemctl stop mosquitto; mosquitto -v; mosquitto_sub -h localhost -t "test"; mosquitto_pub -h localhost -t "test" -m "hi"`  
* configure your MQTT Client's IP and PORT accordingly.
## TODO
* sophisticated Setting, eg. QOS Settings, TLS, USER/PASS, staticIP/Portforwarding
