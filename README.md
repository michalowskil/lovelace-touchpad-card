[![Forum](https://img.shields.io/badge/dynamic/json?style=flat&label=Forum&color=41BDF5&logo=homeassistant&logoColor=white&suffix=%20posts&url=https://community.home-assistant.io/t/lovelace-touchpad-card-for-home-assistant-windows-os-touchpad/966857.json&query=$.posts_count)](https://community.home-assistant.io/t/lovelace-touchpad-card-for-home-assistant-windows-os-touchpad/966857)
[![GitHub Discussions](https://img.shields.io/github/discussions/michalowskil/lovelace-touchpad-card?logo=github&logoColor=white&label=Discussions)](https://github.com/michalowskil/lovelace-touchpad-card/discussions)
[![touchpad-card.js downloads](https://img.shields.io/github/downloads/michalowskil/lovelace-touchpad-card/touchpad-card.js?label=Downloads&logo=github)](https://github.com/michalowskil/lovelace-touchpad-card/releases)
[![Latest downloads](https://img.shields.io/github/downloads/michalowskil/lovelace-touchpad-card/latest/touchpad-card.js?label=Latest%20downloads&logo=github)](https://github.com/michalowskil/lovelace-touchpad-card/releases/latest)

# Lovelace Touchpad Card

Control your MS Windows PC, LG webOS TV, or Home Assistant entities with a touchpad, keyboard, volume controls, and configurable actions.

If you like this project, please consider giving it a ⭐ on GitHub: [![Star on GitHub](https://img.shields.io/github/stars/michalowskil/lovelace-touchpad-card.svg?style=social)](https://github.com/michalowskil/lovelace-touchpad-card)

## Features

- Touchpad control for MS Windows or LG webOS, including pointer movement, clicks, scrolling, and drag/select.
- Keyboard panel, volume controls, speed presets, lock mode, fullscreen mode, and optional app/action shortcut launcher.
- Device gesture controls plus a Home Assistant only profile for `perform-action` gestures without a WebSocket backend.
- Multi-device support with per-device/view UI state.
- LAN or remote WebSocket connection with `ws://` or `wss://`.

## Installation

Choose one installation method, via [HACS](https://www.hacs.xyz/docs/use/download/download/) or manually.

HACS is built into Home Assistant as the Marketplace (**Settings → Marketplace**), starting with 2026.11. [What this means for you](https://www.hacs.xyz/docs/marketplace/).

### HACS/Marketplace

1. In HACS/Marketplace use the search bar and type **Lovelace Touchpad Card**.
2. Install the card.
3. Reload browser cache if needed.

### Manual

1. Download `touchpad-card.js` from the latest release and place it under  
   `config/www/touchpad-card/touchpad-card.js`.
2. Add a resource in **Edit Dashboard → ⋮ → Manage resources**:  
   `/local/touchpad-card/touchpad-card.js` (type: **JavaScript module**).
3. Hard refresh the browser.

## Usage
Add the card in the UI and configure everything from the visual editor.

## Windows server

1. Download `touchpad-server.exe` from the [latest release](https://github.com/michalowskil/lovelace-touchpad-card/releases/latest) on GitHub.
2. Run `touchpad-server.exe`.
   - Starts directly in the system tray. Click the tray icon (or use the first menu item) to show/hide the log window. Closing/minimizing that window only hides it; the server keeps running.
   - SmartScreen may show ```Windows protected your PC``` because the file is unsigned. Click **More info** → **Run anyway**, or build from source yourself if you prefer.
   - Host and port are optional; defaults are `0.0.0.0` and `8765`. To override them, run for example: `touchpad-server.exe --host 0.0.0.0 --port 8765`.
3. Allow it through Windows Firewall on first run so the card can connect.
4. To auto-start, place a shortcut to `touchpad-server.exe` in Startup or create a scheduled task.
5. Logs are written to `touchpad-server.log` next to the executable. Use the tray icon to view them live.

## webOS Bridge
### Home Assistant Add-On

1. In Home Assistant, go to Settings -> Apps -> Install app, open the three-dot menu, choose Repositories, and add:  
   `https://github.com/michalowskil/lovelace-touchpad-card`
2. Install **webOS Pointer Bridge** from the Add-On list.
3. Open the Add-On configuration and list your TVs. Example:

   ```yaml
   tvs:
     - name: livingroom
       host: 192.168.0.129
       listen_port: 8777
       tv_port: 3001
       use_ssl: true
     - name: bedroom
       host: 192.168.0.6
       listen_port: 8778
       use_ssl: true
   ```

   - `listen_port` is where the Lovelace card connects. The Add-On runs in host network, so use your HA host IP.
   - Client keys are stored per TV in `/data/keys/<name>.json` and survive restarts.
   - `origin` is optional; leave it unset/empty unless your TV rejects the default. If needed, set it to `https://www.lge.com`, or to `""` to send no Origin header.
4. Start the Add-On and enable **Start on boot** and **Watchdog** if desired.
5. In each touchpad card set `wsUrl` to the matching port (for example `ws://homeassistant.local:8777`).

### Standalone Container

If you do not use Home Assistant Supervisor, run the webOS Pointer Bridge as a
Docker or Podman container. The image is available as `latest` and as a version
number, for example `0.4.1`:

```text
ghcr.io/michalowskil/lovelace-touchpad-card/webos-pointer-bridge:latest
```

1. Create a file named `options.yaml` just like the Add-On configuration. Example: 

   ```yaml
   tvs:
     - name: livingroom
       host: 192.168.0.129
       listen_port: 8777
       tv_port: 3001
       use_ssl: true
   ```

   Add more entries to the `tvs` array for additional TVs. Each TV must use a
   different `listen_port`. YAML files with either `.yaml` or `.yml` extensions
   are supported, and JSON files are read directly without conversion. The
   standalone image defaults to `OPTIONS_PATH=/config/options.yaml`; to use JSON,
   set `-e OPTIONS_PATH=/config/options.json` and mount that file instead.
2. Start the container and persist its pairing keys:

   ```sh
   docker run -d \
     --name webos-pointer-bridge \
     --restart unless-stopped \
     -p 8777:8777 \
     -v "$(pwd)/options.yaml:/config/options.yaml:ro" \
     -v webos-pointer-bridge-data:/data \
     -e OPTIONS_PATH=/config/options.yaml \
     -e KEYS_DIR=/data/keys \
     ghcr.io/michalowskil/lovelace-touchpad-card/webos-pointer-bridge:latest
   ```

   Publish one `-p HOST_PORT:CONTAINER_PORT` mapping for every configured
   `listen_port`. The container can make outgoing connections to the TVs
   through its normal Docker network; the WebSocket ports still need to be
   published.

   As an alternative, save this as `compose.yaml` next to `options.yaml`:

   ```yaml
   services:
      webos-pointer-bridge:
        image: ghcr.io/michalowskil/lovelace-touchpad-card/webos-pointer-bridge:latest
        container_name: webos-pointer-bridge
        restart: unless-stopped
        ports:
          - "8777:8777"
        volumes:
          - ./options.yaml:/config/options.yaml:ro
          - webos-pointer-bridge-data:/data
        environment:
          OPTIONS_PATH=/config/options.yaml # Default value, override if want to use a different file name or JSON.
          KEYS_DIR=/data/keys # Default value, override if want to use a different path.
       
   volumes:
     webos-pointer-bridge-data:
   ```

   Start it with:

   ```sh
   docker compose up -d
   ```

   Add one `HOST_PORT:CONTAINER_PORT` entry for every additional TV
   `listen_port`.
3. Follow the pairing prompt on the TV, then set the card's `wsUrl` to the
   container host and the matching port (for example
   `ws://docker-host:8777`). Use `docker logs -f webos-pointer-bridge` to
   monitor the bridge.

The same image supports `linux/amd64` and `linux/arm64`. To pin a version,
replace `latest` with a version number, for example `0.4.1`.

## Gesture Mode

Enable **Show gesture mode button** in the card editor to show a gesture toggle on the touchpad. When the toggle is active, the touchpad stops moving the cursor and instead sends the configured gesture actions.

Default mappings are:

- Swipe left/right/up/down: matching arrow keys.
- Tap: Enter / OK.
- Double tap: disabled.
- Hold: Back on LG webOS, Escape on MS Windows.
- Two-finger tap and two-finger swipe left/right/up/down: disabled.

Each gesture can be changed in the editor. Available actions include arrows, Enter/OK, Escape, Home/End, Page Up/Page Down, and volume actions. LG webOS also exposes Back, Power, and Settings. Use **Reverse swipe directions** if your TV/app navigation feels inverted; this also applies to two-finger swipes. Configuring **Double tap** delays **Tap** by the double tap window so the card can tell whether a second tap follows.

## Home Assistant gesture mode

Enable **Show Home Assistant gesture mode button** in the **Home Assistant gesture controls** editor section to add a second gesture toggle. This mode uses the same swipe/tap/double-tap/hold/two-finger detection, but executes the configured Home Assistant/Lovelace action instead of sending keys to the PC/TV backend.

Set **Controls profile** to **Home Assistant only** when the card should not connect to a Windows or LG webOS backend. In that profile `wsUrl` is not required, the touchpad surface directly runs the configured Home Assistant gestures, device-only tuning is hidden, status text is hidden, and **LOCK** remains available so mobile users can scroll the Home Assistant dashboard instead of triggering gestures.

Each gesture uses Home Assistant's UI action selector, so you can configure service/action calls with targets and data from the visual editor. The saved YAML uses `ha_gesture_mode`:

```yaml
ha_gesture_mode:
  show_button: true
  tap:
    action: perform-action
    perform_action: light.toggle
    target:
      entity_id: light.living_room
  hold:
    action: perform-action
    perform_action: script.turn_on
    target:
      entity_id: script.movie_mode
```

Example for an Apple TV remote entity:

```yaml
controls_profile: home_assistant
ha_gesture_mode:
  tap:
    action: perform-action
    perform_action: remote.send_command
    target:
      entity_id: remote.apple_tv
    data:
      command: select
  swipe_left:
    action: perform-action
    perform_action: remote.send_command
    target:
      entity_id: remote.apple_tv
    data:
      command: left
```

Example for an Android TV Remote / Google TV remote entity:

```yaml
controls_profile: home_assistant
ha_gesture_mode:
  tap:
    action: perform-action
    perform_action: remote.send_command
    target:
      entity_id: remote.living_room_tv
    data:
      command: DPAD_CENTER
  swipe_left:
    action: perform-action
    perform_action: remote.send_command
    target:
      entity_id: remote.living_room_tv
    data:
      command: DPAD_LEFT
```

## Audio controls

Enable **Show audio icons** in the **Audio controls** editor section to show Volume up, Volume down, and Mute buttons on the touchpad. With **Audio button actions** set to **Device volume controls**, the buttons send volume commands to the selected MS Windows or LG webOS backend.

Switch **Audio button actions** to **Home Assistant actions** to configure separate Tap and Hold actions for each audio button with Home Assistant's UI action selector. The saved YAML uses `audio_controls`:

```yaml
audio_controls:
  mode: home_assistant
  volume_up:
    tap:
      action: perform-action
      perform_action: media_player.volume_up
      target:
        entity_id: media_player.living_room
    hold:
      action: perform-action
      perform_action: script.turn_on
      target:
        entity_id: script.audio_boost
  volume_down:
    tap:
      action: perform-action
      perform_action: media_player.volume_down
      target:
        entity_id: media_player.living_room
  volume_mute:
    tap:
      action: perform-action
      perform_action: media_player.volume_mute
      target:
        entity_id: media_player.living_room
      data:
        is_volume_muted: true
```

In **Home Assistant only** profile, audio buttons always use Home Assistant actions.

## App and action shortcuts

Enable **Show shortcut launcher** in the **App and action shortcuts** editor section. The card then shows a shortcut toggle next to the keyboard toggle when at least one shortcut is configured; tapping it shows or hides the shortcut bar below the touchpad surface.

In **LG webOS** profile, this section supports TV app shortcuts and Home Assistant action shortcuts in one ordered list. In **MS Windows** and **Home Assistant only** profiles, it shows only action shortcuts.

For webOS apps, the bridge can read the TV app list when the TV exposes it. Buttons for apps that are not installed are shown dimmed. If the TV cannot provide that list, the buttons stay clickable; a failed launch shows a short message and dims that app for the current session.

You can add webOS apps manually with **Add TV app**, or use **Add from TV** in the editor. **Add from TV** asks the configured bridge for the TV's installed app list. If the TV provides it, pick the apps you want to add; if it does not, keep using manual entries.

App IDs can vary between TV models, regions, or app version. Therefore, the card allows you to enter any app ID.

Each webOS app shortcut needs `type: webos_app`, `app_id`, and at least one visible value: `name` or `icon`. Action shortcuts use `type: action` and can have their own label and icon:

```yaml
show_shortcut_launcher: true
shortcuts:
  - name: YouTube
    type: webos_app
    app_id: youtube.leanback.v4
    icon: mdi:youtube
  - type: action
    name: Lights
    icon: mdi:lightbulb
    action:
      action: perform-action
      perform_action: light.toggle
      target:
        entity_id: light.living_room
  - type: webos_app
    app_id: spotify-beehive
    icon: mdi:spotify
```

`show_app_buttons`, `hide_app_launcher_after_launch`, `webos_apps`, and `action_shortcuts` remain supported as legacy YAML aliases. Use `shortcuts` when you want to control mixed TV app/action ordering.

## Remote access over HTTPS/WSS

If you open Home Assistant through HTTPS (for example DuckDNS + NGINX), do not use a plain `ws://...` URL in the card. Browsers treat that as mixed content: Home Assistant is secure, but the card opens an insecure WebSocket, so the page may show as **Not secure** and the connection may be blocked.

Both backends listen with plain WebSocket (`ws://`) on their local ports:

- Windows server: usually `ws://YOUR-PC-LAN-IP:8765`
- webOS Pointer Bridge Add-On: for example `ws://YOUR-HA-LAN-IP:8778`

To use either backend remotely, put it behind your existing HTTPS reverse proxy and connect to it with `wss://`.

Example with the **NGINX Home Assistant SSL proxy** Add-On:

1. In the NGINX Add-On configuration, enable custom config files:

   ```yaml
   customize:
     active: true
     default: nginx_proxy_default*.conf
     servers: nginx_proxy/*.conf
   ```

2. Create one config file per backend in Home Assistant. For example:

   ```text
   /share/nginx_proxy_default_touchpad-livingroom-tv.conf
   /share/nginx_proxy_default_touchpad-pc.conf
   ```

   The filename matters. Files matching `nginx_proxy_default*.conf` are added inside the existing Home Assistant HTTPS server, so they may contain `location` blocks. Files under `/share/nginx_proxy/*.conf` are for complete `server { ... }` blocks and will fail if you put only a `location` block there.

3. Put a matching `location` block in each file. The path after `location` is the public WebSocket path you will use in the card. `proxy_pass` points to the real backend inside your LAN.

   Example for a TV bridge running on your Home Assistant host:

   ```nginx
   location /touchpad-livingroom-tv {
       proxy_pass http://192.168.0.123:8778;
       proxy_http_version 1.1;

       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
       proxy_set_header Host $host;

       proxy_read_timeout 86400;
   }
   ```

4. Restart the NGINX Add-On.

5. In the touchpad card, use the HTTPS WebSocket URL that matches your `location` path:

   ```yaml
   wsUrl: wss://your-domain.duckdns.org/touchpad-livingroom-tv
   ```

For remote access, you only need to expose your HTTPS port (usually `443`) to the internet. Do not expose backend ports (for example `8765` or `8778`) directly unless you understand the risk: these WebSocket backends do not add their own login screen.

## Dim the screen

While this card is fullscreen, it can dim the phone screen after a period of inactivity. Touching the screen restores the previous brightness. Leaving fullscreen restores it as well. The option is off by default, experimental, and tested on the Home Assistant Companion app for Android only.

1. In the Companion app, open **Settings → Companion App → Manage sensors** and enable **Screen brightness**.
2. In the card options, enable **Dim the screen after inactivity while this card is fullscreen**. Set the idle time in seconds. An empty time uses 30 seconds.
3. Open the card in fullscreen and leave the screen untouched until that time passes.

The first time, Companion asks for permission to change system settings. It opens Android's **Modify system settings** page, not a dialog on the card. Allow the permission for Home Assistant, return to the card, enter fullscreen again, and wait for the idle time.

The card dims the phone that reports the screen brightness sensor, then restores that brightness. If more than one phone has this sensor enabled, the card does not guess and shows a message instead.

## Changelog
- **Card (frontend):** latest `v0.17.1` — see [CHANGELOG.md](CHANGELOG.md). 
  - **Highlights**: Installation instructions now cover HACS and Marketplace.
- **Windows Backend:** latest `v0.5.1` — see [backend/CHANGELOG.md](backend/CHANGELOG.md).
  - **Highlights**: Tray update checks now track the Windows backend version, so card-only releases do not notify Windows users.
- **webOS Bridge Backend (HA Add-On & Container):** latest `v0.4.4` — see [addon/webos-pointer-bridge/CHANGELOG.md](addon/webos-pointer-bridge/CHANGELOG.md).
  - **Highlights**: After a 2-3 second pause the card pointer stays on the full TV screen instead of alternating with a small clamped area.

## Screenshots

![card configuration](screenshots/editor1.png)
![card configuration](screenshots/editor2.png)
![card configuration](screenshots/editor3.png)
![card configuration](screenshots/editor4.png)
![tray and log](screenshots/tray-and-log.png)
