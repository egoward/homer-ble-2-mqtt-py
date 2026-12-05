> **Superseded:** this has been replaced by a Go version, [homer-ble-2-mqtt-go](https://github.com/House-Edonica/homer-ble-2-mqtt-go), which uses the same topics and payloads but much less CPU. It talks to the Bluetooth controller directly instead of going through BlueZ/D-Bus, and only republishes a device when its data changes (or once a minute). This Python version is no longer maintained.

# What is it?

Simple python script that listens to BLE packets and relays them onto MQTT.

Learning async python project so probably terrible.  Mainly shared  so I can pull it onto devices at home without permissions faff.

Designed to run on random devices around the house so BLE range for temperature / humidity sensors isn't a problm.  Decoding the weird data formats can be done elsewhere.

# Considerations

We're just relaying one bus to another but that's a bit interesting from a privacy standpoint given anyone's data can show up.

If the messages are going to go further or be persisted messages, you need to whitelist device IDs or you're probably breaking data protection laws.

# How do you use it?

Clone the repo and run the setup script to create a virtual environment and install dependencies:

```
git clone https://github.com/egoward/homer-ble-2-mqtt-py.git
cd homer-ble-2-mqtt-py
bash setup.sh
```

Change the MQTT connection parameters in `ble2mqtt.py` to ones that work for you.

On a pi (or similar device), give your user access to bluetooth:
```
sudo usermod -a -G bluetooth me
sudo systemctl restart bluetooth
sudo systemctl restart dbus
```


And/or installation as a service (which runs as root).  `setup.sh` generates `ble2mqtt.service` with the correct paths for your installation automatically, so run it before copying the service file:
```
sudo cp ble2mqtt.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable ble2mqtt.service
sudo systemctl start ble2mqtt.service
 ```
