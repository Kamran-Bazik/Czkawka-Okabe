# Czkawka-Okabe

An **unofficial** portable Windows build of **Krokiet**, the current program of the
[Czkawka](https://github.com/qarmin/czkawka) project (finds duplicate files, similar images and videos, empty
folders and more), with its command-line program `czkawka_cli`. Made from one pinned upstream commit:
`f9be31f586f9473a91b9fe3785b7ba76ddaecf44` (12.0.2).

This repo holds no upstream source, only the build recipe. Krokiet is GPL-3.0-only; the core library and
`czkawka_cli` are MIT; icons and sounds are CC BY 4.0. The full source of every build here is upstream at that commit
plus `okabe/okabe.patch` and `okabe/look.py`. Not affiliated with or endorsed by Czkawka, Krokiet or their author.

## Why Krokiet and not the Czkawka window

Upstream has retired the older GTK 4 program ("superseded by Krokiet") and asks everyone to switch.

## What is different from the official exe

- **Portable.** Settings are in `data\config` and the scan cache and log in `data\cache`, beside the exe. If that
  folder can't be written, the usual `%APPDATA%\Qarmin` and `%LOCALAPPDATA%\Qarmin` folders are used. The variables
  `CZKAWKA_CONFIG_PATH` and `CZKAWKA_CACHE_PATH` still work.
- **No Skia.** That renderer needs a prebuilt library downloaded during the build. OpenGL (default), DirectX/Vulkan
  (wgpu) and software drawing are included.
- The icon is added with Microsoft's `rc.exe`, not a downloaded tool.
- **Own name and logo colour**, so nobody takes it for the official program: the exe is `Krokiet-Okabe.exe`, and the
  llama on the icon and in the window is teal (#33D5CA) instead of white. The program's theme is as upstream made it.

The logo is by Rafał Mikrut (qarmin) and the Czkawka/Krokiet contributors, licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changed here: white areas recoloured to teal by
`okabe/look.py`. The licence texts are in `licenses`.

Upstream has no update check and no telemetry, so nothing had to be removed.

## Use

Unzip and run `Krokiet-Okabe.exe`. Settings and cache of an older build in the same folder are used as before (they are
in `data`); its `krokiet.exe` can then be deleted. It needs the Microsoft Visual C++ 2015-2022 runtime (x64). If the window is blank or broken, try one of the `.bat` files. The video tools need
`ffmpeg.exe` and `ffprobe.exe` beside the exe or in `PATH`. HEIC and AVIF photos are not supported by this build
(nor by the official Windows ones). The build is not code-signed, so SmartScreen warns.
