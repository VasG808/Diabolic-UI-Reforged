# DiabolicUI Reforged

## v1.0.0-beta.9 · Build 0.18.9 · December 23, 2026

[Download 0.18.9 for WoW 3.3.5a](./DiabolicUI-335a-0.18.9.zip) · Use 7-Zip for LZMA extraction.

### Chat tab hotfix

- Fixed clicks opening Say and Enter using the last active input box. Both now use the selected tab, even when several tabs share one input box.
- Guild, Officer, Party, Raid and Battleground open their corresponding chat modes. General still opens Say.
- Trade and Global follow channel names when numbers change. An unavailable channel opens a slash prompt and displays a warning.
- Custom tabs remember their last destination per character across logins. Whisper recipients stay in memory for the current session. Explicit replies and slash commands retain their intended targets.

## v1.0.0-beta.8 · Build 0.18.8 · December 22, 2026

[Download 0.18.8 for WoW 3.3.5a](./DiabolicUI-335a-0.18.8.zip) · Use 7-Zip for LZMA extraction.

### Minimap

- Weathered Iron surrounds the zone name, map, coordinates and clock with a single frame. Both sizes align with the top-right corner. Removed the black rectangle above the drawer and matched its close button to Inventory.
- New setups start with Weathered Iron. Existing frame choices and custom positions remain intact. Use `/duimap corner` to reset position.
- Added the gold D settings button and addon title icon for Addon Control Panel. Toggle **DiabolicUI minimap pin** under **/duic → Minimap** without hiding other icons. The drawer rearranges the remaining buttons when the pin is hidden.

### Chat, inventory and bank

- Added Weathered Iron trim, red corner stones and a visible bottom diamond. Tiled Black Slate covers the panels and bag footers without stretching.
- Fixed overlapping native chat tabs and kept the tab bar and left controls solid while the message area fades or becomes transparent.
- Improved bag capacity labels and restored a red chest icon for the 28 built-in bank slots.

### Skins, performance and unit frames

- Added three themes with saved border and accent colors, an alignment grid (`/duigrid`), optional snapping and combat and low-health effects.
- Added an optional low-impact preset and module timing controls. Shared group target lookups reduce duplicate work in raids.
- Matched the rune frame’s center diamond to the red chat gems.

## v1.0.0-beta.7 · Build 0.17.7 · December 22, 2026

[Download 0.17.7 for WoW 3.3.5a](./DiabolicUI-335a-0.17.7.zip)

### Unit frame tooltips

- Hover over the **Group targeting** count to see the unit’s name, the count, and the players targeting it. The count and list use the same data for you, your party, or your raid. Players outside your group are excluded.
- Your name is marked **(You)**. Realm names appear when available. Missing names appear as **Unknown**, and a message explains an empty list. Lists with more than 15 names split into two columns.
- Hover over **Class / unit type** to read a player’s localized class name, such as **Paladin**. Non-player labels expand to **Pet**, **NPC**, **Elite**, **Rare**, **Rare elite**, or **World boss**.
- The tooltips refresh as targets change, even when the cursor stays still. Moving off the detail restores the usual unit tooltip. Leaving or hiding the frame clears its tooltip.
- Both features use the existing side panel controls on Player, Pet, Target, Target of Target, and Focus. Existing click controls and saved settings are unchanged.

## v1.0.0-beta.6 · Build 0.17.6 · December 20, 2026

[Download 0.17.6 for WoW 3.3.5a](./DiabolicUI-335a-0.17.6.zip)

### Delete saved profiles

- Open `/duic` → **Profiles** and click **Delete** beside a saved name. Choose **Confirm delete** to remove that profile or **Cancel** to keep it.
- Deleting a profile preserves your current layout and other saved profiles. No UI reload is needed.
- The list moves back one page if you delete the last entry on the final page. Switching pages cancels a pending deletion.

## v1.0.0-beta.5 · Build 0.17.5 · December 20, 2026

[Download 0.17.5 for WoW 3.3.5a](./DiabolicUI-335a-0.17.5.zip)

### Death Knight blood runes

Removed the small diamond inside the glowing blood drop on the action bar and the player, target, focus and target of target frames. Frost, Unholy and Death runes are unchanged.

## v1.0.0-beta.4 · Build 0.17.4 · December 20, 2026

[Download 0.17.4 for WoW 3.3.5a](https://github.com/VasG808/Diabolic-UI-Reforged/raw/main/DiabolicUI-335a-0.17.4.zip)

### Bank tooltip hotfix

- Fixed an issue where hovering over items in the 28 built-in bank slots could show vendor or auction prices without the item details.
- These slots now use the bank inventory lookup and fall back to the item link when needed. Equipped bank bags retain their existing behavior.

This build also includes the minimap controls from 0.17.3. Only the latest ZIP is needed.

## v1.0.0-beta.3 · Build 0.17.3 · December 20, 2026

[Download 0.17.3 for WoW 3.3.5a](https://github.com/VasG808/Diabolic-UI-Reforged/raw/main/DiabolicUI-335a-0.17.3.zip)

### Minimap clutter in battlegrounds

Under `/duic` → Minimap → Group markers, choose when to show the colored party and raid circles. The setting leaves objective icons and your own arrow visible.

- `/duimarkers bg` hides group circles in battlegrounds and restores them when you leave.
- `/duimarkers off` hides them everywhere.
- `/duimarkers on` restores the default display.

## v1.0.0-beta.2 · Build 0.17.2 · December 20, 2026

[Download DiabolicUI-335a-0.17.2.zip](./DiabolicUI-335a-0.17.2.zip) for WoW 3.3.5a.

### Buff placement hotfix

- Fixed an issue where the option to keep your own buffs visible could override a manual rule to consolidate a buff.
- Ctrl + left-click a buff to move it into or out of the consolidated area. The choice follows the spell when it expires, returns, or changes position. Saved profiles include these choices.
- Ctrl + Shift + left-click restores automatic placement. Shift-click still cycles through Auto, Show, Proc and Hide.
- Buff tooltips show the available shortcuts. If consolidation is off, enable it under `/duic` → Buffs first.

### Profile navigation

- Scroll up or down in `/duic` → Profiles to browse seven profiles per page. The Previous and Next buttons still work.
- Scrolling stops at the first and last pages. Changing pages clears any pending load or overwrite confirmation.
