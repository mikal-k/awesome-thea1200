# awesome-thea1200

A community-maintained index of projects, modifications, accessories and resources for Retro Games Ltd.'s **THEA1200**.

This list focuses on the 2026 recreation, not the original Commodore Amiga 1200. General Amiga projects are included only when there is documented THEA1200 relevance.

Unofficial and independent. Listings are not endorsements or assurances of compatibility, safety or warranty coverage. Back up your own data and consult the project documentation before making changes.

## How to read this list

**Status** indicates the evidence available, not independent testing by this catalogue. **Installation** describes the primary installation method, not a guarantee of safety. USB softmods can run privileged code; internal flash and physical modifications require particular care.

Projects may appear in several sections, but are maintained once in [the YAML catalogue](data/projects.yaml). [Research candidates](CANDIDATES.md) are separate until their relevance is verified. See [contributing](CONTRIBUTING.md).

## Contents

- [Firmware & Operating Systems](#firmware)
- [Softmods & System Extensions](#softmods)
- [Frontends & Launchers](#frontends)
- [Amiga Distributions & Workbench](#distributions)
- [Configuration & Utilities](#tools)
- [Reverse Engineering & Recovery](#recovery)
- [Hardware — Internal Modifications & Alternative Boards](#hardware-internal)
- [Hardware — Networking & Storage Bridges](#hardware-network)
- [Hardware — Floppy Drives & Storage](#hardware-floppy)
- [Hardware — Audio & MIDI](#hardware-midi)
- [Hardware — Controllers & Input Devices](#hardware-input)
- [Guides & Documentation](#guides)
- [Compatibility Databases](#compatibility)
- [Community Resources](#community)

Catalogue: **33 unique entries** (including reference and community resources).

<a id="firmware"></a>
## Firmware & Operating Systems

- **[OverBerry](https://github.com/jattree/overberry)** — Replacement OS and bootloader with 64-bit Amiberry, a game library, per-title settings, save states and rewind. No public release yet. 
  *In development · Internal flash · checked 2026-12-28.*

<a id="softmods"></a>
## Softmods & System Extensions

- **[Amiga Game Manager](https://github.com/Alan-Mason/Amiga_Game_Manager)** — GPL-3.0 game launcher for WHDLoad and ADF collections, with cover art, favourites, saving and an optional Windows/macOS companion application. Tested on firmware 1.0.5. 
  *Beta · USB softmod · checked 2026-12-29.*
- **[FamiOS](https://www.radicadesign.com/famios/thea1200/)** — Modern AmigaOS 3.2 desktop with integrated applications, package management, RTG, OpenGL, USB MIDI and networking. Uses Pandory1200 without modifying stock firmware. Windows installer requires user-provided AmigaOS and Picasso96. Beta 0.5b tested on firmware 1.0. 
  *Beta · USB softmod · checked 2026-12-29.*
- **[OMEGA Carousel](https://retroshop.hilverda.eu/tools/omega-carousel/)** — Alternative host-side carousel for own games and demos; ADF-family formats, WHDLoad and CD32 images, the game lists of AmigaVision and AGS, 17 other systems, artwork, filtering and four save slots per game. Closed source, free download without games or commercial ROMs. Version 0.9.2 was tested by the author on one machine with firmware 1.0.5. Two players at the same time in an Amiga game is not supported yet. 
  *Beta · USB softmod · checked 2026-12-30.*
- **[Pandory1200](https://teampandory.itch.io/pandory1200)** — Removable USB softmod with RetroArch, newer Amiberry builds, Linux desktop, standalone emulators and network adapters. 
  *Available · USB softmod · checked 2026-12-28.*

<a id="frontends"></a>
## Frontends & Launchers

- **[Amiga Game Manager](https://github.com/Alan-Mason/Amiga_Game_Manager)** — GPL-3.0 game launcher for WHDLoad and ADF collections, with cover art, favourites, saving and an optional Windows/macOS companion application. Tested on firmware 1.0.5. 
  *Beta · USB softmod · checked 2026-12-29.*
- **[Amiga Rocket Launcher](https://github.com/benb-creator/AmigaRocketLauncher)** — Rust desktop launcher and USB preparation tool; an Amiga-side version targets THEA1200 Workbench. Real THEA1200 hardware testing is still pending. 
  *In development · USB configuration · checked 2026-12-28.*
- **[OMEGA Carousel](https://retroshop.hilverda.eu/tools/omega-carousel/)** — Alternative host-side carousel for own games and demos; ADF-family formats, WHDLoad and CD32 images, the game lists of AmigaVision and AGS, 17 other systems, artwork, filtering and four save slots per game. Closed source, free download without games or commercial ROMs. Version 0.9.2 was tested by the author on one machine with firmware 1.0.5. Two players at the same time in an Amiga game is not supported yet. 
  *Beta · USB softmod · checked 2026-12-30.*
- **[OverBerry](https://github.com/jattree/overberry)** — Replacement OS and bootloader with 64-bit Amiberry, a game library, per-title settings, save states and rewind. No public release yet. 
  *In development · Internal flash · checked 2026-12-28.*

<a id="distributions"></a>
## Amiga Distributions & Workbench

- **[Amiga Game Selector (AGS)](https://www.amigagameselector.co.uk/)** — Amiga-side game and demo selection environment. Version 3.1 includes a THEA1200 edition; the project's website and announcement are the reference points, not unofficial downloads. 
  *Available · Amiga environment · checked 2026-12-28.* [Source 1](https://www.retro32.com/blogs/articles/amiga-game-selector-for-the-a1200-is-out-now)
- **[FamiOS](https://www.radicadesign.com/famios/thea1200/)** — Modern AmigaOS 3.2 desktop with integrated applications, package management, RTG, OpenGL, USB MIDI and networking. Uses Pandory1200 without modifying stock firmware. Windows installer requires user-provided AmigaOS and Picasso96. Beta 0.5b tested on firmware 1.0. 
  *Beta · USB softmod · checked 2026-12-29.*
- **[Love Shack Network (LSN)](https://github.com/c2s6gdbty2-lang/love-shack-network/tree/main/amiga/thea1200)** — Reproducible networked Workbench 3.2.3 setup with RTG, Pandory-based Ethernet, SMB 3.1.1 file sharing, remote diagnostics and automated HDF deployment. Preserves stock firmware. 
  *Community report · Amiga environment · checked 2026-12-28.*

<a id="tools"></a>
## Configuration & Utilities

- **[Amiberry XML Builder](https://github.com/HoraceAndTheSpider/Amiberry-XML-Builder)** — Upstream WHDLoad game database; community members report using an updated database with stock THEA1200. Back up the original before replacing it. 
  *Community report · USB configuration · checked 2026-12-28.* [Source 1](https://www.reddit.com/r/TheA1200/comments/1yo90i7/psa_the_game_database_in_the_whdload_package_is/)
- **[Amiga Rocket Launcher](https://github.com/benb-creator/AmigaRocketLauncher)** — Rust desktop launcher and USB preparation tool; an Amiga-side version targets THEA1200 Workbench. Real THEA1200 hardware testing is still pending. 
  *In development · USB configuration · checked 2026-12-28.*
- **[THEA1200 Configurator & RTGPatch](https://github.com/RetroIsTheNewBlack/thea1200)** — Browser-based configuration generator, custom machine profiles, RTG patch and networking documentation. 
  *Available · USB configuration · checked 2026-12-28.*
- **[THEA1200 Real Floppy Drive](https://github.com/szkrawcz/thea1200-real-floppy)** — ADF/config launchers that boot a physical disk through FloppyBridge; tested with Greaseweazle V4.1. 
  *Available · USB configuration · checked 2026-12-28.*

<a id="recovery"></a>
## Reverse Engineering & Recovery

- **[THEA1200 logical NAND dump](https://github.com/DIYTechnologist/thea1200_dump)** — Read-only logical NAND extraction with U-Boot and a sacrificial USB drive. Requires UART access and deliberately overwrites the selected USB disk; not a full physical flash backup. 
  *Available · UART / low-level access · checked 2026-12-28.*

<a id="hardware-internal"></a>
## Hardware — Internal Modifications & Alternative Boards

- **[Internal floppy drive fitment (Dan Wood)](https://en.amigatronics.com/2026/12/12/dan-wood-thea1200-review-greaseweazle-floppy/)** — Demonstrated physical fit inside the case, and operation through Greaseweazle. A finished mounting bracket/eject mechanism was not established. 
  *Prototype · Open case · checked 2026-12-28.*
- **[THEA1200 as a USB keyboard](https://www.youtube.com/watch?v=3VT9J5oM-v4)** — Wolfgang Kierdorf demonstrates repurposing the built-in keyboard as a USB keyboard. A hardware modification; do not assume it is plug-and-play. 
  *Prototype · Open case · checked 2026-12-28.*
- **[TruMouse internal keyboard-to-USB adapter](https://trumouse.com/blog/)** — Proposed adapter to connect the integrated THEA1200 keyboard to a replacement Raspberry Pi; vendor lists it as coming soon. 
  *Announced · Open case · checked 2026-12-28.*

<a id="hardware-network"></a>
## Hardware — Networking & Storage Bridges

- **[AmigaBridge](https://github.com/gmartijn/AmigaBridge)** — Raspberry Pi Zero W/Zero 2 W network-to-USB storage bridge with SMB, optional FTP, a transfer queue and a web interface. Author announced it publicly and invited testing. 
  *Community report · External hardware · checked 2026-12-28.* [Source 1](https://www.reddit.com/r/TheA1200/comments/1yqh3k9/amigabridge_for_the_a1200/)
- **[AMIGANAS (ESP32 NAS streaming experiment)](https://www.reddit.com/r/TheA1200/comments/1ypw3pu/ive_managed_to_get_thea1200_loading_games/)** — Author demonstrates NAS-hosted floppy images streamed through an ESP32 presenting a USB device to the original carousel. Public release not established. 
  *Prototype · External hardware · checked 2026-12-28.*
- **[Love Shack Network (LSN)](https://github.com/c2s6gdbty2-lang/love-shack-network/tree/main/amiga/thea1200)** — Reproducible networked Workbench 3.2.3 setup with RTG, Pandory-based Ethernet, SMB 3.1.1 file sharing, remote diagnostics and automated HDF deployment. Preserves stock firmware. 
  *Community report · Amiga environment · checked 2026-12-28.*
- **[THEA1200 Wi-Fi PPP Gateway](https://github.com/DIYTechnologist/thea1200_esp_wifi)** — ESP32-based PPP-to-Wi-Fi gateway for MiamiDX over USB serial, without stock kernel or NAND modifications. Board USB-serial compatibility matters. 
  *Available · External hardware · checked 2026-12-28.*

<a id="hardware-floppy"></a>
## Hardware — Floppy Drives & Storage

- **[Greaseweazle + FloppyDriveBridge](https://github.com/RobSmithDev/FloppyDriveBridge)** — Physical floppy drive integration using compatible flux interfaces. Stock THEA1200 support has been demonstrated through the Real Floppy configuration. 
  *Available · External hardware · checked 2026-12-28.* [Source 1](https://github.com/szkrawcz/thea1200-real-floppy)
- **[Internal floppy drive fitment (Dan Wood)](https://en.amigatronics.com/2026/12/12/dan-wood-thea1200-review-greaseweazle-floppy/)** — Demonstrated physical fit inside the case, and operation through Greaseweazle. A finished mounting bracket/eject mechanism was not established. 
  *Prototype · Open case · checked 2026-12-28.*
- **[Retro Buddys Greaseweazle Set](https://www.retrobuddys.com/en/blog/)** — Vendor-documented external 3.5-inch drive kit with Greaseweazle V4.1 and cables. 
  *Commercial · External hardware · checked 2026-12-28.*
- **[THEA1200 Real Floppy Drive](https://github.com/szkrawcz/thea1200-real-floppy)** — ADF/config launchers that boot a physical disk through FloppyBridge; tested with Greaseweazle V4.1. 
  *Available · USB configuration · checked 2026-12-28.*
- **[TruMouse external floppy drive](https://trumouse.com/)** — External USB floppy drive marketed for original Amiga disks on THEA1200; see vendor specifications for exact functionality. 
  *Commercial · External hardware · checked 2026-12-28.* [Source 1](https://www.generationamiga.com/2026/12/25/new-usb-floppy-drive-lets-thea1200-owners-access-original-amiga-disks/)

<a id="hardware-midi"></a>
## Hardware — Audio & MIDI

- **[Open1200](https://github.com/pinnet/Open1200/blob/main/docs/midi-setup.md)** — RP2350 USB-serial-to-USB-MIDI bridge with Workbench configuration. Author demonstrates bidirectional MIDI on original firmware. Observe the project's power warnings. 
  *Available · External hardware · checked 2026-12-28.* [Source 1](https://github.com/pinnet/Open1200/blob/main/devlog/2026-12-18-octamed-plays-a-modern-synth.md)

<a id="hardware-input"></a>
## Hardware — Controllers & Input Devices

- **[THEA1200 as a USB keyboard](https://www.youtube.com/watch?v=3VT9J5oM-v4)** — Wolfgang Kierdorf demonstrates repurposing the built-in keyboard as a USB keyboard. A hardware modification; do not assume it is plug-and-play. 
  *Prototype · Open case · checked 2026-12-28.*
- **[THEA1200 C6 Bridge](https://github.com/bendat78/thea1200-c6-bridge)** — NanoESP32-C6 plus Amiga software forwards keyboard and mouse input to a Bluetooth host; author's hardware test is documented. No internal modifications required. 
  *Community report · External hardware · checked 2026-12-28.* [Source 1](https://www.reddit.com/r/TheA1200/comments/1yqfw6q/i_turned_my_thea1200_into_a_bluetooth_keyboard/)
- **[TruMouse internal keyboard-to-USB adapter](https://trumouse.com/blog/)** — Proposed adapter to connect the integrated THEA1200 keyboard to a replacement Raspberry Pi; vendor lists it as coming soon. 
  *Announced · Open case · checked 2026-12-28.*
- **[TruMouse mouse/joystick adapter](https://trumouse.com/blog/)** — Vendor announced a two-player adapter for classic joysticks and mouse; check individual product release and compatibility. 
  *Announced · External hardware · checked 2026-12-28.*

<a id="guides"></a>
## Guides & Documentation

- **[AmigaNG THEA1200 overview](https://amigang.com/the-a1200/)** — Overview of the system and links to hacks, guides and community discussions. 
  *Community report · Reference · checked 2026-12-28.*
- **[Love Shack Network (LSN)](https://github.com/c2s6gdbty2-lang/love-shack-network/tree/main/amiga/thea1200)** — Reproducible networked Workbench 3.2.3 setup with RTG, Pandory-based Ethernet, SMB 3.1.1 file sharing, remote diagnostics and automated HDF deployment. Preserves stock firmware. 
  *Community report · Amiga environment · checked 2026-12-28.*
- **[Official controller mapping guide](https://retrogames.biz/support/thea1200/controller-configuration/)** — Documentation for custom SDL gamecontrollerdb.txt mappings. 
  *Official · Reference · checked 2026-12-28.*
- **[Retro Games Ltd. downloads](https://retrogames.biz/downloads/thea1200/)** — Official firmware, WHDLoad support package and other downloads. 
  *Official · Reference · checked 2026-12-28.*

<a id="compatibility"></a>
## Compatibility Databases

- **[Amiberry XML Builder](https://github.com/HoraceAndTheSpider/Amiberry-XML-Builder)** — Upstream WHDLoad game database; community members report using an updated database with stock THEA1200. Back up the original before replacing it. 
  *Community report · USB configuration · checked 2026-12-28.* [Source 1](https://www.reddit.com/r/TheA1200/comments/1yo90i7/psa_the_game_database_in_the_whdload_package_is/)
- **[OverBerry compatibility reports](https://github.com/jattree/overberry)** — Project-maintained reports covering WHDLoad, floppies, CD32, speed and demos on the experimental OverBerry firmware. Not stock firmware results. 
  *In development · Reference · checked 2026-12-28.*
- **[Stock WHDLoad compatibility thread](https://www.reddit.com/r/TheA1200/comments/1yuyydf/current_list_of_whdload_games_that_do_not_work/)** — Community reports of game problems and workarounds with direct USB WHDLoad loading. Individual results may depend on configuration. 
  *Community report · Reference · checked 2026-12-28.*

<a id="community"></a>
## Community Resources

- **[AmigaNG THEA1200 overview](https://amigang.com/the-a1200/)** — Overview of the system and links to hacks, guides and community discussions. 
  *Community report · Reference · checked 2026-12-28.*
- **[Amigatronics THEA1200 news](https://en.amigatronics.com/tag/thea1200/)** — News and technical articles about THEA1200 community projects. 
  *Community report · Reference · checked 2026-12-28.*
- **[English Amiga Board hacks thread](https://eab.abime.net/showthread.php?p=1839714)** — Discussion of THEA1200 hacks and modifications; linked by the AmigaNG overview. 
  *Community report · Reference · checked 2026-12-28.* [Source 1](https://amigang.com/the-a1200/)
- **[Forum64 THEA1200 thread](https://www.forum64.de/index.php?thread/139395-the-a1200-maxi-news-thread/)** — German-language community discussion. 
  *Community report · Reference · checked 2026-12-28.*
- **[r/TheA1200](https://www.reddit.com/r/TheA1200/)** — Discussion, announcements and user reports for the RGL machine. 
  *Community report · Reference · checked 2026-12-28.*

## Contributing

New projects, corrections and hardware reports are welcome via issues and pull requests. Please include a primary source and distinguish a tested result from a proposal. See [CONTRIBUTING.md](CONTRIBUTING.md).
