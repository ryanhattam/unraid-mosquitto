# unraid-mosquitto

A clean, working [Eclipse Mosquitto](https://mosquitto.org) MQTT v2 broker for Unraid.

Wraps the official `eclipse-mosquitto:2` image with a smart entrypoint that auto-generates a valid `mosquitto.conf` on first run — no manual config editing required to get started.

---

## Installation

### Option A — Community Apps feed (easiest)

1. In Unraid, open **Apps** → **Settings** (top right cog)
2. Under **"Extra feed URLs"**, add:
   ```
   https://raw.githubusercontent.com/ryanhattam/unraid-mosquitto/main/mosquitto.xml
   ```
3. Save, go back to **Apps**, search for **Mosquitto**
4. Click Install and configure the options below

### Option B — Docker template URL

1. In Unraid, open the **Docker** tab
2. Click **Add Container**
3. At the top, paste the template URL into the **Template** field:
   ```
   https://raw.githubusercontent.com/ryanhattam/unraid-mosquitto/main/mosquitto.xml
   ```
4. The form will populate automatically — adjust settings as needed and click **Apply**

---

## Settings

These are configured in the Unraid UI before first run. After first run, `mosquitto.conf` is written to your config path and can be edited directly for advanced options.

| Setting | Default | Description |
|---|---|---|
| Allow Anonymous Access | `true` | Allow clients without credentials. Set to `false` to require username/password. |
| Enable WebSockets | `true` | Enables MQTT over WebSockets on port 9001. Required for browser-based clients (e.g. Node-RED). |
| Enable Logging | `true` | Writes logs to `/mosquitto/log/mosquitto.log` and Docker log output. |
| MQTT Port | `1883` | Standard MQTT port. |
| WebSockets Port | `9001` | WebSockets port. Only active if Enable WebSockets is `true`. |
| Config Path | `/mnt/user/appdata/mosquitto/config` | Stores `mosquitto.conf` and `passwd`. |
| Data Path | `/mnt/user/appdata/mosquitto/data` | Persistent message store. |
| Log Path | `/mnt/user/appdata/mosquitto/log` | Log file location. |

> **Note:** Settings only apply on first run. To re-generate the config from settings, delete `mosquitto.conf` from the config path and restart the container.

---

## Adding MQTT Users

By default the broker starts with anonymous access enabled. To require authentication:

**Step 1 — Enable auth in the config**

Edit `/mnt/user/appdata/mosquitto/config/mosquitto.conf` and update the authentication section:

```
allow_anonymous false
password_file /mosquitto/config/passwd
```

**Step 2 — Add your first user**

```bash
docker exec -it Mosquitto mosquitto_passwd -c /mosquitto/config/passwd YOUR_USERNAME
```

> `-c` creates the passwd file. Only use it for the first user — it overwrites the file if run again.

**Step 3 — Add additional users**

```bash
docker exec -it Mosquitto mosquitto_passwd /mosquitto/config/passwd ANOTHER_USER
```

**Step 4 — Restart the container**

```bash
docker restart Mosquitto
```

### Other user management commands

```bash
# Delete a user
docker exec -it Mosquitto mosquitto_passwd -D /mosquitto/config/passwd USERNAME

# Change a user's password
docker exec -it Mosquitto mosquitto_passwd /mosquitto/config/passwd USERNAME
```

---

## Migrating from the Home Assistant Mosquitto Add-on

If you're moving from the HA Mosquitto add-on, you can copy the existing passwd file directly rather than recreating all your users:

```bash
cp /usr/share/hassio/addons/data/core_mosquitto/passwd \
   /mnt/user/appdata/mosquitto/config/passwd
```

Then update your Home Assistant MQTT integration:
**Settings → Integrations → MQTT → Configure**
- Broker: your Unraid IP (e.g. `192.168.1.x`)
- Port: `1883`
- Username/password: unchanged

---

## Network Mode

The default network mode is **Bridge** with port mapping, which works for most setups.

If IoT devices use **mDNS or multicast discovery** and can't find the broker, switch to **Host** mode:
1. Unraid Docker tab → click the Mosquitto container → **Edit**
2. Change **Network Type** to `Host`
3. Remove the port mappings (not needed in host mode)
4. Apply and restart

---

## Advanced Configuration

After first run, `mosquitto.conf` is a standard Mosquitto config file and supports all upstream options. See the [full reference](https://mosquitto.org/man/mosquitto-conf-5.html).

To apply config changes, restart the container:
```bash
docker restart Mosquitto
```
