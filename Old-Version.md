# Old Release

## v1

Do you not want to take part on new version. Checkout git code before v2.

View old readme here https://github.com/fbacker/broadlink-mqtt-bridge/blob/32128196a1b185520e25d2284554f018e39d4e2a/README.md

### Install

Checkout git repository and revert back to old version. Then install npm packages.

```bash
// Checkout latest commit before v2
git clone https://github.com/fbacker/broadlink-mqtt-bridge.git
cd broadlink-mqtt-bridge
git checkout --detach 32128196a1b185520e25d2284554f018e39d4e2a
npm install
```

### Boot

Install boot script.

```bash
// fix boot script
sudo cp /srv/openhab2-conf/broadlink-mqtt-bridge/installers/boot/broadlinkbridge.service /etc/systemd/system/
sudo chmod +x /etc/systemd/system/broadlinkbridge.service
sudo systemctl daemon-reload
sudo systemctl restart broadlinkbridge.service
```

## v2

Do you not want to take part on new version. Checkout git code before v3.

View old readme here https://github.com/fbacker/broadlink-mqtt-bridge/blob/4965bd2bd0c34a376a689dd15c6756af4ffa8274/README.md

### Install

Checkout git repository and revert back to old version. Then install npm packages.

```bash
// Checkout latest commit before v2
git clone https://github.com/fbacker/broadlink-mqtt-bridge.git
cd broadlink-mqtt-bridge
git checkout --detach 4965bd2bd0c34a376a689dd15c6756af4ffa8274
npm install
```

### Boot

Install boot script.

```bash
// fix boot script
sudo cp /srv/openhab2-conf/broadlink-mqtt-bridge/installers/boot/broadlinkbridge.service /etc/systemd/system/
sudo chmod +x /etc/systemd/system/broadlinkbridge.service
sudo systemctl daemon-reload
sudo systemctl restart broadlinkbridge.service
```
