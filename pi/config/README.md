# Pi 4 configuration

Configuration files for the Raspberry Pi 4. These live outside the repo on the Pi; copies are kept here so the setup can be reproduced.

## websockets.conf

**What:** adds a WebSocket listener to Mosquitto on port 9001.
**Why:** browsers can't use plain MQTT (port 1883), so the dashboard connects to the broker over WebSockets instead.
**Goes in:** `/etc/mosquitto/conf.d/websockets.conf`

    sudo cp pi/config/websockets.conf /etc/mosquitto/conf.d/
    sudo systemctl restart mosquitto

## espresso-dashboard.service

**What:** a systemd service that runs the Flask dashboard.
**Why:** starts the dashboard automatically on boot and restarts it if it crashes, so the tablet works without anyone logging into the Pi.
**Goes in:** `/etc/systemd/system/espresso-dashboard.service`

    sudo cp pi/config/espresso-dashboard.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now espresso-dashboard
