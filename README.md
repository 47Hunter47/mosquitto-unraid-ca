# Mosquitto — Unraid Community App

Unraid Community App template for [Eclipse Mosquitto 2.x](https://mosquitto.org/) (official `eclipse-mosquitto:2` image).

## Why

The existing `spants/mqtt` Community App is based on Mosquitto **1.x** and has not been updated since 2020:

- Mosquitto 2.x writes persistent database format **v6**; the 1.x image cannot read it (`Unsupported persistent database format version 6 (need version 3)`), so existing data folders break the old template.
- Modern Home Assistant requires **MQTT protocol 5**, which 1.x does not support.

`cmccambridge/mosquitto-unraid` is more recent but ships a **custom image** that has not been rebuilt since 2024-11 (frozen at Mosquitto 2.0.20). This template uses the **official `eclipse-mosquitto` image**, which is continuously updated upstream, with a minimal Unraid layout on top: host networking and a single `/config` folder.

This template runs the official 2.x image with a standard `/config` layout and host networking.

## Setup

1. Add the container from Community Apps (or from the template in this repo).
2. Create the broker config on first start, e.g. `/mnt/user/appdata/Mosquitto/mosquitto.conf`:

   ```
   listener 1883
   allow_anonymous false
   password_file /config/passwords.mqtt
   persistence true
   persistence_location /config/data/
   ```

3. Add a user (appends to the existing file — never use `-c` on the live file, it wipes other users):

   ```
   docker run --rm --entrypoint sh eclipse-mosquitto:2 -c "mosquitto_passwd -b -c /tmp/pw iotuser 'your-password' >/dev/null 2>&1; cat /tmp/pw" >> /mnt/user/appdata/Mosquitto/passwords.mqtt
   chown 1883:1883 /mnt/user/appdata/Mosquitto/passwords.mqtt && chmod 600 /mnt/user/appdata/Mosquitto/passwords.mqtt
   ```

4. Restart the container: `docker restart Mosquitto` (the broker only re-reads the password file on restart).

   Remove a user: `sed -i '/^iotuser:/d' /mnt/user/appdata/Mosquitto/passwords.mqtt && docker restart Mosquitto`

## Notes

- Host networking: the broker listens directly on the Unraid host IP (port 1883 by default).
- The default data folder is `/mnt/user/appdata/Mosquitto` (changeable in the template).
- Support: [GitHub issues](https://github.com/47Hunter47/mosquitto-unraid-ca/issues)

## License

[MIT](LICENSE)
