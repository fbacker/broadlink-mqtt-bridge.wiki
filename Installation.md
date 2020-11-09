There is a couple of ways to get the service to work.

- [RPI Auto](#Raspberry-PI-AutoInstaller)
- [Manual](#Manually)
- [Docker](#docker)

## Raspberry PI AutoInstaller

Auto install new or upgrade the project to latest version. You will have the option to allow auto startup at boot.

```bash
# Go to folder where to install, e.g. home directory
# This will create and install in ~/broadlink-mqtt-bridge
cd ~/

# Run on RPI
bash -c "$(curl -sL https://raw.githubusercontent.com/fbacker/broadlink-mqtt-bridge/master/installers/raspberry.sh)"

#ISSUES? Run above with 'sudo'
```

If auto startup is installed you can control the service with:

```js
// Start
sudo service broadlinkbridge start
// Stop
sudo service broadlinkbridge stop
// Restart
sudo service broadlinkbridge restart
// Status
sudo service broadlinkbridge status
```

## Manually

You can manually install the service and run it on any device.

```js
// install
cd /srv/openhab2-conf/
git clone https://github.com/fbacker/broadlink-mqtt-bridge.git
cd broadlink-mqtt-bridge
npm install

// run it
npm run production
```

Upgrade to latest version

```js
// To upgrade to latest version
git pull
npm install
// restart service
```

Autostart on linux

```js
crontab -e
@reboot cd /path-to-service/broadlink-mqtt-bridge && npm run production < /dev/null &
```

## Docker

Running a docker is simple and clutter free. Add path for config and commands. Running as host will use the computers port 3000, 3001.

```bash
#Volume /config : folder with a local.json configuration file
#Volume /commands : folder with commands
docker run --network=host \
  -v "$PWD/config:/config" \
  -v "$PWD/commands:/commands" \
  fbacker/broadlink-mqtt-bridge
```

### Docker Compose

```yml
version: "3.7"
services:
  broadlink-mqtt-bridge:
    image: "fbacker/broadlink-mqtt-bridge"
    restart: always
    network_mode: host
    volumes:
      - "$PWD/config:/config"
      - "$PWD/commands:/commands"
```
