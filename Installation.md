# Installation

There is a couple of ways to get the service to work.

- [RPI Auto](#Raspberry-PI-AutoInstaller)
- [Manual](#Manually)
- [Docker](#docker)

## Raspberry PI AutoInstaller

Auto install new or upgrade the project to latest version. You will have the option to allow auto startup at boot.

```bash
# Run on RPI
bash -c "$(curl -sL https://raw.githubusercontent.com/fbacker/broadlink-mqtt-bridge/master/installers/raspberry.sh)"

# Install location:
# /srv/openhab2-conf/broadlink-mqtt-bridge/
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
@reboot cd /srv/openhab2-conf/broadlink-mqtt-bridge && npm run production < /dev/null &
```

## Docker

Will be back. Anyone using this for home automation?
