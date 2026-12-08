# CNF Framegen lag fix

Makes **DLSS Frame Generation** in CNF / larp feel much smoother by letting
**NVIDIA Streamline** pace the generated frames instead of larp's own pacer.

Without the Streamline files, the option "NVIDIA Streamline" does nothing.

## Requirements

- An NVIDIA RTX graphics card (RTX 30, 40 or 50 series)
- DLSS already works in CNF (the `bin\dlss` folder is there)
- DLSS Frame Generation must be running:
  - **RTX 40 / 50:** works out of the box.
  - **RTX 30 (e.g. RTX 3060):** DLSS Frame Generation is not officially supported.
    It only runs with larp's MFG Unlocker: in `bin\launch.ps1`, remove the `#` in front of
    `$env:LARP_MFG_UNLOCKER = '1'`. Without Frame Generation running, Streamline has nothing to pace.

## Install

1. Close the game.
2. Download the zip from [Releases](../../releases) (or get the official files from
   [NVIDIA Streamline releases](https://github.com/NVIDIA-RTX/Streamline/releases)).
3. Copy the `streamline` folder into the `bin` folder of your CNF install, next to `larp.exe`:
   ```
   <your CNF folder>\bin\streamline\sl.interposer.dll   (and the other sl.*.dll files)
   ```
4. Open the **Americas Launcher** → **CNF** → **Frames** tab and set
   **Frame generation pacing** to **NVIDIA Streamline**.
   *This setting is not in the in-game F10 menu, only in the launcher.*
5. Start the game.

## Undo

Set **Frame generation pacing** back to **larpcity (NGX)** in the Americas Launcher (Frames tab),
or delete the `bin\streamline` folder.

## Contents

NVIDIA Streamline 2.14.1 (`sl.*.dll`), all digitally signed by NVIDIA Corporation.
To check: right-click a DLL → Properties → Digital Signatures.
Streamline is made by NVIDIA: <https://github.com/NVIDIA-RTX/Streamline>
