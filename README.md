# MK8D into MKW Mod!

> [!CAUTION]
> # ⚠️ THIS MOD NEEDS AN OVERCLOCK ⚠️
> **Without sys-clk running Mario Kart 8 Deluxe at CPU 1785 MHz and GPU 921 MHz, the game crashes on the loading screen.**
> This applies handheld *and* docked. Set it up before you install (see [Overclock setup](#overclock-setup)).
>
> **Overclocking is at your own risk.** The Switch runs hotter and the battery drains faster. 921 MHz GPU in handheld
> is double Nintendo's handheld limit. Older (V1, unpatched) consoles handle it worst. If you don't want to overclock,
> don't install this.

> [!WARNING]
> - **Mario Kart 8 Deluxe 4.0.1 only** (title ID `0100152000022000`), on Atmosphère custom firmware. emuMMC recommended.
> - **Offline only.** Kart physics files are changed, so online play can desync or get you banned.
> - Fan-made. Not affiliated with or endorsed by Nintendo.

Turns Mario Kart 8 Deluxe into Mario Kart World:

- MKW newcomers in place of other racers (Cow, Pianta, Cheep Cheep, Goomba, Snowman, Pokey, Peepa, Swoop, Conkdor,
  Sidestepper, Stingby, Spike, Dolphin, Cataquack, Fish Bone, Para-Biddybud, Coin Coffer, Monty Mole, Guard Kong…),
  each with their own select icon, name, voice, kart emblem and kart colours, sized to fit the karts
- Mario and Luigi costume picker: normal or Summer Mario / Summer Luigi
- MKW karts, bikes, gliders, crown, font, sounds, buttons and Mario Bros. Circuit
- HD character models (trimmed so they load)

## Install

**ModNX (easiest):** open ModNX → Mario Kart 8 Deluxe → Browse → **MK8D into MKW Mod!** (first in the list) → install.

**By hand:** download `MK8D-into-MKW.zip` from [Releases](../../releases/latest) and unzip it to the root of your SD card
(it holds `atmosphere/contents/0100152000022000/` and `atmosphere/exefs_patches/MK8D …`). Remove other MK8D mods first.

## Overclock setup

1. Install [sys-clk](https://github.com/retronx-team/sys-clk).
2. Paste [`sys-clk profile (mk8d).ini`](sys-clk%20profile%20(mk8d).ini) at the end of `/config/sys-clk/config.ini`
   (make the file if it isn't there):
   ```ini
   [0100152000022000]
   handheld_cpu=1785
   handheld_gpu=921
   handheld_mem=1600
   docked_cpu=1785
   docked_gpu=921
   ```
3. Reboot. In the sys-clk overlay, check MK8D shows those clocks and no temporary override is on.

## Screenshots

| | |
|---|---|
| ![Character select](screenshots/01.jpg) | ![Mario costume picker](screenshots/02.jpg) |
| ![Kart select](screenshots/03.jpg) | ![Main menu](screenshots/04.jpg) |
| ![Cups](screenshots/05.jpg) | ![More cups](screenshots/06.jpg) |
| ![Class select](screenshots/07.jpg) | ![Loading screen](screenshots/08.jpg) |

## Credits

Built from many GameBanana mods: every one belongs to its author. Full list in [CREDITS.md](CREDITS.md).
Authors: if you want your work out of the pack, open an issue and it comes out.
