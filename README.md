[![Download Latest Release](https://img.shields.io/github/v/release/GangstaTeam/GangstaGraphics?display_name=release&label=Download%20Latest%20Release&color=21ABC7)](https://github.com/GangstaTeam/GangstaGraphics/releases/latest/download/GangstaGraphics.asi)
[![Downloads](https://img.shields.io/github/downloads/GangstaTeam/GangstaGraphics/total?label=Total%20Downloads&color=ED1459)](#)
[![Latest Downloads](https://img.shields.io/github/downloads/GangstaTeam/GangstaGraphics/latest/total?color=ED1459&label=Latest%20Downloads)](#)

[![LOGO](Files/logo.png)](#)

Modern graphics for v1.00.2: Direct3D 11 renderer with real sun shadows from every object, ambient occlusion, sky light, relief on bricks, stone and asphalt, street lamps and car lights that light up everything around them, bloom, colour grade and sharper world textures.

![GangstaGraphics at night](Files/night.jpg)
![Little Havana street](Files/street.jpg)
![Trailer park](Files/trailers.jpg)
![Hotel street](Files/hotel.jpg)
![Mansion garden](Files/mansion.jpg)
![Mansion office](Files/office.jpg)
![Nightclub](Files/club.jpg)
![Restaurant](Files/restaurant.jpg)

## Installation
1. Download [Simple ASI Loader (vorbisfile.dll)](https://github.com/sneakyevil/SimpleASILoader/releases/download/vorbisfile/vorbisfile.dll).
2. Rename `vorbisfile.dll` to `vorbisfile_original.dll` inside game folder.
3. Place Simple ASI Loader (vorbisfile.dll) in game folder.
4. Download latest build of [GangstaGraphics.asi](https://github.com/GangstaTeam/GangstaGraphics/releases/latest/download/GangstaGraphics.asi).
5. Place asi file in game folder or plugins folder.
- If you get error that you're using wrong executable you can try [download v1.00.2 executable](https://mega.nz/file/3CRi2B5A#jL8v6fhbSQrnctYppNIXzozoV9yFVOTsUUssJWODb5g), if that causes game to crash you should download the (Full RIP patched to v1.00.2) from abandonware.
- Needs a Direct3D 11 graphics card. Remove other `d3d9.dll` wrappers from the game folder.

## Settings
`plugins\GangstaGraphics\GangstaGraphics.ini` is created on first start: shadows, ambient occlusion, sky light, relief, lamp and car lights, bloom, colours and textures. The numpad keys switch each effect on and off while playing, Ctrl+Shift+P the lamp and car lights.

If you already had an ini, add these lines under `[Lighting]` to tune the lights:
```ini
PointLightStrength=1.0
PointLightHighlights=1.0
```

If something goes wrong, open an issue with your `plugins\GangstaGraphics\GangstaGraphics.log`.
