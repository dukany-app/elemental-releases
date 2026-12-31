# Elemental

Live wallpapers for Windows 11, made for OLED displays, with a mode for IPS.

**[Download Elemental.exe](https://github.com/dukany-app/elemental-releases/releases/latest/download/Elemental.exe)** (2.9 MB)

![The Elemental window showing the Crystal list](images/window.png)

Fifty-one wallpapers in ten lists:

- **Elements**: Fire, Water, Air, Earth, Lightning, Ice, Magma, Metal, Light, Aether
- **Rain**: Downpour, Ripples, Beneath the Rain, Rain on Glass
- **Gale**, sharp wind: Jetstream, Black Tide, Cyclone, Windcutter
- **Inferno**, dark fire: Vengeance, Blackfire, Scorch, Firestorm
- **Crystal**, cut gems and ice: Amethyst, Emerald, Ruby, Sapphire, Diamond, Frost
- **Core**, one force with everything circling it: Wind, Smoke, Solar, Tempest
- **Meteorite**, meteor-iron patterns as future technology: Widmanstätten, Starmetal, Reactor, Meteor Shower, Starless Meteors
- **Hive**, hexagons and neon: Honeycomb, Neon Hive, Circuit, Overdrive
- **Relic**, machined light: Hard Light, Array, Monolith, Glyphs
- **Pixel**, big sharp pixel art: Torchlight, Night Peaks, Deep Mine, Neon Rain, Portal, Lava Falls

| | |
| --- | --- |
| ![Lightning](images/Lightning.png) | ![Beneath the Rain](images/BeneaththeRain.png) |
| ![Amethyst](images/Amethyst.png) | ![Emerald](images/Emerald.png) |
| ![Wind Core](images/WindCore.png) | ![Solar Core](images/SolarCore.png) |
| ![Vengeance](images/Vengeance.png) | ![Black Tide](images/BlackTide.png) |
| ![Reactor](images/Reactor.png) | ![Widmanstätten](images/Widmanstatten.png) |
| ![Torchlight](images/Torchlight.png) | ![Neon Rain](images/NeonRain.png) |

## Playlist

Point at any wallpaper and press **+**. With two or more, they take turns every hour, or every 15 minutes, 30 minutes or 3 hours. Close the window and it keeps going.

![The playlist page](images/playlist.png)

## Compare quickly

Throw the window at the left edge of the screen, or press the arrow button at the top. It fades away and leaves a thin bar at the edge. Point at the bar and the window slides back out over whatever you are doing. Move away and it hides again. Drag it off the edge to make it a normal window.

Drag the bottom right corner to make the window bigger or smaller, use **Window size** in Settings, or press Ctrl with + or −.

## Two or more displays

Connect another display and the wallpaper continues onto it by itself, as one picture: what leaves one screen arrives on the next. To give each display its own picture instead, choose **Separate** in Settings.

## Resolution

Leave it on **Auto** and Elemental draws at the exact size of your display, whatever its shape. If the graphics chip is busy, Auto lowers the resolution a little before it ever lowers the frame rate, and raises it again when there is room. You can also choose a size yourself, up to twice the size of the display for the smoothest edges.

![The settings page](images/settings.png)

## Made for OLED

- Backgrounds are true black, so those pixels are off.
- Average light stays under 2.5% of a full white screen in every wallpaper at normal brightness.
- Objects sit in the exact middle, but they turn, their lights move, and the picture drifts by half a percent, so the load is shared between pixels.

## On an IPS or other LCD display

Choose **IPS** under **Screen type** in Settings. LCD screens cannot show true black, so every wallpaper gets a deep background colour of its own, with brighter light and richer colour. The slow drift that protects OLED is switched off.

## Light on your PC

- Drawn live by the graphics chip at 120 frames per second, with Auto adjusting itself for integrated graphics. On displays that cannot divide evenly into 120, it uses the nearest smooth rate. You can also choose 30, 60 or the most your display can show.
- On battery it changes to 30 frames per second by itself. In Settings you can choose full speed or a still picture instead.
- Stops drawing when windows cover the desktop, when the PC is locked and when the display is off.
- Ignores the mouse and keyboard. Your desktop icons work as usual.

## Install

1. Download and open `Elemental.exe`. It installs for your account only and needs no administrator rights.
2. Windows may say it does not recognise the app, because it is new and not code-signed. Choose **More info**, then **Run anyway**.
3. Pick a wallpaper. Later, open Elemental from the tray or the Start menu.

Needs Windows 11 version 24H2 or later and a Direct3D 11 graphics card.

## Updates

Elemental asks GitHub once a day whether there is a new version, and shows an **Update** button when there is. Each download is checked against the SHA-256 that GitHub publishes. Nothing else is sent anywhere.

To remove it, use **Settings > Apps > Installed apps**. Your normal wallpaper comes back.

© 2026 Elemental. Free to download and use. The source code is not public.
