# crx_gta6heat

A **Grand Theft Auto VI-inspired Witness & Heat Recognition System** for FiveM. Instead of instant telepathic police alerts or endless wanted stars, nearby NPCs must actually **see** you commit a crime within their field of view and line of sight before calling it in—tracking your **weapon**, **clothing**, and **vehicle** independently until you ditch them or wait out the timer.

---

## ✨ Features

- **GTA 6-Style Modular Heat HUD**
  - **Top-Left Heat Panel**: Independently tracks **SPOTTED** (armed weapon + crime severity badge), **CLOTHING KNOWN**, and **VEHICLE KNOWN** alongside a live `CLEAR IN MM:SS` countdown.
  - **Top-Right Witness Notification**: Displays a clean alert (`SPOTTED — A local got a good look at you and called it in.`) when an NPC witnesses a crime.
- **True NPC Line-of-Sight & Vision Cone Detection**
  - Crimes (shooting, assault, vehicle theft, homicide) only trigger heat if an alive human NPC is within range, facing your direction, and has an unobstructed line of sight.
- **Manual Heat Shedding & Disguises**
  - **Holster Weapon**: Putting your firearm away clears the weapon recognition flag after a brief grace period.
  - **Exit Vehicle**: Leaving a flagged vehicle clears `VEHICLE KNOWN` once out of sight.
  - **Accessories (Hat / Mask / Glasses)**: Equipping a new hat, mask, or glasses shaves time off your active heat timer.
  - **Swap or Ditch Clothing**: Changing your shirt and pants—or using the `ox_target` / `qb-target` / `q-target` **Ditch Recognized Clothes** interaction on street dumpsters and bins (or using a `clothing_bag` item)—clears `CLOTHING KNOWN`.
  - Clearing all three recognition flags removes your heat immediately.
- **Repeat Crime Escalation**
  - Committing another witnessed crime while already hot resets the countdown timer and re-flags whatever outfit, vehicle, or weapon you are currently using.
- **On-Duty Police Search Radius & Custody Integration**
  - Displays a red search perimeter blip **exclusively to on-duty officers** in `Config.PoliceJobs` (with a configurable coordinate offset so it acts as a fair search zone rather than a live GPS tracker).
  - Blips automatically vanish the moment a suspect loses their heat, gets handcuffed/jailed (`qb-policejob`, `wasabi_police`, `esx_policejob`, `rcore_prison`), or disconnects.
  - Includes `/clearheat [id]` restricted strictly to on-duty configured police jobs.
- **Multi-Framework & Dispatch Support**
  - Auto-detects **QBCore**, **Qbox**, **ESX**, or **Standalone**, and integrates with **`ps-dispatch`**, **`cd_dispatch`**, **`ox_lib`**, **`ox_target`**, **`qb-target`**, **`q-target`**, **`ox_inventory`**, and **`qb-inventory`**.

---

## 📦 Dependencies

- [`ox_lib`](https://github.com) *(recommended for notifications & progress bars)*
- **Framework** *(optional — works standalone)*: `qb-core`, `qbx_core`, or `es_extended`
- **Target** *(optional — for dumpster clothing ditching)*: `ox_target`, `qb-target`, or `q-target`
- **Dispatch** *(optional — has built-in fallback)*: `ps-dispatch` or `cd_dispatch`

---

## 🛠️ Installation

1. Download or clone this repository into your server's `resources` folder and name it **`crx_gta6heat`**.
2. *(Optional)* If using the usable `clothing_bag` item in `ox_inventory`, add this to `ox_inventory/data/items.lua`:
   ```lua
   ['clothing_bag'] = {
       label = 'Spare Clothing Bag',
       weight = 500,
       stack = true,
       close = true,
       description = 'A duffel bag with clean clothes to ditch a witness description.',
       server = {
           export = 'crx_gta6heat.clothing_bag'
       }
   },
   ```
3. Add the resource to your `server.cfg` after your framework and `ox_lib`:
   ```cfg
   ensure ox_lib
   ensure crx_gta6heat
   ```
4. Configure jobs, witness distance, timers, and crime radii in `config.lua`.

---

## 👮 Commands & Exports

### Commands
| Command | Permission | Description |
| :--- | :--- | :--- |
| `/clearheat [id]` | On-duty jobs in `Config.PoliceJobs` only | Clears active witness heat and removes the red search radius blip for the target player ID. |

### Client Exports
```lua
-- Manually trigger a witnessed crime check ('shooting', 'assault', 'carjack', 'murder')
exports['crx_gta6heat']:TriggerWitnessCrime('shooting')

-- Check if the local player currently has active heat (returns boolean)
local isHot = exports['crx_gta6heat']:HasHeat()

-- Immediately clear all active heat for the local player
exports['crx_gta6heat']:ClearHeat()
```

---
