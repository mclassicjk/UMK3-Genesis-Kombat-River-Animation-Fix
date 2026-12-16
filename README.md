# Ultimate Mortal Kombat 3 (Sega Genesis) — Kombat River Animation Restoration

## Overview

This project restores a long-hidden visual detail in the **Sega Genesis / Mega Drive** port of **Ultimate Mortal Kombat 3** (built directly on top of the original retail USA ROM — `CRC32: 7290770D`): **the animated toxic river in the `Kombat River` stage**.

In the official retail release, the river surface in the `Kombat River` stage appears completely frozen and static. Upon inspecting the original ROM code, we discovered that **the animation logic and data for the river were actually built into the game by the original developers**, but were left disabled/unexecuted—likely due to tight development deadlines or hardware concerns at the time of release.

## What This Mod Does

* **Restores Native River Animation:** Re-enables and activates the dormant animation routine for the acid/water river in the `Kombat River` stage.
* **100% Pure Vanilla Gameplay:** Zero changes to character frame data, hitboxes, damage values, AI behavior, sound effects, or game balance. Aside from the restored river motion (and the resulting updated ROM checksum), it plays identically to the authentic retail cartridge.
* **Zero Performance Penalty:** Carefully modified at the binary level so the restored stage animation runs cleanly without introducing frame drops or slowdown on real hardware or accurate emulators.

## Technical Details

* **Base ROM:** `Ultimate Mortal Kombat 3 (USA)` retail ROM (Sega Genesis / Mega Drive)
* **Original Base CRC32:** `7290770D`
* **Fixed ROM CRC32:** `30BE69CB`
* **Stage Modified:** `Kombat River`
* **Method:** Direct binary restoration—activating the unused native animation routines without altering core gameplay code.

## How to Play

1. Download the **Fixed ROM** (`CRC32: 30BE69CB`) via the link below.
2. Load the ROM in your preferred Sega Genesis / Mega Drive emulator (such as **BlastEm**, **Genesis Plus GX**, **Kega Fusion**, or **Gens**) or on real hardware via a flashcart.
3. Select the **Kombat River** stage and see the river come alive as originally intended!
