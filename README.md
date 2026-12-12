# Loctek desk

A Loctek Motion or Flexispot desk on the screen. The tile shows the desk's height with a bar for its position. Its keys
send the desk to sitting or standing, move it up or down, stop it and call the presets. You choose which keys the tile
has, and it draws only those.

The tile works with the entities of the [LoctekMotion_IoT](https://github.com/iMicknl/LoctekMotion_IoT) package: an ESP32
on the desk's control box, set up in Home Assistant with ESPHome.

## Set up

### The desk

Do this first. It is the work of the LoctekMotion_IoT project, and its README is the place to look when something
differs on your desk.

1. **Check that your desk fits.** It needs a Loctek Motion control box with an RJ45 jack for the control panel:
   Flexispot desks have one, and so do other brands that use Loctek Motion parts. The project lists the
   [control panels and desks known to work](https://github.com/iMicknl/LoctekMotion_IoT#supported-control-panels) (the E7 Pro, E7Q, E2Q, E5Q and EC5 among
   them) and says one wiring should fit every panel with such a jack.
2. **Get the parts.** An ESP32 board (the package is written for an ESP32 NodeMCU), an Ethernet cable, and an RJ45
   adapter board with jumper wires if you would rather not cut and solder the cable.
3. **Wire it** as the project's [pin-out](https://github.com/iMicknl/LoctekMotion_IoT#pin-out) shows: five wires of the cable go to the ESP32, +5V to VIN,
   GND to GND, TX to GPIO17, RX to GPIO16 and PIN 20 to GPIO23. The desk powers the ESP32. Where the control box has
   two jacks for a control panel (marked HS), plug the ESP32 into the free one and leave the panel in the other. Never
   use a motor jack (marked M). A control box with one jack alone needs the project's
   [pass-through setup](https://github.com/iMicknl/LoctekMotion_IoT#pass-through-configuations) and its other package.
4. **Flash the ESP32** with ESPHome and the project's
   [`packages/office-desk-esp32.yaml`](https://github.com/iMicknl/LoctekMotion_IoT/blob/main/packages/office-desk-esp32.yaml). Set your Wi-Fi in it, and the
   pins if you wired others.
5. **Add it to Home Assistant.** Home Assistant finds the ESP32 by itself: under **Settings > Devices & services**,
   add it with the **ESPHome** integration.

The device then has these entities, and they are the ones the tile's options take:

| Entity | Kind | In the tile |
|---|---|---|
| **Desk** | cover | The tile's entity: the position, and the keys Up, Stop and Down. |
| **Desk height** | sensor | The option **Height**. |
| **Sit**, **Stand** | button | The options **Sit** and **Stand**. |
| **Preset 1**, **Preset 2** | button | The options **Preset 1** and **Preset 2**. |
| **Child lock** | switch | The option **Child lock**. |
| **Alarm off** | switch | The option **Alarm**. The package has a button **Alarm** too. |

Move the desk once from Home Assistant before you go on: if the cover **Desk** moves it and **Desk height** shows a
height, the desk's side is done.

### The tile

1. In Tessera, open **Plugins**, choose **Add with a link** and paste `https://github.com/Orishas/tessera-loctek-desk`.
2. Add the plugin to a screen. The screen builds once.
3. In **Layout**, place the **Desk** tile from the library's Plugins group.
4. In the inspector, choose the desk's cover (the entity **Desk**). Tip: type the desk's name in the list to find it.
5. Choose the desk's ESP under **Fill from a device** to take everything it has at once, or choose what you have
   one by one. All of it is optional, and the tile leaves out a key whose entity you did not choose:

   | Option | Entity of the LoctekMotion package |
   |---|---|
   | **Height** | The sensor **Desk height**. Without it the tile shows the cover's position in percent. |
   | **Sit** | The button **Sit** (Preset 4 on some panels). |
   | **Stand** | The button **Stand** (Preset 3 on some panels). |
   | **Preset 1** | The button **Preset 1**. |
   | **Preset 2** | The button **Preset 2**. |
   | **Child lock** | The switch **Child lock**. The tile shows it as the key **Lock**. |
   | **Alarm** | The switch **Alarm off**, which holds the control panel's alarm key for three seconds, or the button **Alarm**, which presses it once. |
   | **Manual keys** | On by default. The keys **Up**, **Stop** and **Down**. |

## Sizes

| Size | What it shows |
|---|---|
| 1 x 1 | The height alone. A tap sends the desk to the other end: to Stand while it is under 50 %, else to Sit. While the desk moves, a tap stops it. A tap does nothing when the needed key has no entity or the cover gives no position. |
| 2 x 1 | The height on the left, one row of keys on the right. |
| 1 x 2 | The height on top, two rows of keys under it. |
| 2 x 2 | The height on top, three rows of keys under it. With all four groups, the presets share the third row with Lock and Alarm. |

The keys come in four groups, in this order: Sit and Stand; Up, Stop and Down; 1 and 2; Lock and Alarm. A group
without a key does not exist. Each size fills its rows with the groups in that order, and the groups that find no
row are not drawn.

Where the rows do not all fit, the keys become lower and the height smaller before a row is left out: a 2 x 2 tile
on a 4" screen shows its three rows that way. On a small screen like the CYD, a tile that is wider than high shows
the height on the left and one row of keys on the right when no row fits under the height. Where no keys fit at all,
the tile shows the height alone, and a tap sends the desk to the other end, as on 1 x 1.

A key is never squeezed: a row that does not fit a small screen is left out as a whole.

The keys **Sit** and **Stand** carry an icon, a seat (`mdi:seat`) and a person with raised hands
(`mdi:human-handsup`), as Up, Stop, Down, Lock and Alarm carry theirs; the word is under the icon where the key is
high enough. The keys 1 and 2 carry their number.

While the desk moves, the height and the **Stop** key turn to the accent colour. The tile treats the desk as moving
while the cover reports opening or closing, or for two seconds after either the height or the cover position changes.
On a tile without keys, a tap during that time sends **Stop**. If both readings lag, the tile cannot detect movement
until an update arrives.

## Where it was tried

| Screen | How |
|---|---|
| Guition 4" (480 x 480) | On the real screen, with a Flexispot desk and the LoctekMotion package. |
| CYD 2.8" (320 x 240) | In the preview tool only. |
| Waveshare 4.3" upright (480 x 800) | In the preview tool only. |
| Guition JC8012P4A1 10.1" (800 x 1280) | In the preview tool only. |

The preview tool is `tools/preview.py` of tessera-plugins: it builds the plugin's code for the screen's size and draws
every size of the tile, but no finger touches it and no desk moves.

## Good to know

- The **Alarm** key presses the alarm key of the desk's control panel, the one that belongs to its reminder to stand
  up. With the switch **Alarm off** the tile holds that key for three seconds, as the package does; with the button
  **Alarm** it presses it once. What the key does on your desk is in the desk's manual.

- **Up** and **Down** start a travel that runs until you press **Stop**, the other direction, or the end of the range.
  The package enforces the range. A plugin's tile gets taps, not holds, so a key cannot move the desk only while you
  hold it.
- The **Lock** key does not show whether the desk is locked: the controller does not say. It presses the child lock
  for five seconds, and while the switch holds, the key is drawn on an amber ground.
- A key is muted and takes no tap only while its entity is `unavailable`. A button nobody has pressed yet (state
  `unknown`) works.
- When Home Assistant cannot be reached for an action, the key shows the alert colour for two seconds. On a tile
  without keys, the height shows the alert instead.
- The height shows only after the desk's controller woke. The package wakes it ten seconds after its ESP started. Until
  then the tile shows the position in percent. A height in inches is shown in inches; the tile converts nothing.
- The screen must be allowed to perform Home Assistant actions (Tessera turns it on when it adds the screen).
- On a Guition 4" turned by **Rotation** with firmware 0.60.0, a tap on a plugin's tile can be lost. Use Rotation 0°.
- The icons of Sit and Stand are Material Design Icons (Apache 2.0), the ones Home Assistant uses too.
  `tools/make_icons.py` makes `components/loctek_desk/icons.h` from `tools/svg/`.
- This plugin is not affiliated with Loctek, Flexispot or the LoctekMotion_IoT project.
