# Perfected Wheeler - Apocrypha Menu Framework (repo Wheeler-Refined) - changelog

Published as "Wheeler - Refined" (ApocryphaRealm fork) up to 1.2.9; renamed with 1.3.0 (the owner, 2026-09-17: *"this is the new name i want it to go under with wheeler refined as the upstream and inspiration"*).

Written as changes happen, not reconstructed afterwards (rule 61). Each version carries its
**version-ledger status**, so this file cannot quietly claim more than the ledger does:

* **working** - observed running in game
* **untested** - built and packaged, not yet confirmed
* **failed** - built but crashed or malfunctioned; the number was reclaimed
* **scratch** - a hypothesis-test build that never held a real number

## 1.7.2 - 2026-12-10 - untested

### Fixed
- The ammo wheel's per-arrow styles (AMMO_KID.ini, which gives each arrow and bolt its own look) were only half read. The reskin system found the file where the package puts it (SKSE\Plugins\wheeler\resources\ammo_wheel), but the preset-style lookup and the keyword icon lookup looked for it one folder up, where no file ships, so they always fell back to the defaults. All of them now read the one shipped file, and the log names the path if it is ever missing.

### Notes
- AMMO_KID.ini is Wheeler's own file, not a Keyword Item Distributor config, despite the name. KID 5 reads only Data\KeywordItemDistributor and powerofthree's Config Updater moves only _KID.ini files from the Data folder itself, so neither touches it; leave it where it is (a player's question on the Bugs tab, 2026-12-09).

## 1.7.1 - 2026-11-12 - working (SE 1.5.97 B-20261123-020202-8699, AE 1.6.1170 B-20261122-234147-89f8, 1.7.104 B-20261122-215553-89c2)

### Fixed
- Skyrim AE 1.6.1130 and later (1.6.1170 included): the game no longer crashes when a D-pad tap is handed back to the game (the D-pad hold-to-toggle replay, on by default) or when the DevBench driving tool presses a button. Wheeler read the game's input-context list at the address older Skyrim versions use; on 1.6.1130+ that address holds a different value, which was then followed as a pointer (crash at wheeler.dll+0095250, InputInject.cpp:42). The list is now found at the address for the running game version and checked before it is read; if it ever looks wrong, the press uses the gameplay controls instead of crashing. The input hook also skips this work entirely when nothing is queued. Reported with a crash log from a player on AE 1.6.1170.

## 1.7.0 - 2026-11-07 - untested (opened as 1.6.1, a fix; re-issued as 1.7.0 when the owner made it an option, 2026-11-07)

### Added
- **Follow Favorites**, a new switch on the General tab under the Perfected Wheeler Favorites System ([Control.Wheel] FollowFavorites in Controls.ini), off by default (the owner, 2026-11-07: 'add a toggle in the general settings that turns off Wheeler's originally. Item placement, so it just follows the favorites'). On, the wheels follow the favourites: every favourite goes onto the wheel by the sorting chosen on the Favorites Menu tab (SkyUI Categories or By Type), and un-favouriting always takes it off, whatever Remove When Un-favorited says. Turning it on (or loading a save with it on) lines the wheels up once: favourites not yet on the wheel are added and items the favourites put there that are no longer favourites are taken off. Placing items by hand is turned off - adding or removing an item in edit mode, and picking up, dropping or moving a slot - and the HUD says why when one is tried. Items you placed by hand before stay on the wheel; turn the switch off to change them. Needs the favorites system. In all eleven languages. Off, everything is as before.
- **Remove When Un-favorited**, a new switch on the Favorites Menu tab (wheelBehavior.ini `[SlotAssignments] RemoveOnUnfavorite`), **off by default** (a player's report; the owner: 'If true, then we should fix it', then 'For compatibility, the unfavoriting an item removes it from the wheel should be a toggle and not a default behavior'). On: un-favouriting an item that the favourites system put on the wheel takes it out of its slot again - in the inventory, magic, container, barter or Favorites menu - and the slot stays. An item you placed by hand is never removed, even if you later favourite and un-favourite it. An item that stops being a favourite because it was sold, dropped or used up is left to Keep Missing as before. Off: un-favouriting removes nothing, exactly as before. In all eleven languages.
- Each wheel item now remembers who put it there (by hand, or the favourites system), saved with the wheels. Wheels from an older save are settled at the first load: an item whose form is a favourite then counts as put there by favouriting, anything else as yours.

### Fixed
- Above 1080p with layout scaling on, the ammo wheel's icons could sit off their circles: the icon offset, text offset and icon size were held to fixed 1080p limits after they had been scaled (at 2x, the default icon offset -62 became -124 and was cut to -100). The limits now scale with the wheel.
- On screens above 1080p the wheels and their text were drawn at 1080p pixel sizes, so at 4K they were half their designed size and the text hard to read. The layout file Wheeler writes on first start (SKSE\Plugins\wheeler\user\MainWheel.Layout.ini) took your own display as its reference, which made its scaling do nothing; a new file now uses 1920x1080, the size the defaults are made for, and lets the ammo wheel's text grow with it. An existing file is left as it is, since you may have raised sizes to make up for it; the log now says once what to change (RefW = 1920, RefH = 1080, ScaleText = true), or delete the file and Wheeler writes a new one.
- Inventory Injector (I4) icons stayed off on a fresh install although the settings page showed them on: the I4 loader read the shipped I4.defaults.ini only when a user I4.ini already existed (a player's log: 'I4.ini missing; keeping dedicated feature off'). It now layers the defaults and then your own I4.ini, like every other settings file, and the compiled I4 defaults match the shipped file.
- The wheel's name under the indicator (Inventory Wheel, Magic Wheel) stayed small when the wheel was made bigger, which at 4K left it hard to read. It now also grows with the wheel's Outer Circle Radius (Wheel Size); at the default size and below it is the same size as before.
- The Ammo Wheel's Show Icons switch did nothing: the wheel read only the style preset's or skin's own icon setting. The switch now wins - off hides the ammo icons in the slots, on the skin's art and in the pop-up, whatever the preset says; on shows them wherever the preset or skin has icons. Turning it back on shows them at once.
- Loading a second save in the same session compared its favourites with the first save's, so favourites the two saves did not share could be added to the wheel on the first menu opened. Each loaded save now takes its own snapshot at the load.
- Whether an un-favourited item is still carried is asked of the game's own inventory count, and favourites are read from every inventory entry of an item. In the first two tests of this build an un-favourited Long Bow was not seen as carried and nothing was removed; for each favourite that goes, the scan now logs the game's count, its own sum and what it decided.

## 1.6.0 - 2026-11-07 - untested

### Added
- A Skyrim 1.7.x build (1.7.99 / 1.7.104). The installer now asks which Skyrim you have: SE 1.5.97 / AE 1.6.1170, or Skyrim 1.7.x (needs SKSE 2.3.x and Address Library All-in-One v13 or newer). The 1.7 build is the same source compiled against CommonLibSSE-NG 7.2.0.

### Changed
- Picking the wrong build for your game now says so plainly: 'this build does not support Skyrim <version>; your Address Library is fine', and which installer option to choose. Before, a 1.7 game with the SE/AE build was told its Address Library file was missing.

## 1.5.1 - 2026-11-03 - untested

### Fixed
- **D-pad right opened the ammo wheel with the framework's menu open and a bow out** when the menu does not pause the game. Wheeler reads input before the framework does, so the framework could not stop it. While its menu is open and no wheel is up, no press now reaches any wheel, hotkey or binding of ours, or is consumed by us, so the framework's menu gets every press. Keys can still be rebound on our page, and an open wheel can still be closed.

## 1.5.0 - 2026-10-23 - untested (numbered 1.4.1 until the owner chose 1.5.0 on 2026-10-23 - Weapon Type Slots is a new feature; the first in-game test of the 1.4.1 build, 2026-10-21, was recorded failed; see Fixed)

### Fixed
- A full pull of a trigger bound to a wheel action counted as two presses, so a slot's items shifted two places (the owner, 2026-11-03). The press now happens once, at more than half a pull.
- A number typed into a settings slider stays inside the slider's range.
- 2026-11-03: **a flick of the left stick looked like a second Inventory Wheel** (the owner, 2026-11-03: "there's two inventory wheels
  instead of an inventory wheel and a magic wheel"). Both wheels were always there and correct: the flick is Move Wheel
  Forward / Back, which moves the wheel on screen to another place in the order and keeps showing it. The indicator's lit
  diamond moved and nothing else changed, which reads exactly like a second page holding the same wheel. The stick keeps
  its job, and now the move says so under the wheel's name for four seconds, naming the button that really changes wheels
  (D-pad right by default). Changing wheel ends the message; with the favorites system off nothing new is drawn. The log
  names the role on each open, move and wheel change. In all eleven languages. Saves need no repair: each wheel's kind is
  saved with it and was never lost; an order changed by a flick stays as it is and a flick puts it back.
- 2026-10-24: **two false "DEPRECATED" warnings at every start.** wheeler.log said `'UseSkyrimTheme' is deprecated` and
  `'UseMainWheelTheme' is deprecated` although every AmmoWheel INI the player had set both to false (Njordlinger log
  audit, 2026-10-24). The check ran in the ammo-wheel reskin system's init, before Wheeler reads the AmmoWheel INI, so
  it saw the two flags' compiled defaults (true). It now runs right after the AmmoWheel INI is read at start-up, so it
  warns only when an INI actually turns one on (the shipped preset 1 still does - choosing that preset is the one case
  that warns). No shipped INI changes: none of the files that load by default uses the old keys.
- 2026-10-23: **corpses near the player flew about when the wheel opened** (iSlyy0 on Nexus, 2026-09-19: "corpses go
  haywire when I open the wheel near them. They fly everywhere like crazy."). Opening the wheel slows time (Slow Time
  Scale, 0.5 shipped and 0.2 for many players; the ammo wheel 0.2), so Havok was handed a step a fifth of a frame long
  while fMaxTime:HAVOK - the step it is tuned for - stayed set for real time. A ragdoll resting on the ground and on
  other bodies resolves its overlap as a velocity per unit of time, so the tiny step gave it a huge push, and when time
  came back in one write the bodies flew. While time is slowed, fMaxTime is now scaled by the same factor (never under
  0.5 ms) and put back when time runs normally again - for the wheel and the ammo wheel alike. A value another mod
  wrote meanwhile (Havok Fix retunes it from the frame rate) is left as that mod set it. Stop Time While Open never
  slowed time this way and is unchanged. tools\havok_step_check.bat checks the rules off-game.
  2026-10-24 (test ac90: corpses still everywhere, but no restore line on close): **with SSE Display Tweaks' [HAVOK]
  DynamicMaxTimeScaling on, Wheeler leaves fMaxTime to it.** Display Tweaks sets fMaxTime from the frame time every
  frame, so the value at each close was already its own and the restore was skipped without a word. Wheeler now reads
  SSEDisplayTweaks.ini (and its _custom.ini) when Display Tweaks is loaded, logs once that it leaves Havok's step to it,
  and writes nothing; any other mod found changing the value on three closes in a row is treated the same way for the
  session. A close that finds another mod's value is now logged (debug) instead of passing in silence. 31 of 31 off-game.
- 2026-10-23: **the inventory's 3D item stayed on screen while the wheel was open in a menu** (the owner, long-standing:
  opening the wheel in the inventory hid the menus, but the model of the focused item kept rendering where it was). The
  item is drawn by the game's Inventory3DManager, not by the menu's movie, so hiding the movie never reached it. While
  edit mode hides the menus, the manager's loaded models are now culled each frame (a model the game loads for a new
  selection is caught the next frame), and exactly the models the wheel hid are shown again when the wheel closes in
  the menu or the menu closes under it. A model the game itself had culled is left alone. With "Hide the game's UI in
  edit mode" off, nothing is hidden, as before.
- 2026-10-22: the first test of this build reported the Weapon Type Slots switch missing from the settings page. The build was not at fault: an older test copy of another menu mod, enabled above Perfected Wheeler in the test profile, carried a 2026-09 copy of Wheeler's settings-page files, and that stale copy was the one the game read (the log's page census counted 56 rows, the old file, against 57 in this build). With that copy out of the way the switch shows. The settings page in the Apocrypha Menu Framework now also draws the switch's name and tooltip in the game's language (before, only the legacy page did; the framework page showed English).

### Added
- **Weapon Type Slots** (the owner, 2026-10-20: *"each slot on the inventory wheel is only keyed to a single weapons type ... axes to the same slot and swords to a different slot and so on separating by type"*). A new switch on the settings page, Wheeler Controls > General, right under "Perfected Wheeler Favorites System" (`[Control.Wheel] WeaponTypeSlots` in Controls.ini, **off by default**; it only does anything while the favorites system is on). Switched on, the Inventory Wheel becomes a weapons wheel:
  - A weapon you favorite goes into the first slot that already holds a weapon of the same type and still has room (Max Items Per Slot); if there is none, into the first empty slot; if there is no empty slot either, it is not added and the HUD says the slot is full. Swords, daggers, war axes, maces, greatswords, battleaxes, warhammers, bows, crossbows, staffs and fist weapons each keep to their own slots - battleaxes and warhammers are told apart by the game's warhammer keyword. The type is read from what is already in each slot, so you can still move slots around freely.
  - Anything that is not a weapon (armour, shields, clothing, jewellery, potions, food, scrolls, ingredients, torches and other misc items, ammo) is not added to the wheel when you favorite it.
  - The shout slot (top) and power slot (bottom) stay locked and keep taking shouts and powers; spells still go to the Magic Wheel. The category set for each other Inventory Wheel slot is ignored while the switch is on, and used again when you switch it off.
  - Off, nothing changes from 1.4.0.
- The switch's name and tooltip are in all eleven languages; setting-page rows can now name translation keys in their descriptor.

### Changed
- The Favorites Menu tab now has two switches at its top, SkyUI Categories and By Type, and it changes with them: the Inventory Wheel dropdowns show for whichever one is on. By Type replaces the Weapon Type Slots switch on the General tab and gains a dropdown for each unlocked slot, so a slot can be set to one weapon type, to potions or to poisons, or left on Auto. Turn one switch off to turn the other on; with both off, favoriting adds nothing to the Inventory Wheel. A Weapon Type Slots setting already on carries over.

## 1.4.0 - 2026-10-08 - working

### Changed
- **Every slider on the settings page is a precise slider** (rule 68): a keyboard or D-pad nudge moves one unit of the shown digit instead of 1% of the range. The two count sliders (slots, wheels) and the generated setting rows.
- **Spell casting, the summon refund check and the alchemy description log read the player's values only once the player is placed in the world** (the main-menu crash class found in HUD Position Manager, 2026-09-29). The wheel only opens in play, so nothing a player sees changes.
- **Keys are read again while the game runs** (the owner: *"Wheeler and back pocket should both read their keys at runtime ... So it doesnt need a restart"*). On every menu close Controls.ini's write time is compared; a newer file is read and every binding re-bound, so a key moved on Unbind Vanilla Controls' Controls page (or in the INI) works at once.
- **Wheeler's own settings window is gone** (the owner, 2026-09-28: *"we should remove the standalone Wheeler page and just use the AMF one"*). The settings live only on the Apocrypha Menu Framework page, which draws the same panels; the settings key, DevBench's `wheeler.page open` and the ShowOnLoad flag now open the framework's menu on Wheeler's page. DevBench's get / set / rebind / unbind still run every frame without a window, through the same capture and write code the framework page uses; `rebind` now also returns the row's `notice`.

### Fixed
- **Chinese, Japanese and Korean names no longer show missing-character boxes on the wheel** (bsllyseye's Nexus bug report, 2026-10-08, "Issue of Character Mapping": 绊 in 绊索, Tripwire, drew as a box although the game's own menus show it). For those languages the wheel's font held only the 2,500 most common Chinese characters plus Wheeler's own text, and the wheel shows the game's names. It now also takes every character of the game's spell, scroll, shout, weapon, armour, ammunition, potion, ingredient, book, misc item and light names - including every mod's - when the game's data has loaded. The full CJK block would make the font texture too large; this adds only the characters that can appear.
- **The framework's launcher text is translated and no longer says the page is an overlay of its own.** The three strings the menu framework shows for Wheeler (explanation, button, pending line) were English in all eleven languages and described the standalone window removed in this version; they now say the page is in the framework's menu, in every language.
- **The DLL no longer records the build machine's folder** (rule 45: the build runs in the shared build environment and links with /PDBALTPATH), so the packaged DLL and PDB carry no user or project path.
- **The settings page says how to put the wheel on a button an in-wheel action uses** (borokoshow, 2026-09-28: *"I couldn't use LT as modifier and LB as wheeler button"*). Since 1.3.7 the page allows an opener on such a button (LB is Activate Secondary, RB Activate Primary) once the opener has a modifier - but setting the button before the modifier was refused with only "not bound - that key is already used by Remove", which read as "impossible". That refusal now adds "- set this row's modifier first, then the key opens the wheel while the modifier is held", in all eleven languages. Proven in game: LT held + LB opens the wheel with a real controller (the owner) and with injected presses.

## 1.3.9 - 2026-09-27 - working

1.3.8 was never posted; this is the release of its change plus:

### Fixed
- **The log level setting works.** debug.ini was opened from a path written with single backslashes, which C++ reads
  as escape characters, so the file was never found and wheeler.log ran at trace whatever `uLogLevel` said (since
  1.1.4). The path is fixed, the shipped `uLogLevel` is 2 (info) like every other mod of ours, and info is also the
  level when the file is missing.

## 1.3.8 - 2026-09-27 - working

### Changed
- **Missing gear keeps its wheel slot by default** (`[WheelBehavior.KeepMissing] KeepGears = true`, was false). A
  weapon, armour piece, torch or ammunition that leaves the inventory - put away by a loadout (Simple Loadout System
  for Controller), carried by a follower - stays on the wheel shown as missing and works again when it comes back,
  instead of being removed from the wheel. The owner, 2026-09-27: *"I'd rather just ship perfected Wheeler with keep
  missing items on by default than add a special measure"*.
- **Existing configs are upgraded once.** A wheelBehavior.ini written before 1.3.8 carries the old `KeepGears = false`
  and the default backfill never changes an existing key, so a config without the new `DefaultsRevision` marker gets
  `KeepGears = true` on first load, and the marker; the settings page writes the marker too, so a player who turns it
  off again keeps it off.

## 1.3.7 - 2026-09-22 - untested

### Changed
- **QuickLoot IE's loot menu is recognised.** Wheeler knew `LootMenu` (QuickLoot / RE) and `LootMenuCF` (EE Container
  First) but not `LootMenuIE`, so neither of its loot-menu behaviours applied to QuickLoot IE: with
  `LootMenuOverride = false` the wheel was supposed to refuse to open while a loot menu is up, and with it on the
  menu is hidden first. Instead the wheel opened over the open loot menu and pushed the vanilla pause, and the game
  stopped responding (the owner, 2026-09-22: *"Wheeler worked but now the game is not responding after activating it
  in a quickloot popup"*). The name is now in every list that names the loot menus - the open gate, the input
  tracking, the activation context and the ammo wheel's.
- **LT can be the wheel's modifier and LB the button that opens it** on a controller (reported to the owner,
  2026-09-22: *"I couldn't use LT as modifier and LB as wheeler button"*). The settings page refused both: LT is
  Previous Item and LB is Activate Secondary, and it treated those as taken. They only act while the wheel is open,
  and the opener and its modifier act while it is closed, so the page now lets an opener's modifier share a button
  with an in-wheel action, and lets an opener share one when that opener has a modifier set (a bare opener on LB
  would close the wheel every time Activate Secondary was meant - set the modifier first). At run time nothing
  changes: a chorded opener that opens or closes the wheel already returns before the button's in-wheel action
  runs, and without the modifier held the button does its in-wheel job.
- **The wheel opens on Q on the keyboard**, the vanilla Favorites key, since the wheel takes the Favorites menu's place.
  The owner, 2026-09-22: *"wheeler should be defaulted to the vanilla favorites menu key which is q in the next update"*.
  Was G.
- **Items cycle on R (next) and E (previous)** while the wheel is open - Q, which was Previous Item, is the toggle now
  (the owner: *"r for next, e for previous"*).
- The compiled keyboard defaults now match `Controls.defaults.ini`: the compiled values had wheel cycling on E/Q and item
  cycling on the mouse wheel, the reverse of the file players get, so Restore Defaults could land somewhere a fresh
  install never does (rule 16). Both now say: toggle Q, next/previous item R/E, next/previous wheel mouse wheel up/down.
- A saved `Controls.ini` keeps its own keys; the new defaults reach a fresh install and Restore Defaults.

## 1.3.6 - 2026-09-20 - untested

### Added
- **The wheel can be turned.** The owner, 2026-09-20: *"make a way to rotate a wheel ... press L3 to rotate the wheel
  with the left stick so that the slots order stays the same but rotates visually around the center so if slot 0 is at
  the top then you could rotate the wheel as a whole to make it on the bottom"*. Open the wheel, press **Rotate Wheel**
  (L3 by default) and the ring is held; the left stick then turns it like a knob - grab it where the stick points, turn,
  and the ring follows. On keyboard and mouse the cursor does the same. Press the button again, press the exit button,
  or close the wheel to let go.

  Only the ANGLE moves. No slot changes place in the order, nothing is swapped, and the turn is saved with the wheel,
  so it is still where you left it next time. While the ring is held the highlight stays put, because the stick is
  saying where the ring should point rather than which slot is wanted. `SnapRotationToSlot` (on by default) settles the
  ring on the nearest slot boundary when you let go; turn it off to leave it exactly where it was.

  **On keyboard and mouse the gesture is the left button, and only in the inventory** (the owner, same day). In edit
  mode the left button already adds the hovered item, so the press now only arms: move the mouse while it is held and
  the wheel turns instead, let go without moving and it is the add it always was. Outside the inventory the left button
  is the item's own activation and is left alone, and the controller's primary still adds on the press.

  Rotate Wheel is a binding like any other - keyboard row and gamepad row on the Controls page, and a line in the
  edit-mode hints. Because it takes L3, the edit-mode hints toggle now ships unbound on the controller; it only ever
  worked inside edit mode, where the hints are shown by default, and it can be bound to any free button.

### Changed
- **Move Wheel Forward and Back ship on the left stick's right and left** (285 / 284). The shipped `Controls.ini` has
  said so since 1.3.1 while the compiled defaults still said "unmapped", which is a rule-16 disagreement and meant a
  fresh install had no way to reorder wheels with the pad. The owner, 2026-09-20: *"we need to make it so that you can
  still use l3 to move wheels back and foreword in order with l3 left and l3 right while the rotation event is not
  active"* - and they do: the stick only turns the ring while a turn is in progress, and moves wheels in the order the
  rest of the time.
- **R3 carries two meanings, one per context** (the owner, 2026-09-20: *"lets make the click r3 to move slot an out of
  inventory function too and move hints toggle to r3 in the inventory only"*). Outside the inventory R3 picks a slot up
  and puts it down - moving slots is no longer an edit-mode-only thing, the wheel being open is enough. Inside the
  inventory the same click shows and hides the edit-mode hints, which is where that toggle now lives. The two can never
  answer at once, so they share the button; the settings page allows the pair rather than refusing it.

  A key may now hold more than one action generally: bindings are appended to a list per key instead of the second one
  silently erasing the first, and each action's own context guard decides whether it does anything.
- **The ring can be turned in the inventory too.** Turning was refused in edit mode because L3 shipped as the edit-mode
  hints toggle and the two would have fought over the button; the hints toggle ships unbound on the controller now, so
  the refusal is gone.
- **Auto Center Rest Snap is on by default, and lives on the Controls page's Gamepad tab** (the owner, 2026-09-20). It
  is a controller navigation setting, so it belongs beside the controller's bindings rather than in Wheel Behavior.
  Letting the stick come home now puts the cursor back at the centre, so no slot stays highlighted from a push the hand
  has already finished.

## 1.3.5 - 2026-09-20 - untested

### Changed
- **Time stops completely while the wheel is open, by default.** The owner, 2026-09-20: *"lets also ship it at time
  stopped all the way while wheeler is open"*. `StopTimeWhileOpen` now ships ON, which takes the vanilla pause path
  (`kPausesGame`) and never touches the global time multiplier. That is also the one path clear of the standing
  suspicion behind iSlyy0's report of corpses flying when the wheel is opened near them: the slow-motion path shrinks
  the physics step Havok is tuned for, and this one does not step physics at all.
- **Activate Primary and Activate Secondary are now Add and Remove**, on the Controls page and in the edit-mode hint
  panel, in all eleven languages. The descriptions lead with what the button does in edit mode - add the item to the
  slot, take it out again - and mention the equip behaviour second, which is the order a player meets them in.
- **New controller defaults:** the D-pad changes WHEEL (right = Next Wheel, left = Previous Wheel) and the triggers
  step SLOTS (RT = Next Item, LT = Previous Item). They were the other way round. An existing `Controls.ini` keeps
  whatever it already has; this is the fresh-install shape.

### Fixed
- **A second edit-mode gate in the input dispatcher** (`IsEditModeOnlyAction`) silently dropped R3 and the wheel-order
  moves in gameplay even after the actions themselves had been opened up - the action's own log never fired because the
  press never reached it. Found by the input spy's one line, `skip direct binding action=PickUpSlot reason=editModeOnly`,
  after two readings of the code had not; those three actions guard themselves and are off that list.
- A ring still held from an earlier L3 swallowed R3 and the wheel-order moves without a word; they now settle the ring
  first and act in the same press.
- `Controls.defaults.ini` carried `LeftStickWheelControl` and `StopTimeWhileOpen` twice, one block after the other.

## 1.3.4 - 2026-09-19 - untested

### Fixed
- **A button the ammo wheel uses can now also be bound to a main-wheel action.** The owner, 2026-09-19: *"D-pad right
  is used by the ammo wheel, but the ammo wheel is contextual and should not interfere with the functioning of the
  normal wheels ... we need to make it so that D-pad right can be bound to D-pad right, even if it's being used by
  ammo wheel."* The settings page refused it, naming the ammo wheel as the holder.

  The standing rule was always that two functions which can be active AT THE SAME TIME may not share a button - and
  an ammo-wheel action and a main-wheel action never are, because only one wheel is ever open. So the refusal now
  applies within a wheel's own settings, and across the two only for the rows that OPEN a wheel: those are pressed in
  gameplay, where both would answer at once, and they still refuse each other.

  Nothing was needed at the press itself: with the main wheel open, the ammo wheel's toggle already stands down
  (`ToggleAmmoWheel` returns at once unless the main wheel is closed), the dispatcher sees no state change and falls
  through to the main-wheel action on the same button. With the ammo wheel open, that button closes it, as before.

## 1.3.3 - 2026-09-18 - untested

### Fixed
- **The Address Library guard now runs before SKSE::Init.** CommonLibSSE-NG's Init opens the Address Library itself, so the guard added for a missing file sat after the very call that fails on it and never ran; oproso's log (Perfected Wheeler 1.3.2, 2026-09-18) showed the banner, then CommonLib's bare 'failed to open address library file', and no [AddressLibrary] line. The check is now the first thing after the logger, so a missing file is named - game version, file, folder - and the plugin loads inert.

## 1.3.2 - 2026-09-17 - working

### Fixed
- **Custom wheels can be deleted again** (littlefot, Nexus, 2026-09-17: *"a wheel that has been added cannot be deleted ... nothing happens and the wheel remains in the list"*). Since 1.1.8 every new wheel is born with the slider's count of empty slots, but the delete still demanded a wheel with no slots at all, so the edit-mode secondary press on an empty wheel silently did nothing. A wheel that holds no items is now the deletable one; the log says `DeleteWheel: deleting wheel idx=N` or why it refused (only wheel, still holds items, or one of the two favorites-system wheels).

## 1.3.1 - 2026-09-17 - working

### Added
- **Left stick controls the wheel** (General tab, on by default; the owner, 2026-09-17: *"a toggle that prevents player movement mapping to the left stick while in the wheel menu"*, *"The whole point of dropping left stick movement is so that we can map a control to it for the wheel menu"*, *"we can have the move wheel forward set to the left stick"*). While the wheel is open the left thumbstick is consumed - the character stops moving - and its four directions are controller buttons 282-285 (Left Stick Up / Down / Left / Right) that any wheel action binds to; a flick past 0.6 presses, returning inside 0.3 releases. **Move Wheel Forward ships on Left Stick Right and Move Wheel Back on Left Stick Left** (both were unbound on the controller since 1.2.8); a Controls.ini that still has both at 0 gets the stick defaults once and is marked. The page's Rebind takes a stick flick for those rows. Off, the stick moves the character as before.
- **Stop time while the wheel is open** (General tab, off by default; the owner: *"a toggle for fully stopping time while in menu"*): the wheel opens on the vanilla pause path (the same one SlowTimeScale = 0 uses) whatever the slow-time scale says.
- The driving tool gained `op=stick x y`, which feeds one left-stick sample through the same code the input hook uses (the bench cannot synthesise a thumbstick event).

### Changed
- The binary now calls itself **Perfected Wheeler** (log banner, the framework's mod list entry, the version resource); the 1.3.0 rename reached only the page and package names.

## 1.3.0 - 2026-09-17 - working

### Added
- **Perfected Wheeler Favorites System** - one master toggle on the General tab (Wheeler Controls), on by default, that gates everything below: off, Wheeler behaves exactly as 1.2.9 did (the owner: *"make sure that all of the changes we're making is gated on the favorites system toggle ... so it doesn't bleed into the non favorites wheeler"*). It lives in Controls.ini, so the presets carry it.
- **Favorites go to designated slots** (the owner on the Nexus page, 2026-09-17: *"a toggle that adds a new system that allows you to set what each slot holds and when you favorite an item it goes to the designated slot immediately which makes it more in line with being a replacement for vanilla favorites menu"*, and *"make this its own sub tab under wheeler behavior tab"*). **Two wheels ship on install** now (the owner: *"a second separate wheel that's built in as already made like the current one on install and give it the same treatment but for the magic menu and its skyui categories"*): the **Inventory Wheel** with ten slots and the **Magic Wheel** with five, named under the wheel indicator and remembered by role in the save. Opening the wheel inside the Magic menu shows the Magic Wheel, inside the Inventory menu the Inventory Wheel, and closing it puts back the wheel you had, so gameplay does not inherit the menu's wheel (the owner: *"these labels aren't cosmetic only, we should also make it so that the magic wheel is opened by default in the magic menu"*). A new **Favorites Menu** tab, first under Wheel Behavior: a category for each slot position of each wheel. The categories are the SkyUI tabs - Weapons, Apparel, Potions (poisons included), Scrolls, Food, Ingredients, Spells, Powers, Shouts - plus Worn Armor, Ammo, Torch and Any; slot 1 is the bottom of the wheel and the numbers run clockwise. The Inventory Wheel's defaults from the bottom are Powers (locked), Melee Weapons, Ranged Weapons (bows, crossbows, staffs), Apparel, Potions, Shouts (the top slot, locked), Scrolls, Food, Ingredients and Misc (torches and other equippable misc items) (the owner: *"as a preliminary default, we set it so that each tab corresponds to one category"*, *"powers go to the bottom of the wheel visually and shouts go to the top visually"*, *"ranged weapons should get their own slot separate from melee and ammo wheel makes ammo getting a slot irrelevant"*, *"misc category gets a slot for equippable items like the torch"*); the two locked slots take their category whatever their settings say and Pick Up / Drop leaves them in place. The Magic Wheel's are the five schools in SkyUI order: Alteration, Illusion, Destruction, Conjuration, Restoration. A spell is filed under the school of its costliest effect, as the magic menu files it. A new wheel made later gets ten slots while the system is on. Apparel excludes the four main worn pieces (head, body, hands, feet), which are the separate Worn Armor category and assigned to no slot by default - shields, rings, amulets, cloaks and a mod's lantern are apparel and land in the apparel slot (the owner: *"there are armor category items that aren't worn on those slots like the shield and lanterns from other mods"*). With the toggle on, favouriting something in the inventory, magic, container or barter menu puts it straight into the first slot on any wheel whose category takes it - the Inventory Wheel then the Magic Wheel for an exact match first, then a slot marked Any - with a HUD line saying which wheel and slot. The system ships on. A Spells slot takes any school; a Shouts and Powers slot takes both. Worn armour is the four main pieces - a helmet counts by its hair slot too, as vanilla helmets are built. Favourites you already had stay where they are: the first read after a game loads only takes the snapshot, so only what is favourited from then on moves. Un-favouriting removes nothing. A form already anywhere on the receiving wheel is not added twice, and a slot at Max Items Per Slot says it is full. The read runs on the game thread every 20 frames while one of those menus is open and once more when it closes. The settings live in wheelBehavior.ini, so the presets on the General tab save and restore them with everything else.
- The driving tool gained `op=favorites` (`sub=scan` forces a read; `sub=mark` and `sub=adopt` are test-only ways to favourite items and to route every current favourite; the state carries the categories, the resolved wheel indexes, counts and the last action), `op=wheels sub=reset|activate`, and the `op=slot` readout names the wheel and no longer says Unknown for spells and shouts.
- **Renamed to Perfected Wheeler - Apocrypha Menu Framework** for the page, the package and the distro folder; the repo, the ledger key and every file name inside the package stay as they were. The binary's own display string still reads Wheeler - Refined in this version (the proven DLL was not rebuilt after the proof).

### Proven
- 2026-09-17 18:29-18:33 on Njordlinger Test (SE 1.5.97), driven through DevBench on the owner's populated save: the two named wheels made with 10 and 5 slots, 31 favourites routed to the expected slots and 19 left alone for the expected reasons (worn armour, ammo, gold), the Magic menu opening on the Magic Wheel and the Inventory Wheel restored on close, the locked slots refusing pick-up and drop, the master toggle off routing nothing. The owner's own rounds earlier that day drove the corrections (helmet biped mask, slot 1 is the bottom, powers and shouts split, ranged weapons, misc).

## 1.2.9 - 2026-09-17 - untested

### Added
- **The Address Library check speaks before CommonLib can fail** (oproso on the Nexus page, 16-17 Sep 2026, Fluorine on SteamOS: *"wheeler.dll - CommonLibSSE-NG/include/REL/ID(219): failed to open the address library file"*, the same from our CNO patch). That line is CommonLibSSE-NG's, raised the first time an address is resolved, and it names neither the file it wanted, the folder it looked in nor the game version it decided on - under Proton any of the three can be the wrong one. Before this plugin resolves anything it now makes the same decision CommonLib will make and writes it to the log: the runtime detected and the executable it was read from, the exact file (`versionlib-<v>.bin` for AE, `version-<v>.bin` for SE), the working directory that path is relative to, and whether the file is there - and whether it is there beside the executable instead, which would mean the working directory is the problem. When it is missing, a message names all of that and the plugin loads inert; the game carries on. `src/bin/AddressLibraryGuard.h` is self-contained so every mod of ours on CommonLibSSE-NG can carry it.

## 1.2.8 - 2026-09-17 - untested

### Added
- **Pick Up / Drop Slot** (Barbadoza on the Nexus page, 2026-09-17, asking to reorient a loaded wheel without rebuilding it; the owner's shape of it: *"click the slot with r3 and move it to the desired position then click to release"*). In edit mode, one press picks the highlighted slot up with everything in it - the slot keeps its highlight while the cursor moves away, so the hand is visible - and a second press on another slot drops it there: the two slots swap places, full or empty, so nothing else on the wheel moves (the owner, 2026-09-17: *"make it swap places if another full slot is selected to move the current slot to"*). A press on the slot in hand puts it back, and so does closing the wheel or changing wheel. Defaults: **V** on the keyboard, **R3** (right stick click) on the controller; both rebindable on the Wheeler Controls page, and the edit-mode hints list the new row. A slot removed or added while one is in hand puts the hand down first, because the slot numbers change under it.
- The two controller buttons for moving a whole WHEEL forward and back now ship unbound (still rebindable): R3 belongs to the new bind, and the back button had been sharing L3 with the hints toggle since upstream, which the load-time collision report of 1.2.5 would have named on every start.
- The driving tool gained `op=slot` (`sub=hover index=N`, `sub=pickup`, or no sub to read): the active wheel's slots in order, plus the hovered and held indices, so a pick-up and drop is proved by reading the order before and after. A Controls.ini from before 1.2.8 that still has Move Wheel Forward on R3 (the old default) is updated on load, with a line in the log, so the new bind is not dead on an existing install.

## 1.2.7 - 2026-09-17 - untested

### Fixed
- **Japanese (and every non-Latin script) draws on the wheel** (littlefot on the Nexus page, 2026-09-17: with `font = japanese` the Japanese face loaded, the log read *"Language 'japanese' - using GlyphPreset 3 (Latin Full)"*, and 火炎 / 治癒 came out as `????`). The folder name in FontConfig.ini was compared case-sensitively against `Japanese`, so a lower-case folder - which Windows opens just the same - fell through to the Latin presets and the atlas held no kana or kanji at all. The atlas is now BUILT rather than picked: the preset the player chose (the English fallback strings need it), the built-in ranges of the folder's script matched without regard to case, the built-in ranges of the GAME's language (a Japanese game shows Japanese item names on the wheel whatever the folder says), and every character of the loaded translation. When the chosen face lacks the script - Segoe UI has no kana, hangul or hanzi - a Windows face that has it is merged in for the missing glyphs (Meiryo / Yu Gothic / MS Gothic for Japanese, Malgun Gothic for Korean, Microsoft YaHei / SimSun for Chinese, Leelawadee UI for Thai), so no font folder is needed for those languages any more. The atlas is rebuilt once the translations are loaded and again whenever the language is switched, outside a frame. Chinese uses Dear ImGui's 2500 common simplified characters plus everything the translation contains rather than the full 21000: at the wheel's 64 px rasterisation the full set would need an atlas taller than Direct3D allows.
- The driving tool gained `op=font`: the face and merged face in use, the folder and game scripts, the glyph count, the atlas size and one probe glyph per script (kana, hangul, hanzi, Cyrillic, Thai), with `lang=` to switch language first - so the fix is proved by reading the atlas, not by squinting at a capture.

## 1.2.6 - 2026-09-16 - untested

### Changed
- **Disable Vanilla Favorites Menu ships ON** (the owner, 2026-09-16: *"wheeler should have a toggle to turn off favorites menu"* - the toggle existed on Wheeler Controls since 1.1.5 but shipped off, so from the player's side there was no such thing). The wheel takes the place of the Favorites menu in this fork, and a vanilla Favorites control that is still live also keeps its buttons: the game refused to give D-pad up to Toggle POV while Favorites held it. `DisableVanillaFavoritesMenu` now defaults to true in the compiled default, in `Controls.defaults.ini` and on the settings page; anyone who wants the vanilla menu back switches it off there. No other behaviour changes.

## 1.2.5 - 2026-09-16 - untested

### Fixed
- **The D-pad moves the tab bar the NAV CURSOR is on, including a bar nested inside another** (the owner, 2026-09-16: *"wherever the nav box is should be considered to be active for navigation because otherwise you have to click every single row and even after clicking it still falls back to that top tab navigation"*). A section can draw a bar inside a bar - Wheeler Controls, then Input Bindings, then Mouse and Keyboard - and only the outermost was being declared, so the nested ones never moved and the press always went back to the top bar. Every bar now registers itself as it draws, and the section picks the one the cursor is actually on; when it is on none of them the DEEPEST bar drawn wins, which is the one the player opened their way into. Focus is only known once a tab item has been submitted, so a bar is judged on what was seen last frame and the request applied on the next - the same one-frame handover the framework uses for its own bar, which is what keeps a press, a mouse click and the tab-list popup from fighting over what is open.
- **A wheel key sharing a button with another Wheeler binding is reported at load** (the owner, 2026-09-16, choosing this over leaving it: *"do 1"*). The settings page refuses a colliding rebind - it is what reported that RT was already Next Wheel - but that check lives in the page, and the wheel key can now be set from OUTSIDE it: Unbind Vanilla Controls writes it into this file from the game's own Controls page, which never passes through the page. A collision could be written in and the wheel would quietly answer two purposes. Nothing is changed automatically - the binding a player set is theirs, and guessing which to drop would be worse than the collision - but it is named in the log, so "the wheel key also does something else" is one search away rather than a mystery.
- **The D-pad walks this mod's OWN tabs inside a section, not just the framework's page tabs** (the owner, 2026-09-16: *"the nav box behaves properly on the main tabs of the mod page for Wheeler, but when going to the other tabs within those tabs, it does not"*). The framework can only see the tab bar IT submits, so the bar each section draws for itself was invisible to navigation and left/right did nothing there. AMF 1.8.7 added `AMF_DeclareInnerTabs(count, current)` for exactly this case; each section now declares its own bar at the start of its frame and applies the tab the D-pad asked for, for one frame only, so a press, a mouse click and the tab-list popup never fight over what is open. Which tab is open is remembered per section, because the framework has to be told before the tab items are submitted. A framework without that export returns nothing and the bar behaves exactly as it did, so this is safe on an older AMF.
- **A refused bind is visible on the wheel, not just in the log** (the owner, 2026-09-16: *"refused wheel bind should give feedback"*). Both refusals added in 1.2.4 - the slot already holds that item, and the slot is full - returned silently, so a full slot was indistinguishable from a dead button; the owner pressed bind four times over before the log explained why nothing happened. The entry is now nudged with the same interpolator an activation bumps, at HALF the scale, so it reads as "heard you, did nothing" rather than as a confirmation. There is no error sound to use here: that feedback was removed for CommonLibSSE-NG compatibility.

## 1.2.4 - 2026-09-16 - untested

### Fixed
- **The items-per-slot limit is enforced when you bind, not silently when the wheel loads** (the owner, 2026-09-16: *"wheeler default should be set to 5 items per slot"* - it already was, everywhere, which is what led to finding this). `MaxItemsPerSlot` defaults to 5 in the compiled settings, the settings page and the shipped INI, but the only place it was applied was deserialisation, where a slot over the limit is truncated with "excess items will be lost". So a sixth item could be added quite happily in edit mode and then disappear at the next game load. A bind that would take a slot past the limit is now refused outright and says so. The check sits after the duplicate check on purpose: re-binding something a full slot already holds still works, because that path only moves the selection and adds nothing.
- **A slot cannot hold the same item twice** (the owner, 2026-09-16, after the cross-slot move was confirmed working: *"you can also add duplicate items to the same slot and just add more entries. So you can have like four different entries on the same slot of the same sword which is a gap we need to fix"*). The move above sweeps OTHER slots, so binding the same item to the slot it was already in kept stacking copies. Binding an item a slot already holds now selects the existing one instead of adding another. It still counts as a bind, so other slots give up their copies as before. Two genuinely different instances are unaffected: a second sword carries its own unique id - the same distinction the move uses - so a differently enchanted or tempered duplicate of the same base form can still sit beside the first, which is what the insert-after-selected behaviour was there to allow.
- **Binding an item to a second slot MOVES it instead of leaving a copy behind** (the owner, 2026-09-16: *"whenever you bind a item to a Wheeler slot and then you bind it to another slot, that it moves the binding from one slot to the other instead of duplicating it"*). Binding in edit mode added the item to the slot under the cursor and did nothing about the slot that already held it, so the same item ended up in both and had to be deleted from the old one by hand. The bind now reports which item it added, and every OTHER slot on that wheel drops its copies of it. Two items of the same base form are still told apart: weapons and armour carry a unique id, because two of the same sword can be enchanted or tempered differently, so only a genuine match is swept. Only the CURRENT wheel is touched - the same item on another wheel is far more likely to be deliberate, since keeping separate sets is what several wheels are for.

- **A modifier value that is not an input code is read as "no modifier" instead of breaking the wheel** (the owner, 2026-09-16: *"maybe we could let wheeler accept either 0 or -1"*). `toggleWheelModifier` means "none" as 0, but -1 is just as reasonable a convention - it is what One Click Power Attack uses - and Unbind Vanilla Controls, which now sets this key from the game's own Controls page, wrote -1 here by mistake. The value is read UNSIGNED, so -1 arrived as 4294967295 rather than as anything obviously wrong: the modifier then matched no button, and the wheel simply stopped opening with nothing logged anywhere to say why. Any value past the end of the SKSE input range (281) is now taken to mean no modifier, and says so in the log once, so a settings writer using the other convention cannot silently disable the wheel.

## 1.2.2 - 2026-09-15 - untested

### Fixed
- arming a keymap row armed EVERY row sharing its INI key, so the wrong row swallowed the press (the owner, 2026-09-15: 'when I unbound it and then press rebind and then D-pad, it remains unbound'). Capture was keyed by the INI key alone, but the key is not unique - toggleWheel, nextItem, prevItem and most others exist in BOTH InputBindings.MKB and InputBindings.GamePad - so arming the gamepad Toggle Wheel row also armed the keyboard one, and whichever drew first consumed the code: the keyboard row took the D-pad press and refused it as a controller button. Rebinding a row to the value it already held looked like it worked because nothing changed either way, which is what made this so hard to see. Capture and the row notices are now keyed by section and key together, on both the framework-hosted page and Wheeler's own overlay.

## 1.2.1 - 2026-09-15 - untested

### Fixed
- a keymap row could not be rebound after it was cleared, because capture accepted a code from ANY device (the owner, 2026-09-15: 'wheeler wont let me rebind the dpad after unbinding it'). With the gamepad Toggle Wheel row empty, the capture took mouse-left (256) and the duplicate-binding check then refused it against Activate Primary, which holds 256 on the keyboard side - so every attempt failed for a reason unrelated to the button being pressed, and the row could never be filled again. The captured code's device must now match the row's device: a controller row takes only controller buttons (code 266 and above) and a keyboard row only keys and mouse buttons, with a refusal notice saying so in all eleven languages. The fault predates the Unbind button; clearing a row is what made it reachable.

## 1.2.0 - 2026-09-15 - untested

### Added
- an Unbind button beside Rebind on every keymap row, in both the framework-hosted page and Wheeler's own overlay (the owner: 'wheeler needs to have an unbind button/key button next to each button bind site'). It writes 0 - the value the readers already treat as not bound and the one the row prints as 'Unbound' - through the same ValueStore write and dispatcher rebuild a rebind uses, and is disabled while the row is already unbound or another row is capturing. Until now a key could only be swapped for another, because a capture that produces 0 is rejected as unbindable, so giving a key back meant editing the INI by hand. The button's label is translated in all eleven languages, and DevBench op wheeler.settings unbind drives the same path.

## 1.1.9 - 2026-09-14 - working

### Fixed
- Max Items Per Slot steps one at a time from 1 (the owner: 'as soon as you move it off of one it goes to 10 ... it's one two three four five and so on'). The slider's minimum was 10 in Wheel Behavior's descriptor and the INI reader clamped the value to 10-64, so the shipped 1 jumped to 10 on the first move and a saved 1 read back as 10; both ranges are now 1-64.

### Removed
- Settings Page Key and Settings Page Button (Gamepad) are gone from Wheeler Controls (the owner: 'we don't need a settings page bound button or a settings page bound key either since it's just through AMF'). They are no longer read from Controls.ini and stay unbound; the settings are reached through the Apocrypha Menu Framework.

### Changed
- Max Items Per Slot ships at 5 (the owner: 'i want the default set to 5 per slot'; was 1). Compiled default, the descriptor's default and wheelBehavior.factory.ini match; a saved value is kept until Reset to defaults.

## 1.1.8 - 2026-09-14 - working

### Fixed
- Every new wheel has slots, and the first wheel is always there (the owner: 'can you make it so that wheeler starts with an 8 slot wheel already made', 'i want every new wheel made to have the same number of slots as the slots slider dictates'). PushWheel and AddWheel - behind the settings page's create-first-wheel button, edit mode's add wheel and the reset - made wheels with no slots; a new wheel now gets the slots slider's count (the active wheel's), eight when there is none. A save holding a wheel with no slots (the owner's test save: a 43-byte record, one wheel with an empty entries list) gets it filled on load. A game started with coc from the main menu sends neither kNewGame nor kPostLoadGame, so the first-wheel check also runs about once a second in a running game (never on the main menu or a loading screen). Falsification episode 41.

## 1.1.7 - 2026-09-14 - working

### Fixed
- The wheel no longer opens while the Apocrypha Menu Framework's menu (or another mod's input-taking framework window) is open (the owner: 'I don't like that you can activate wheeler with d-pad down while AMF is running'). OpenWheeler refuses while the framework reports a blocking window, which covers every way in (keyboard toggle, controller press, D-pad hold), and a D-pad toggle direction is not armed as a hold there, so no delayed tap is replayed into the framework's navigation. Keys captured for rebinding on the framework-hosted page are unaffected.

## 1.1.6 - 2026-09-14 - working

### Fixed
- The Advanced settings toggle now hides the advanced sections' tabs (the owner: 'the advanced settings toggle doesnt hide the advanced settings tabs'). With it off, the sections after Wheeler Controls, Wheel Behavior and Ammo Wheel were still listed in the framework's tabs and only showed a one-line notice, because the framework listed every section it was given at registration. Apocrypha Menu Framework 1.8.3 adds AMF_SetPageVisible; Wheeler calls it at registration and from whichever section is drawing, so turning the toggle off (or loading a preset) removes those tabs on the next frame and turning it on brings them back. With an older framework or SKSE Menu Framework the notice stays as before.

### Removed
- Open In Favorites Menu and Edit Mode In Favorites Menu are gone from Wheeler Controls (the owner: 'wheeloer takes the place of the favorites menu so we dont need the settings to allow wheeler to activate in the favorites menu either'). They are no longer read from Controls.ini and keep upstream's behaviour (both on); Controls.defaults.ini drops them, and Disable Vanilla Favorites Menu's description now says Wheeler takes the menu's place.

## 1.1.5 - 2026-09-14 - working

### Fixed
- Disable Vanilla Favorites Menu did nothing on the controller (the owner: 'the toggle didnt disable the favorites menu'). The check compared the user event looked up with Wheeler's remapped input code (mouse +256, gamepad 266 + GetGamepadIndex) - a code the game's control map does not store, so on the controller (D-pad Up is XInput 0x0001) and the mouse the lookup was always empty and the menu still opened; only the keyboard matched. It now asks ControlMap::GetUserEventName with the button's own code, only in gameplay (IsGameplayContextForPassThrough, so D-pad Up still scrolls lists in menus), never for a wheel toggle or a Wheeler-bound key, and a replayed D-pad tap that would open Favorites is dropped too. The shared userEventName lookup used by movement/pause passthrough is unchanged. Falsification episode 40.

## 1.1.4 - 2026-09-13 - untested

### Changed
- The log level is a setting: `[Log] uLogLevel` in `debug.ini`, 0 = trace (shipped) to 6 = off. Release builds were pinned to info, which left bug reports without the detail the log is for.

## 1.1.3 - 2026-09-13 - untested

### Fixed
- The highlighted item's damage or armour figure was drawn on top of its name ("Iron War9Axe"): the shipped stat text and stat icon offsets were 0/0 while the descriptor's own defaults put them 130 px below the name with the icon beside them at a fifth of the old scale. Compiled defaults and `Styles.defaults.ini` now carry the descriptor's values. An existing `Styles.ini` keeps its old zeros until Reset to defaults is pressed or the two sections are edited.

## 1.1.2 - 2026-09-13 - untested

### Added
- The eleven languages. Every string Wheeler shows - the edit-mode hints, the notifications, the settings-page strings including the presets panel - has a translation file per language at `Data\Interface\Translations\Wheeler_<language>.txt` (English, German, French, Spanish, Italian, Russian, Polish, Czech, Japanese, Chinese, Korean), the same UTF-16 `$Key<TAB>text` layout the menu framework uses, so the framework's font atlas already holds the glyphs. The game's own language setting picks the file; a missing or malformed file leaves English in force and says so in the log. `Texts.ini` and `translations.txt` still work as before (English base and overrides).
- An Advanced settings toggle on Wheeler Controls / General (on by default). Off keeps only the first three sections - Wheeler Controls, Wheel Behavior, Ammo Wheel - and hides the rest: the overlay drops their tabs, the framework-hosted page collapses them to a one-line notice, since the framework lists every section it was given at registration.
- DevBench op `wheeler.page texts` reports the language in force, its file and how many keys it applied, and `lang=<name>` reloads with another language for a proof.

## 1.1.1 - 2026-09-13 - untested

### Added
- Settings presets, at the top of Wheeler Controls / General on both settings surfaces: Reset to defaults (every shipped `*.defaults.ini` / `wheelBehavior.factory.ini` copied back over the live INIs), Reload from INI, and named user presets under `Data\SKSE\Plugins\wheeler\user\presets\<name>\` - save the current settings under a name, load, rename, delete. The seven settings INIs travel in a preset; the resolution-specific layout files do not.
- Presets are global to the install: nothing about them is written into a save, and loading a game changes no settings (the owner dropped the per-save link the same day it was built).
- DevBench op `wheeler.page presets` (sub = list, save, load, rename, delete, reset, reload, select) drives all of it headlessly.

## 1.1.0 - 2026-09-13 - untested

### Changed
- Wheeler's own settings key is retired as a default: the settings live in the Apocrypha Menu Framework, whose own key (F1 by default) opens them. The keyboard and gamepad rows remain as optional shortcuts that open the framework on the Wheeler - Refined page (framework 1.7.7 or newer), unbound unless you set them. The edit-mode hint list shows the framework's key on its Settings row.
- The ammo wheel's gamepad default is D-pad right everywhere (the compiled default and the two reset buttons now agree with the INI). Next Item and Previous Item stay on the D-pad: they act only while the wheel is open, the ammo toggle only while it is closed.
- Disable Vanilla Favorites Menu is on the General tab of Wheeler Controls.
- The ammo wheel does not open while a menu is open; closing it still works from anywhere.

## 1.0.9 - 2026-09-13 - untested

### Fixed
- Inside the inventory a tap on the D-pad toggle now scrolls the list: the replayed press carries the user event of the menu's own input context (the game's context stack), not the gameplay one.
- The gamepad edit-mode defaults for Move Slot Forward / Back sat on D-pad up / down, the same button as the wheel toggle; they now ship unbound (rebindable), one key one action.

### Changed
- The D-pad hold-to-open test now applies only inside menus. In gameplay a D-pad toggle press opens the wheel immediately and is the wheel's press, never passed to the game or another mod's hotkey.
- Wheel labels use a clear system font (Segoe UI, then Arial) when no custom font is configured, instead of the 13-pixel ImGui bitmap font scaled up. A FontConfig.ini font still takes precedence.
- Max Items Per Slot defaults to 1.
- The edit-mode hint panel is anchored at 0/0 (the top-left corner) by default and lists more of the controls: Open / Close Wheel, Next Item, Previous Item, Show / Hide These Hints.
- The Ammo Wheel panel is the third section, right after Wheel Behavior.

### Added
- A Number Of Wheels slider next to Slots On This Wheel, on both the framework page and the overlay: growing adds empty wheels with the same slot count; shrinking removes from the end and stops at a wheel that still holds an item. Driving op wheeler.page wheels.
- The centre label's exact text is logged when it changes, to pin down the stray digit seen in a screenshot ("Iron War9Axe").

## 1.0.8 - 2026-09-13 - untested

### Changed
- The settings are a Wheeler mod menu inside the Apocrypha Menu Framework: every settings panel is a section under "Wheeler - Refined" in the framework's menu, drawn with the framework's own ImGui and theme, with the same tabs, switches, sliders, colours, dropdowns, key rows (reserved-key and one-key-one-action refusals included) and buttons. The "open the Wheeler page" button the framework used to show is gone. Wheeler's own overlay page remains only as the fallback when no framework is loaded; with one loaded, the settings key shows a message saying where the settings are.

## 1.0.7 - 2026-09-13 - untested

### Added
- A first wheel with eight empty slots is created on a new game and on any loaded save that has no wheel, so the wheel exists the moment the mod is installed instead of after a trip into edit mode.
- A gamepad row for the settings page: `Control.Wheel/SettingsPageGamepadButton`, rebindable on the Wheeler Controls tab, shown on the edit-mode hint list next to the keyboard key. Ships unbound; the page is also reachable from the menu framework's Mod Control Panel with a controller.

### Fixed
- The wheel drew nothing at all. The shipped Styles.defaults.ini set UseGeometricPrimitiveForBackgroundTexture to false, which makes the wheel draw its slots from slot_background.svg and wheel_background.svg, files that no release of Wheeler or Wheeler Refined ships; with no texture pack installed the wheel was invisible while every key still worked. The shipped default is now true, the value the original mod ships and the settings page's own text asks for. A Styles.ini written by an earlier test build keeps false; switch Render Texture From Geometric Primitives on, or delete that file.

### Changed
- The wheel is anchored to the screen centre; Wheel Center Offset X and Y move it from there in 1080p pixels scaled once for the display, so the same numbers work at every resolution. The inherited default of 450 (and a second scaling pass on top of it) had put the wheel half off the right edge at 3200x1800. Both offsets now default to 0.
- The settings page opens on Wheeler Controls, then Wheel Behavior, Styles, Ammo Wheel, I4, Action Hotkeys Bridge, OStim Integration, with the legacy layout-reset helper last. It opened on the legacy helper because the panels were in file-name order.

## 1.0.6 - 2026-09-13 - untested

### Added
- D-pad toggle: hold to open, tap for the game. When the gamepad toggle is a D-pad direction with no modifier, holding it past Toggle Hold Threshold opens the wheel and a shorter tap is replayed to the game or to the open menu as an ordinary D-pad press, so the D-pad keeps its normal function in gameplay AND in the inventory. Setting `Control.Wheel/DpadHoldToToggle` (on by default) on the Wheeler Controls page; other buttons keep press-to-toggle. With the wheel open the toggle press closes it and is consumed.

### Changed
- The Toggle Key Keeps Its Game Function description says that a D-pad direction is decided by duration instead of being shared.
- The shipped INI's comment for SettingsPageKey now describes F10.

## 1.0.5 - 2026-09-12 - untested

### Changed
- Default keys: the settings page opens on F10 instead of F11 (F11 is Apocrypha Menu Framework's menu key), and the gamepad toggle defaults to D-pad down with no modifier instead of X held with the left bumper. Existing user INIs keep their own values.
- The compiled keyboard toggle default is G (34) to match the shipped INI; it was caps lock (58), a value the INI never used.

### Added
- One key, one action: a rebind that lands on a key another Wheeler action already holds on the same device is refused, and the row names the action that has it.
- Reserved-key respect: Wheeler asks the menu framework which keys it reserves (SMF_GetReservedKeyCodes, resolved by GetProcAddress with a null check) and never takes them. A rebind that lands on one is refused with a message on the row, and a settings-page key or keyboard wheel toggle that sits on one at load is left unbound with a warning in wheeler.log.

## 1.0.4 - 2026-09-12 - untested

### Changed
- The toggle key keeps its game function in gameplay only. Inside a menu - inventory, magic, container, barter, favorites, crafting, journal, map, or any menu that pauses the game - the press belongs to Wheeler outright, so a D-pad direction bound to open the wheel in the inventory opens it without also moving the list.

## 1.0.3 - 2026-09-12 - untested

### Added
- When no wheel exists yet, the Wheel Behavior panel offers 'Create the first wheel', so a fresh game gets its first wheel from the settings page instead of the Favorites-menu edit mode; a wheel with no slots is then grown with the slider.
- A 'Slots on this wheel' slider (1 to 64) at the top of the Wheel Behavior panel sets the loaded wheel's slot count in one move instead of adding or removing slots one at a time on the controller. Growing adds empty slots; shrinking removes empty slots from the end and stops at the first slot that still holds an item, so nothing placed is discarded. The driving tool's 'slots' operation reads and sets it.

### Changed

## 1.0.2 - 2026-09-12 - untested

### Added
- The wheeler.page driving tool gained spy (switch the input spy and menu-block logging on at runtime; a config reload resets them to the INI), and inject (a REAL button event spliced ahead of Wheeler's own input filter - an InputBench press never reaches it, because both hook the same call site and Wheeler, loading later, wraps it and filters the raw list first).
- New setting Control.Wheel/ToggleKeyPassThrough (default on): the wheel's toggle button keeps its normal game function - the unchorded press that opens or closes the wheel, and its release, are handed to the game instead of being consumed by the main-wheel input lock. A chorded toggle is unaffected. On the settings page as 'Toggle Key Keeps Its Game Function'.

### Fixed
- The Toggle Key Keeps Its Game Function setting is proven: with it on, an unchorded toggle press leaves the filter unconsumed (the game keeps the event); with it off, the same press is consumed by the main-wheel input lock. Note the fork's defaults chord the gamepad toggle with LB (toggleWheelModifier = 274); a chorded toggle is consumed either way, so clear the modifier for a D-pad direction that should keep its game function.

## 1.0.1 - 2026-09-12 - untested

### Added
- The settings page is reachable from Apocrypha Menu Framework's Mod Control Panel: an entry 'Wheeler - Refined / Settings' registers through AMF_RegisterPage when the framework is loaded, and its button arms a launch that opens Wheeler's own page once the framework menu closes. No framework header is vendored; the boundary is GetProcAddress, and registration is refused unless every export resolves.

### Changed
- dMenu is no longer referenced anywhere: the menu-open checks that kept the wheel up during live editing, the ammo wheel's blocking list, the input spy's menu list and the edit-mode 'Settings' hint now use Wheeler's own settings page and its SettingsPageKey binding. The dmenu_updateSettings mod-callback listener is kept so an INI written by any external tool still reloads live.