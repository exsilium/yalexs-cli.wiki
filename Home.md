# Getting started

## Prerequisites

- Ensure your Yale Lock is operational and integrated with Yale Home via [ConnectX Wi-Fi Bridge](https://www.yalehome.com/it/en/products/smart-security-ecosystem/smart-accessories/connectx-wi-fi-bridge)
- Install [Home Assistant](https://www.home-assistant.io) in a Virtual Machine, and configure Yale Home integration. This will require the use of Yale Cloud authentication via Nabu Casa. NB! ⚠️ Make sure to use a separate account from your daily driver account to avoid key rotations!

Use Home Assistant Terminal & SSH integration to retrieve the access tokens stored in Home Assistant:
```
# Go to HA's config storage
cd /mnt/data/supervisor/homeassistant/.storage

# Pull the Yale entry from config entries (this is where most integrations keep tokens)
# Show the whole data block for the yale config entry:
jq '.data.entries[] | select(.domain=="yale") | .data' core.config_entries
```
Once access tokens have been retrieved, the Home Assistant server can be powered off and further interactions with the Yale Cloud can be done directly using yalexs-cli.

## Setup of yalexs-cli

Setup Python Virtual Environment and install dependencies:
- `python -m venv .venv`
- `source .venv/bin/activate`
- `pip install -e ".[dev]"`

Seed the settings with access tokens
```
./yalexs-cli.py auth seed \
--access "<ACCESS_TOKEN>" \
--refresh "<REFRESH_TOKEN>" \
--expires-at 1765028565.57 \
--brand YALE_GLOBAL
```

### Retrieve the locks
- `./yalexs-cli.py locks`

### Check the status of the lock
- `./yalexs-cli.py status <LOCK_ID>`

### Retrieve offline key
- `./yalexs-cli.py offline-keys --brand YALE_GLOBAL <LOCK_ID>`

### Direct offline commands
- `./yalexs-cli.py status-ble [--index <INDEX> | --serial <SERIAL>]`
- `./yalexs-cli.py lock-ble [--index <INDEX> | --serial <SERIAL>]`
- `./yalexs-cli.py unlock-ble [--index <INDEX> | --serial <SERIAL>]`
- `./yalexs-cli.py passive-ble [--index <INDEX> | --serial <SERIAL>]`

# Planned integrations [TODO]
Personally motivated to achieve the following

### Integration with Ubiquiti Access
A small Raspberry Pi 2 W setup that can be integrated to and powered from Ubiquiti's [UA-Hub-Door](https://techspecs.ui.com/unifi/door-access/ua-hub-door).

### Integration with Homebridge
The same Raspberry Pi 2 W can be potentially be controlled via Wifi interface, creating integration point with HomeKit and [Homebridge](https://homebridge.io). There are pre-existing plugins that can be potentially be used:
- [homebridge-http-lock-mechanism](https://github.com/phenotypic/homebridge-http-lock-mechanism)
- [homebridge-http-battery-soc](https://github.com/PR77/homebridge-http-battery-soc)