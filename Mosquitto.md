## Installation
* To [install](http://www.steves-internet-guide.com/install-mosquitto-linux/) Mosquitto on (L)Ubuntu simply run. [click](https://github.com/eclipse/mosquitto) for other OS.
```
    sudo apt-add-repository ppa:mosquitto-dev/mosquitto-ppa
    sudo apt-get update
    sudo apt-get install mosquitto
    sudo apt-get install mosquitto-clients
    sudo apt clean
```
**Raspi[(Raspbian Lite Buster)](https://stevessmarthomeguide.com/install-mosquitto-raspberry-pi/)**
```
    wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
    sudo apt-key add mosquitto-repo.gpg.key
    cd /etc/apt/sources.list.d/
    sudo wget http://repo.mosquitto.org/debian/mosquitto-buster.list
    sudo apt-get update
    sudo apt-get install mosquitto
    sudo apt-get install mosquitto-clients
```
* mosquitto is installed as a service and autorun on startup. to disable:  
`systemctl disable mosquitto  // enable, start, stop, status`  
* to list all services use: `systemctl list-units --type=service --state=active`  
## [Config](https://mosquitto.org/man/mosquitto-conf-5.html)
* default conf file **mosquitto.conf** is located in the /etc/mosquitto/ folder
* mosquitto auto loads .conf files located in `/etc/mosquitto/conf.d/` **only if run as a service**
* To start mosquitto using a configuration file use the following command:  
    `mosquitto -c filename`
## Test Setup
* For testing purposes our ESP32-Wrover-V4.1 board is configured as an ACCESS POINT(AP) where the host machine connects to
* In VBox you have to add a bridge adapter(Netzwerkbrücke) for your Wireless Network Card. Click Expand and choose **Intel... MT Server** as adapter type.
* In your guest system: type `ifconfig` to see your wifi adapters IP. This IP is used to connect our ESP32 MQTT Client to Mosquitto.
* Bind Mosquitto to the correct IP by creating a .conf and placing it in `/etc/mosquitto/conf.d/`
`echo "allow_anonymous true$'\n'listener 1883" | cat - > test.conf ; sudo mv ./test.conf /etc/mosquitto/conf.d/` 
* start and test your broker
`systemctl stop mosquitto; systemctl start mosquitto; mosquitto_sub -h BROKER_IP -t "test"; mosquitto_pub -h BROKER_IP -t "test" -m "hi"`  
* configure your MQTT Client's IP and PORT accordingly.
* localhost testing:  
`systemctl stop mosquitto;mosquitto -v; mosquitto_sub -h localhost -t "test"`  
`mosquitto_pub -h localhost -t "test" -m "hi"`  
## TLS/SSL mutual authentication
* I used this [guide](https://medium.com/himinds/mqtt-broker-with-secure-tls-communication-on-ubuntu-18-04-lts-and-an-esp32-mqtt-client-5c25fd7afe67) as a reference.
* first, create your certificates by running this script(read and replace, sudo chmod +x):
```
#!/bin/bash

IP="YOUR_WIFI_BRIDGE_IP"
SUBJECT_CA="/C=DE/ST=Stockholm/L=Stockholm/O=XXX/OU=CA/CN=$IP"
SUBJECT_SERVER="/C=DE/ST=CITY/L=LAND/O=XXX/OU=Server/CN=$IP"
SUBJECT_CLIENT="/C=DE/ST=CITY/L=LAND/O=XXX/OU=Client/CN=$IP"

function generate_CA () {
   echo "$SUBJECT_CA"
   openssl req -x509 -nodes -sha256 -newkey rsa:2048 -subj "$SUBJECT_CA"  -days 365 -keyout ca.key -out ca.crt
}

function generate_server () {
   echo "$SUBJECT_SERVER"
   openssl req -nodes -sha256 -new -subj "$SUBJECT_SERVER" -keyout server.key -out server.csr
   openssl x509 -req -sha256 -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365
}

function generate_client () {
   echo "$SUBJECT_CLIENT"
   openssl req -new -nodes -sha256 -subj "$SUBJECT_CLIENT" -out client.csr -keyout client.key 
   openssl x509 -req -sha256 -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out client.crt -days 365
}

function copy_keys_to_broker () {
   sudo cp ca.crt /etc/mosquitto/certs/
   sudo cp server.crt /etc/mosquitto/certs/
   sudo cp server.key /etc/mosquitto/certs/
}

generate_CA
generate_server
generate_client
copy_keys_to_broker
```
* `chmod` if necessary. add the following to our mosquitto userconf.conf:
```
port 8883
bind_address WIFI_ADAPTER_IP

#listener 8883 if using listener instead of port. mosquitto will listen on 1883 and 8883
cafile /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key
require_certificate true
use_identity_as_username true
```  
* restart the service. `sudo systemctl start/stop mosquitto` and test your configuration  
`sudo tail -f /var/log/mosquitto/mosquitto.log`  
`sudo mosquitto_sub -h BROKER_IP -t "#" -p 8883 -d --cert client.crt --key client.key --cafile ca.crt`  
`mosquitto_pub -h BROKER_IP -t "/topic/qos0" -m "respond" -p 8883 -d --cert client.crt --key client.key --cafile ca.crt `  
* copy the client.crt, client.key and ca.crt to your ESP32 Project folder.  
## TODO
* sophisticated settings, eg. QOS Settings, staticIP/Portforwarding
## Problems
* you might need to restart your network-adapter after connecting to the ESP32:  
`sudo ifconfig enp0s8 down; sudo ifconfig enp0s8 up//replace with wifi-bridge-adapter`  
* don't forget to set rwx permissions if needed (sudo chmod ugoa-+=rwx)
