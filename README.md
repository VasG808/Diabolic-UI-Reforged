# DiabolicUI Reforged

A Diablo-inspired interface for **World of Warcraft: Wrath of the Lich King 3.3.5a**. Build your layout around health and power orbs, choose which buffs stay visible, and switch between saved setups for raiding, battlegrounds, or leveling.

**[Download Beta 9 · 0.18.9](https://github.com/VasG808/Diabolic-UI-Reforged/raw/main/DiabolicUI-335a-0.18.9.zip)** · [Changelog](https://github.com/VasG808/Diabolic-UI-Reforged/blob/main/CHANGELOG.md) · [Report a bug](https://github.com/VasG808/Diabolic-UI-Reforged/issues/new)

[Install](#installation) · [Commands](#commands) · [Orbs](#orbs) · [Action bars](#action-bars) · [Unit frames](#unit-frames) · [Buffs and debuffs](#buffs-and-debuffs) · [Minimap](#minimap) · [Inventory and bank](#inventory-and-bank) · [Chat](#chat) · [Profiles](#profiles) · [Troubleshooting](#troubleshooting)

## Installation

1. Close WoW and download the **0.18.9 ZIP** above. It includes the earlier fixes. You only need one version.
2. Use **7-Zip** to open the LZMA-compressed ZIP if Windows reports an unsupported compression method. Extract the `DiabolicUI` folder into `World of Warcraft\Interface\AddOns\`. If updating, back up your settings and replace the old addon folder.
3. Check that the file path ends in `Interface\AddOns\DiabolicUI\DiabolicUI.toc`. An extra folder level prevents WoW from finding the addon.
4. Enable **DiabolicUI** in **AddOns** at character selection. If you use ArkInventory or another bag replacement, choose which addon will manage your bags.
5. Log in and type **`/duic`**. Open **General** to choose modules, then use the individual pages to customize them. Click **Reload UI** when prompted.

> **Updating from an older build?** The green **Code → Download ZIP** button downloads the entire repository, including older versions. Use the versioned download above for a ready-to-install addon.

### Quick setup

| I want to… | Where to start |
| --- | --- |
| Clear the minimap in a 40-player battleground | Type `/duimarkers bg`. Group circles return when you leave. |
| Keep one important buff visible | Open **+N** and **Ctrl + left-click** that buff. |
| Move my unit frames | Open **Player → Unlock all frames**, drag the handles, then lock them again. |
| Move or resize chat | Unlock the padlock. Drag the top border to move or the bottom-right grip to resize. |
| Bind the extra action row | Enable **Action Bars → Extra action bar**, reload, then open **Key Bindings → DiabolicUI - Extra Action Bar**. |
| Keep a layout before experimenting | Open **Profiles**, enter a name, and click **Save settings**. |

## Commands

Use the commands exactly as shown. Commands tied to an optional module become available when that module is active. Reload after enabling it if prompted.

| Command | What it does |
| --- | --- |
| `/duic`, `/dia`, `/diabolic config` | Open or close the settings window. |
| `/diabags` | Toggle the unified inventory. |
| `/duicopy` | Open a selectable copy of chat history. |
| `/duiauras unlock` | Show handles for buffs, debuffs, enchants, and procs. |
| `/duiauras lock` or `/duiauras` | Lock the aura groups. |
| `/duiauras reset` | Restore all aura group positions. Per-buff rules stay saved. |
| `/duigrid` | Toggle the alignment grid. |
| `/duimap unlock` | Unlock the minimap. Drag its zone bar to move it. |
| `/duimap lock` | Lock the minimap in place. |
| `/duimap corner` | Return the minimap to the top-right corner and lock it. |
| `/duipins` | Rescan addon buttons and open the minimap drawer. In combat, the scan waits. |
| `/duimarkers bg` | Hide party and raid circles only in battlegrounds. |
| `/duimarkers off` | Hide party and raid circles everywhere. |
| `/duimarkers on` | Restore the normal group markers. |
| `/duimarkers` or `/duimap` | Print the available options for that command. |
| `/diathreat` | Print the crystal state, its source, and threat percentage when available for each existing unit. |
| `/diatip` | Print whether spell descriptions are enabled and the last action tooltip diagnostic. |
| `/diabolic autoscale` | Toggle automatic UI scaling. Disabling it reloads the UI to restore the scale slider. |
| `/diabolic resetsetup` | Restore automatic UI scaling and chat positioning. Saved profiles remain intact. |

## Settings guide

**General** has switches for Orbs, Action Bars, Player, Pet, Target, Target of Target, Focus, Buffs, Debuffs, Minimap, Inventory, and Chat. **Party**, **Raid**, and **About** are reserved pages in this beta. The settings window’s footer **Reset Position** recenters that window. Each movable module has its own controls.

### Skins and performance

- **Skins** offers Original, Blackened Iron, Antique Bronze, and Gothic Stone. Each custom theme remembers its own border and accent colors. Choose a color, adjust the RGB sliders, or reset the theme colors.
- Use **Toggle grid** or `/duigrid` to align frames. Choose a spacing and enable **Snap to grid on release** for supported frames. The grid hides during combat.
- Enable screen-edge effects for combat or health at 30% or less.
- In **Performance**, use **Measure updates** to collect call counts, total time and peak time for monitored updates. Stop measuring after a fight and use **Reset readings** before comparing another encounter. **Low impact preset** slows background checks and decorative motion.

### Orbs

| Setting | Options |
| --- | --- |
| Orb HUD | Enable the player health and power display. |
| Class tint | Set class coloring separately for health and mana or power. |
| Health values / Power values | Choose **Above**, **Inside**, or **Disabled** independently. Putting a value inside disables the corresponding inside percentage. |
| Percentages and labels | Toggle the inside percentages and above-orb labels separately for health and power. |
| Pet gauges | Choose **Globe** or **Curved** and toggle pet percentages. Curved places health on the left and power on the right. |
| Edit color | Cycle through player class, pet health, and pet power. Adjust red, green, and blue from 0–255. **Reset selected color** affects only the current selection. |

The **Pet** page controls the separate pet unit frame. **Orbs → Pet gauges** controls the display beside the action bars.

### Action bars

The **Action Bars** button on the HUD opens a separate menu for **1–3 main bars** and **0–2 side bars**. Hold **Ctrl + Alt + Shift** and drag to pick up a spell, item, or macro from an action button. The nearby **Main Menu** button toggles the game menu shortcuts.

- **Extra action bar** adds 12 buttons using action slots **13–24**. Check what you already have on page 2 before rearranging spells. Normal paging is locked while the extra row is active. Stance and vehicle switching still work. Disable the row to restore normal paging.
- **Key bindings** are under **DiabolicUI - Extra Action Bar → Extra button 1–12** in WoW’s Key Bindings menu.
- **DK rune bar** places the six rune cooldowns above the action bars and below pinned procs. It follows the extra row and experience bar. The unit-frame rune toggles are independent.
- **Raised ornaments** adjusts the trim. **Ornament style** cycles through Dark Brown, Riveted Armor, Gothic Arch, Dark Cobblestone, Bronze, and Disabled.
- **Spell descriptions** controls expanded action tooltips. Hover over an action and run `/diatip` to troubleshoot it.

### Unit frames

Configure **Player**, **Pet**, **Target**, **Target of Target**, and **Focus** separately. Use **Unlock all frames** outside combat, drag a handle, then **Lock all frames**. **Reset position** restores the selected frame. Changes made in combat can wait until combat ends.

| Controls | Settings |
| --- | --- |
| Layout | Enable frame, mirror layout, end cap, side panel, portrait, and name. Scale from **55–160%** and set bar width from **145–300**, both in steps of five. |
| Portrait | Choose Burnished Bronze, Cathedral Iron, or Demonic. Choose Dark Brown or Dark Silver for the finish. |
| Health and power | Toggle each bar, its numeric values, and its percentage independently. **Class health color** tints health by class. |
| Unit details | Level, class or unit type, combat marker, threat crystal, and group targeting. The targeting count shows how many group members are targeting that unit. |
| Buffs and debuffs | Enable either row, show only your own effects, or enlarge yours. Your buffs scale to **1.25×** and your debuffs to **2×**. |
| Target and Focus | Separate buff and debuff controls for icon size **14–48**, spacing **0–12**, and **1–16** per row. |
| DK runes | Available on Player, Target, Target of Target, and Focus. Live cooldowns appear only when the frame represents your own Death Knight, including when you target or focus yourself. |

#### Side panel tooltips

In `/duic`, choose the unit frame and enable **Side panel**. Each detail has its own toggle.

- **Group targeting** — Hover over the number to see who is targeting this unit. The list includes you and members of your party or raid whose targets WoW can identify. Your name is marked **(You)**. Lists of 16 or more names use two columns.
- **Class / unit type** — Hover over a player’s icon to read their class, such as **Paladin**. For pets and NPCs, hover over the abbreviation to see its meaning, such as **Rare elite** for **R+**.

Both tooltips refresh while the pointer stays in place. Move to the rest of the frame for the usual unit tooltip.

#### Threat crystal

Enable **End cap** and **Threat crystal** together. The meaning depends on whether the unit is a player or an NPC. Use `/diathreat` to see what triggered a color.

| Color | Meaning |
| --- | --- |
| 🔵 Blue | Unflagged player or low NPC threat |
| 🟢 Green | You or a friendly player are PvP flagged |
| 🟡 Yellow | High NPC threat, or an enemy player while you are unflagged |
| 🟠 Orange | Holding aggro at risk of losing it, or a tanking fallback |
| 🔴 Red | Hostile NPC before engagement, or an enemy player during active PvP |
| 🟣 Purple | Holding NPC aggro |

### Buffs and debuffs

The **+N** button by the minimap shows how many buffs are consolidated. Hover to peek when **Hover to expand** is enabled. Click to pin the drawer open and click again to close it. A glow indicates a newly gained consolidated buff.

| On a player buff | Result |
| --- | --- |
| **Ctrl + left-click** | Move the buff into or out of the drawer. Its placement is remembered when it returns. |
| **Ctrl + Shift + left-click** | Remove the manual rule and restore automatic placement. |
| **Shift + left-click** | Cycle **Auto → Show → Proc → Hide → Auto**. Show keeps it outside. Proc uses the separate proc group when enabled. Hide sends it to the drawer. |
| **Right-click** | Cancel a removable buff or temporary weapon enchant outside combat. Use Ctrl + left-click if you only want to move it. |

**Consolidation modes** determine which eligible buffs enter the drawer after manual rules and visibility filters apply.

| Mode | Automatic behavior |
| --- | --- |
| Source | Group eligible buffs by caster, regardless of their duration unless a visibility filter applies. |
| Duration | Group eligible buffs that meet the duration threshold. |
| Combined | Group eligible long-duration buffs from other sources. Keep your own visible. |
| Custom | Only buffs with an explicit Hide rule enter the drawer. |
| Off | Disable the drawer. Existing rules are kept for when you enable it again. |

- **Filters** let you keep your buffs visible, treat your pet’s buffs as yours, group outside or unknown casters, keep short or key outside buffs visible, group permanent buffs, and separate procs. Manual placement takes priority over **Keep my buffs visible**.
- **Timing** has thresholds of 60, 120, 300, 600, or 900 seconds. **Reveal expiring buffs** brings automatically grouped effects back into view at 5, 10, 15, 30, or 60 seconds remaining.
- **Display** includes timers, inside timers, cooldown sweeps, stack counts, duration bars, a pulse below five seconds, and left-to-right filling. Each page has its own icon size **18–56**, spacing **0–12**, and **1–16** icons per row. **Show caster** is shared. **Player frame buffs** controls the separate row on your player frame.
- **Debuffs** stay visible outside the drawer. Choose Umber Bronze, Cathedral, or Minimal trim. Type colors are blue for magic, green for poison, violet for curse, amber for disease, and red for other effects.
- **Position** the Buffs, Debuffs, Enchants, or Procs group with **Move selected** or **Reset selected**. The live groups panel can unlock, lock, or reset all four. Drag a handle to save the position and right-click to lock.

### Minimap

Enable the square **Diabolic minimap**, then choose coordinates, clock, local or server time, mouse-wheel zoom, zone nameplate, and larger map size. **Unlock minimap** lets you drag the zone bar outside combat. Right-click to lock it or choose **Top-right corner** to reset.

- **Group markers** controls the colored party and raid circles. Choose **Show**, **Hide in BGs**, or **Hide always**. Objective icons and your own arrow stay visible.
- **Minimap button drawer** collects supported addon buttons. Click the arrow beneath the map to expand it. Use `/duipins` if an icon appears late.
- **Frame style** options are Riveted Iron, Carved Bronze, Cathedral Stone, Skull Leather, Umber Bronze, Ravenwood, Ironbound, Royal Seal, Gothic Cathedral, and Weathered Iron. **Weathered Iron** is the default for new setups. Saved styles are preserved.
- **DiabolicUI minimap pin** shows or hides the gold D immediately. Click it to open or close `/duic`. It appears first in the drawer or on the map edge when the drawer is off. Hiding this pin leaves other addons’ buttons alone.

### Inventory and bank

Enable **Unified inventory and bank** to combine your backpack and equipped bags into one grid. Use your backpack key, left-click the inventory button, or type `/diabags`. Right-click the inventory button to toggle the bag bar.

| Control | How to use it |
| --- | --- |
| Find | Filter by item name. Nonmatches dim and empty slots stay in place. Escape clears the search. |
| Bag icons | Read free/total slots on each bag. Click a bag to highlight its slots, including empty ones. Click again to clear. |
| Restack | Combine partial stacks in the current window, including filtered items. Click **Stop** to interrupt. Clear your cursor and leave combat first. |
| Keyring | Switch the player inventory to keys. Click **Bags** to return. |
| Money | See your current gold, silver, and copper at the bottom. |
| Window | Drag the frame to move it. Click the bronze **X** to close it. |

Visit a banker to open the bank and carried inventory together. The bank includes the original 28 slots and up to seven bank bags. Click a **+** slot to review the next slot’s purchase cost. Each window has its own search and Restack controls. Restacking keeps bank items in the bank and carried items in your bags.

### Chat

**Select a tab, then press Enter or click the message area.** Guild opens Guild chat, General opens Say, and Trade and Global follow their current channel numbers. Party, Raid, Officer and Battleground also open their matching chat modes.

- **Whisper** remembers the recipient during your session. If there is no recent recipient, type a name after `/w`. Reply shortcuts still target the person you are replying to.
- **Custom tabs** remember the last chat destination used on that tab for each character across logins. Named channel tabs follow the channel name. If the channel is unavailable, choose another destination at the slash prompt.
- The tab settings store no message text or whisper recipients on disk.

| Control | Action |
| --- | --- |
| Speech bubble | Left-click to minimize or expand. Right-click to copy the active chat history. |
| Gear | Open the chat menu. Click again to close it. |
| Padlock | Lock or unlock movement and resizing. Extra tabs fit within a locked frame. |
| Top border / bottom-right grip | Move or resize while unlocked. The brass grip appears only when unlocked. |
| Message area | Click or press Enter to type in the selected tab’s destination. Links keep their usual actions. Clicking outside cancels a mouse-opened draft without sending it. |
| Wheel / Ctrl + wheel / Shift + wheel | Scroll one line, five lines, or jump to the top or bottom. The arrow buttons also navigate history. |
| `/duicopy` | Select text, or press **Ctrl+A** then **Ctrl+C** to copy everything in the copy window. |

**Chat settings** include warm tab accents, warm buttons, input styling, mouse-wheel scrolling, a transparent message area with solid controls and tabs, speech bubble styling, server timestamps in HH:MM, and chat locking. Enable speech bubbles in WoW for their styling to appear.

**Message fading** hides text after 15 seconds. **Panel fading** is separate. Choose idle opacity of 20%, 35%, 50%, or 65% and a delay of 0, 3, 5, 10, 15, or 30 seconds. Set the delay to **0** to keep the background from fading.

### Profiles

Profiles are named, account-wide snapshots of DiabolicUI settings, including frame layouts and manual buff rules. Changes made after saving require another save to update that profile.

1. Open **`/duic` → Profiles** and enter a name of up to 30 characters, such as `Raid` or `Battlegrounds`.
2. Click **Save settings**. Reusing a name asks for confirmation before overwriting it.
3. Click **Load settings**. Browse seven names per page with the mouse wheel or **Previous** and **Next**.
4. Select a name and click **Load and reload UI** outside combat. Save your current layout first if you want to keep it.

To remove a saved profile, click **Delete** beside its name. Check the name in the prompt, then click **Confirm delete** or **Cancel**. Deleting a profile leaves your active settings and other profiles unchanged.

### Back up your settings

With WoW closed, copy `WTF\Account\<account>\SavedVariables\DiabolicUI.lua` somewhere safe. This file holds your current settings and named profiles. To restore it, close the game and put the backup back in the same folder.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The addon is missing at login | Check the folder path under [Installation](#installation) and enable DiabolicUI at character selection. |
| A setting or command has no effect | Enable its module, leave combat, and click **Reload UI** if prompted. |
| The buff drawer is missing | Check that Buffs is enabled, Mode is not Off, and at least one active buff belongs in the drawer. |
| Chat will not move | Open the padlock and drag the top edge. Dragging messages does not move the frame. |
| Two inventories appear | Disable the other inventory replacement or turn off **Unified inventory and bank**. |
| Bank slots only show vendor prices | Check the version in the `/duic` footer. The built-in bank slot tooltip fix is in **0.17.4**. |

To [report a bug](https://github.com/VasG808/Diabolic-UI-Reforged/issues/new), include the build shown in `/duic`, steps to reproduce, what you expected, and what appeared instead. A screenshot or the first Lua error helps. Mention whether the issue happens in combat, in a battleground, or with other addons disabled.

## Credits and license

DiabolicUI Reforged builds on **DiabolicUI by Lars Norberg**. Maintained by [VasG808](https://github.com/VasG808). See the [MIT license](https://github.com/VasG808/Diabolic-UI-Reforged/blob/main/LICENSE).
