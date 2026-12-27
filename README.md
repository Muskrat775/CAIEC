# CAIEC: Custom AI Energy Card

A live, animated picture of your home's energy for Home Assistant. Power moves along the lines, batteries light up with their real charge level, and you can drag everything to where you want it.

![A basic card with solar panels, an inverter, batteries and a house](images/basic.png)

**Prefer to watch?** Play `caiec-guide.mp4`. It is about 5 minutes, narrated, and covers installation, your first card, the main features, sub-cards, floor plans and moving between cards.

## Contents

1. [Basic or detailed: you choose](#basic-or-detailed-you-choose)
2. [Words you will see](#words-you-will-see)
3. [Before you start](#before-you-start)
4. [Install the card](#install-the-card)
5. [Build your first card](#build-your-first-card)
6. [Arrange your card](#arrange-your-card)
7. [Every item you can add](#every-item-you-can-add)
8. [Solar panels](#solar-panels)
9. [Batteries](#batteries)
10. [In-line parts: fuses, shunts, breakers and more](#in-line-parts)
11. [Extra readings and calculations](#extra-readings-and-calculations)
12. [Flow lines and animations](#flow-lines-and-animations)
13. [Glowing rings](#glowing-rings)
14. [Energy price and running cost](#energy-price-and-running-cost)
15. [Sub-cards and floor plans](#sub-cards-and-floor-plans)
16. [Actions: click, hold and release](#actions-click-hold-and-release)
17. [Buttons and switches](#buttons-and-switches)
18. [LEDs](#leds)
19. [Background, text and your own pictures](#background-text-and-your-own-pictures)
20. [Updating the card](#updating-the-card)
21. [Fixing problems](#fixing-problems)
22. [Questions and answers](#questions-and-answers)
23. [For YAML users](#for-yaml-users)

---

## Basic or detailed: you choose

This is one card that can be as simple or as detailed as you want.

| Level | What is on it | Good for |
|---|---|---|
| **Basic** | Solar panels, an inverter, batteries and a house | Your first card, or anyone who wants a clean view |
| **Whole home** | Add the grid, wind, a generator, a garage, a shed, a workshop, a camper, energy prices | Seeing where all your power goes |
| **Detailed wiring** | Add a charge controller, bus bar, fuse, shunt, BMS, breakers, an electrical panel, a transfer switch | Off-grid systems and people who like every detail |
| **Control panel** | Add buttons, switches and status LEDs | Running things from the same screen |

**Start with the basic card.** A new card already contains those four items. You can add more later without starting over.

![A whole-home layout](images/home.png)

![A detailed off-grid wiring layout](images/wiring.png)

To switch between ready-made layouts, open the card editor and open **Items and lines** (under **Settings for the main card only**) and use **Starter layout**. Pick one, press **Use this layout**, then press it again to confirm. This replaces the items on your card. Sensors are kept for items that match, such as your solar panels.

---

## Words you will see

| Word | What it means |
|---|---|
| **Dashboard** | A page in Home Assistant that shows your home |
| **Card** | One box on a dashboard. CAIEC is a card |
| **Entity** | One thing Home Assistant knows about, such as a switch or a reading |
| **Sensor** | An entity that reports a value, such as `sensor.solar_power` |
| **W and kW** | Power, how fast energy is flowing right now. 1 kW is 1,000 W |
| **kWh** | Energy, the amount used over time. This is what your utility bills you for |
| **Resource** | An extra file you tell Home Assistant to load, such as this card |

---

## Before you start

You need:

- A working Home Assistant, and an account on it that is an **administrator**.
- The file **`caiec-card.js`**. It comes in the same folder or download as this README.
- At least one **power sensor**, measured in W or kW. It usually comes from your inverter, battery or energy monitor.

**Check that you have power sensors.** In Home Assistant, go to **Settings > Devices & services > Entities** and search for `power`. You are looking for names such as "Solar power" or "Battery power" with a value in W or kW. Write down the names you find.

No power sensors? Connect your inverter, battery or energy monitor to Home Assistant first. Look for your brand under **Settings > Devices & services > Add integration**.

---

## Install the card

There are four steps. Allow about 15 minutes the first time.

### Step 1: Get the file

1. Download `caiec-card.js` to your computer.
2. Do not open it or rename it.

The name must be exactly `caiec-card.js`. If your computer saved it as `caiec-card (1).js` or `caiec-card.js.txt`, rename it back.

### Step 2: Copy the file into Home Assistant

The file goes in a folder named `www`, inside your Home Assistant configuration folder. Pick **one** way to do this.

#### Way A: the File editor app (easiest)

This works if you run Home Assistant OS, which includes Home Assistant Green and Yellow.

1. Go to **Settings > Apps > Install app**. On versions before 2026.2, this is called **Add-ons**.
2. Search for **File editor**, open it and choose **Install**.
3. Turn on **Show in sidebar**, then choose **Start**.
4. Open **File editor** from the sidebar.
5. Choose the folder icon at the top left. You should see a file named `configuration.yaml`. You are in the right place.
6. Look for a folder named `www`. If there isn't one, use the **New folder** icon to create it. Use three lowercase letters: `www`.
7. Open the `www` folder.
8. Use the **Upload file** icon to upload `caiec-card.js`.

#### Way B: a shared folder on your computer

1. Install and set up the **Samba share** app from the same place.
2. On your computer, open the Home Assistant shared folder named `config`.
3. Create a folder named `www` if there isn't one.
4. Copy `caiec-card.js` into it.

#### Way C: Home Assistant Container (Docker)

Copy the file to `www/caiec-card.js` inside the folder you mapped to `/config`.

#### Then restart, but only if you just created `www`

Go to **Settings > System**, choose the power button at the top right, then **Restart Home Assistant**. Wait until it is back. If `www` already existed, skip this.

### Step 3: Tell Home Assistant to load the card

1. Go to **Settings > Dashboards**.
2. Choose the **three dots** at the top right, then **Resources**.
3. Choose **Add resource**.
4. For **URL**, type this exactly:

   ```
   /local/caiec-card.js
   ```

5. For **Resource type**, choose **JavaScript module**.
6. Choose **Create**.
7. Refresh your browser:
   - Windows or Linux: hold **Ctrl** and press **F5**
   - Mac: hold **Cmd** and **Shift**, and press **R**
   - Phone or tablet app: close the app fully and open it again

> **Why `/local/` and not `/www/`?** Home Assistant shows the `www` folder to your browser under the name `local`. This is normal.

> **No Resources option?** On Home Assistant versions before 2026.6, choose your name at the bottom left and turn on **Advanced mode**. You also need to be an administrator.

### Step 4: Add the card to a dashboard

A new dashboard is the safest place to start, because the built-in Overview page may not let you add cards.

1. Go to **Settings > Dashboards > Add dashboard**.
2. Choose **New dashboard from scratch**. Name it `Energy` and choose **Create**.
3. Open **Energy** from the sidebar.
4. Choose the **pencil** at the top right to start editing.
5. Choose **Add card**. If you see a choice, pick **By card type**.
6. Search for `CAIEC` and choose **CAIEC - Custom AI Energy Card**.

The card editor opens with four items, ready for your sensors.

> **Want the card to fill the screen?** While editing the dashboard, choose the pencil beside the view's name and set the view type to **Panel (single card)**.

---

## Build your first card

Your new card has solar panels, an inverter, batteries and a house. Connect them one at a time.

1. **Click the solar panels** in the layout at the top of the editor. Their settings appear beside the layout, and only theirs: everything else is hidden until you click the background or **Back to the card settings**.
2. In **Power sensor**, start typing the name of your solar power sensor and pick it from the list.
3. **Click the batteries.** Choose their **Power sensor**, and choose **Pack charge level (%)** to light up the battery lights.
4. **Click the house.** Choose its **Power sensor** if you have one. If you don't, leave it blank and the card works it out from what is left over.
5. **Leave the inverter blank.** The card works out the power passing through it.
6. Choose **Save**.

You should now see power moving along the lines.

### Is an arrow pointing the wrong way?

Brands disagree about whether charging a battery is a plus or a minus number. This card uses one rule for batteries and the grid:

| Reading | Battery | Grid |
|---|---|---|
| **Positive** | Discharging (power leaving the battery) | Buying (power coming to your home) |
| **Negative** | Charging | Selling |

If yours is the other way around, click the item and tick **Reverse sensor direction**.

**Two separate sensors?** Some systems have one sensor for charging and another for discharging. Leave **Power sensor** blank, and fill in **Or: power in sensor** (charging) and **Or: power out sensor** (discharging).

---

## Arrange your card

Everything here happens in the layout picture at the top of the editor.

| To do this | Do this |
|---|---|
| Move an item | Drag it |
| Move it one grid step | Click it, then press an arrow key. Each press moves it to the next grid line (set by **Snap to grid** under **Settings for every card → General**). Hold **Shift** to move five grid steps at a time |
| Resize it | Drag the round dot at its corner |
| Make it only wider or taller | Drag the tab on its side or bottom |
| Set an exact place or size | Use the **X**, **Y** and **Size** sliders under **Position and size** |
| Set width and height separately | Untick **Keep proportions** |
| Put it in front of something | Choose **Bring to front** |
| Deselect everything | Click the background |

The layout is 1,000 units wide, however big your screen is. To change its height, open **Settings for every card → General** and set **Canvas height**.

**Two previews.** Home Assistant always shows its own preview of the card beside the editor, and the card can't remove that one. The layout picture at the top of the editor is the one you drag and draw on. If you don't need it for a while, click **Hide the editing preview** to give the settings more room. The card remembers your choice on that device, and **Show the editing preview** brings it back. The **How to edit in this preview** heading folds away the help text in the same way.

**A bigger editor.** There are two ways to get more room:

- Click **Full-screen editor** at the top of the editor. The editor fills your whole screen, with the layout picture on the left and the settings on the right, so you can see a change as you make it. A blue bar at the top reminds you how to leave: press **Esc** or click **Leave full screen**. (Some phones, such as iPhones, don't allow this, so the button doesn't appear there.)
- Click the title at the top of Home Assistant's editor window (for example "CAIEC card configuration"). Home Assistant then makes the window wider. Click it again to make it narrow.

### Add or remove an item

With nothing selected, open **Items and lines** and choose what you want from **Add an item**. It appears in the middle of the layout. Drag it into place. To remove an item, click it and choose **Remove**.

**Duplicate an item.** Click it and choose **Duplicate**. The copy has every setting of the original, including its sensors, actions and readings, and appears just beside it. A name ending in a number counts up, so a copy of "Battery 1" is called "Battery 2". Lines are not copied. Change the copy's sensors if it should show a different device.

### How the editor's settings are arranged

What you see beside the layout depends on what is selected:

- **Nothing selected** (click the background): two groups of settings.
  - **Settings for every card** apply to the main card and every sub-card: **General** (canvas height, snap to grid, currency, plus and minus signs, text color, flow limits), **All lines**, **Glowing rings on every item** and **Moving between cards**.
  - **Settings for the main card only** (or for the sub-card you picked under **Card being edited**): **Items and lines** (add an item or a line, pick one to edit, starter layouts), **Title**, **Background**, **Lines on this card**, **Walls and room names**, and for a sub-card **Opening and closing this sub-card**. A sub-card's settings never change the main card, and the other way round.
- **One item or one line selected:** only that item's or line's settings. An item's settings are in folding sections: **General settings** (name, type, artwork, sensors, position and size) first, then **Actions**, **Extra readings**, **Glowing ring** and any sections that item has, such as a battery's per-battery sensors or a price item's rates. Click a section's name to open or close it; the editor remembers which are open.
- **Several selected** (hold Ctrl and click): only the settings they all share, such as line color and animation for lines, or size, lock and ring for items. A change applies to all of them. A box that is blank means they are set differently.

**Back to the card settings** at the top, or a click on the layout's background, returns to the card's settings.

### Right-click menu

In the editor's layout, right-click something (or press and hold on a touch screen, or press the menu key) for a menu of quick actions:

- **An item:** Edit settings, Duplicate, Copy, Lock in place, its group (select the whole group, take it out, or add it to a group), Bring to front, Send to back, Copy style and Paste style (size, ring, line color and picture position), **Move to another card**, and Remove.
- **A line:** Edit settings, Add a bend point here, Reset the line's shape, Insert a part here, Free or anchor either end, Lock in place, and Remove the line.
- **Several selected things** (Ctrl-click them first): Duplicate, Copy, Lock or unlock them all, Make a group or Ungroup, **Align** (left edges, centres, right edges, tops, middles, bottoms), **Space evenly** (across, or up and down), Paste style to all of them, **Move these to another card**, and Remove them all.
- **The background:** Add an item here (it appears where you clicked), Paste here (on this card or any other), and Select everything.

**Moving to another card** lists the main card and every sub-card. Each has two choices: **Move** keeps you on the card you're editing, and **Move and show that card** takes you to the destination with the moved items selected. Lines between items that move together go with them. Lines that connected a moved item to one left behind are removed, since a line can't cross between cards.

Use the arrow keys to move through the menu, the right arrow to open a sub-menu, and **Esc** to close it.

### Lines into an Entity item

An Entity item shows information only, so it doesn't count when the card works out where power goes. There is one exception. If its sensor reads power (W, kW or MW) and a line joins it to something, it works as a meter for that line. The line then carries the item's reading toward it, for example a circuit's L1 and L2 off an electrical panel. A negative reading flows the other way. A reading below **Ignore flow below** leaves the line still. Entity items that show voltage, temperature, an attribute or anything else stay information only.

### Why a ring shows a color you didn't pick

A ring with **Follow power in and out** picks one of three colors:

- **Power in:** the item is using power or charging.
- **Power out:** it is producing, discharging, or power is passing through it, for example an inverter that is running.
- **No power**

Any color you haven't set on the item comes from **Settings for every card → Glowing rings on every item**. The item's settings show those inherited colors. Only colors set on the item itself have a **Reset** button. When an item is selected, a line under its ring settings says which color its ring is using right now.

### Undo, redo and save

**Undo** and **Redo** sit at the top of the editor. They step back and forward through your changes, including moves made by dragging. You can also press **Ctrl+Z** to undo and **Ctrl+Y** (or **Ctrl+Shift+Z**) to redo; on a Mac use **⌘**. While you are typing in a text box, these keys undo your typing instead. In the full-screen editor there is also a **Save and close** button. It does the same as Home Assistant's own **Save** button: it saves the card and closes the editor. Home Assistant has no way to save a card and keep its editor open.

### Lock items

To stop an item from being moved by accident, select it and tick **Lock in place** under **Position and size**. Lines have the same **Lock in place** box under **Flow lines between items**; a locked line shows a padlock and has no handles, so its ends, bend points and parts can't be dragged. A locked item shows a small padlock when selected. It can't be dragged, resized or moved with the arrow keys, but you can still click it to edit its settings, and the position sliders still work.

### Select several things and make groups

- **Hold Ctrl** (**⌘** on a Mac) or **Shift** and click items to select several at once. Click a line the same way to add it too. Click a selected item or line again with Ctrl held to take it out.
- **Drag any selected item** to move everything selected together, including the bend points of the selected lines. The arrow keys move them all too.
- A yellow box beside the layout shows what is selected. Give it a name and choose **Make a group** to keep them together. **Lock them all** and **Unlock them all** lock or unlock each selected item and line at once. **Clear the selection** lets go of the selection.
- **Clicking any item or line in a group selects the whole group**, so dragging it moves the group. A line in a locked group is locked too. To change one item's settings, pick it under **Edit item**.
- The group box can rename the group, **Lock the group** so none of it can move, or **Ungroup** it.
- Sub-cards have their own groups.

### Find a sensor

Click any sensor box and a list of matching sensors opens under it. Type to narrow it down. Every word you type must appear somewhere in the sensor's name or entity ID, in any order, so `pack` finds `sensor.eg4_6kxp_battery_pack_01_voltage`, and `pack volt` finds every pack voltage sensor.

- `*` stands for anything: `eg4*01` finds every EG4 sensor with 01 in its name.
- `#` stands for any number: `pack # volt` finds the voltage of every pack.
- The list shows the most likely sensors first, for example power sensors in a power box. Below them, **Other entities** lists any other matches.
- Use the arrow keys and **Enter** to choose, or click. **Esc** closes the list.
- You can still type a full entity ID yourself.

### Connect items with lines

New producers, consumers, batteries and the grid are connected to the AI hub if your card has one. Otherwise, add the line yourself:

1. With nothing selected, open **Items and lines** and choose **Add line**.
2. Set **From** and **To**.

### Reshape a line

![A selected line with its handles](images/line.png)

Click a line to select it. Then:

- Drag a **yellow square** to move that end.
- **Click a yellow square** (without dragging) to free that end. It turns orange with an **X**. A free end has no short straight piece holding it in place, so the blue bar of the part touching it moves the whole part, end and all, along the side of the item. Click the orange square again to anchor the end where it is. Two quick clicks put the end back where the card would place it.
- **Joining lines.** When you drag a blue bar, a white dot or an end to within 10 of a straight part of another line, it jumps onto that line, so the two run together and look like one. To join lines right up to an item, free their ends there and slide them onto the same spot.
- Lines follow **Snap to grid** (under **Settings for every card → General**). The point where a line leaves an item, every bend point and every turn a right-angle line makes sits on a grid line, so lines from different items line up with each other. A bigger grid lines them up more easily.
- On a right-angle line, each straight part has a **small blue bar**. Drag it to slide that part sideways; the rest of the line follows. A quick click on it does nothing. Sliding a part uses the bend points already at its corners, so no extra dots pile up.
- **Double-click the line** where you want a bend, and a white dot appears there. Add as many as you like. This works on every line shape.
- Drag a **white dot** to move a bend, or double-click it to remove it.
- Choose **Reset line shape** to start over.

---

## Every item you can add

Every item has an **item type**. The type tells the card which way power can flow.

| Item type | What it does | Items |
|---|---|---|
| **Energy producer** | Makes power | Solar panels, wind turbine, generator |
| **Energy consumer** | Uses power | House, garage, workshop, shed, camper, energy dump, well pump, swimming pool, pool pump, pool heater, hot tub, hot tub heater, hot tub ozone generator, sauna, electric sauna heater, shop air compressor, shop welder, shop plasma table, refrigerator, freezer, air conditioner, furnace, incandescent light, LED light, LED light strip, countertop stove, full cook stove with oven, in-wall oven, water heater |
| **Producer and consumer** | Does both | Batteries (stacked, tower, wall-mounted, server rack or floor-standing), grid |
| **Pass-through** | Sits in a line and passes power along | Inverter, AI hub, charge controller, chargeverter, BMS, shunt, fuse, bus bar, smart breaker, electrical panel, transfer switch |
| **Information only** | Shows something | Energy price, entity, sun |
| **Buttons, switches and LEDs** | Controls and status lights | Button, toggle switch, LED |

You can override the type with the **Item type** setting. For example, set the garage to **Producer and consumer** if it has its own solar panels. It then follows the same plus and minus rule as batteries.

### Item type, sub-type and artwork

![The Item type, Item sub-type and Artwork fields in the editor](images/artwork.png)

Each item has three settings that work together:

1. **Item type** – producer, consumer, producer and consumer, pass-through or information only.
2. **Item sub-type** – what the thing actually is. The list only shows sub-types that fit the item type. With **Energy producer** you see solar panels, wind turbine, generator, battery and grid. With **Energy consumer** you see the house, garage, workshop, shed, camper, energy dump, well pump, swimming pool, pool pump, pool heater, hot tub, hot tub heater, hot tub ozone generator, sauna, electric sauna heater, shop air compressor, shop welder, shop plasma table, refrigerator, freezer, air conditioner, furnace, incandescent light, LED light, LED light strip, countertop stove, full cook stove with oven, in-wall oven, water heater, battery and grid. Choose **Producer and consumer** to see all of them.
3. **Artwork** – a list of the pictures for that sub-type. A **Battery** has six: **Stacked modules**, **Tower**, **Wall-mounted** (units side by side, 1 to 8), **Server rack (cabinet)** and **Server rack (open frame)** (1 to 16 modules each), and **Floor-standing (on wheels)** (1 to 8). An **Inverter** has four: **Compact**, **Large hybrid (wall-mounted)**, **Off-grid all-in-one** and **With battery cabinet**. Every other energy item and wiring part has six pictures too, for example solar panels (ground mount, roof-mounted, carport canopy, pole-mounted tracker, portable folding, flat roof rows) and the house (two-story, single-story ranch, modern two-story, A-frame cabin, townhouses, farmhouse with porch). The **Well pump** has five: jet pump and pressure tank, submersible pump (cutaway), well house, constant pressure controller, and well head with solar pump controller. The newer consumers (swimming pool through water heater) have five each. Open the **Artwork** list to see them all.

### The graphics folder

The download includes a **graphics** folder with every built-in picture as an SVG file, sorted by item type and then by sub-type, for example `graphics/Energy consumers/Hot tub/Round wooden barrel.svg`. The card does not need these files: its pictures are built into `caiec-card.js`, so you still only copy that one file into Home Assistant. Use the folder to browse the artwork, print it, or start your own picture from one of them (then pick it with **Custom image…**). If a solar item uses one of the other solar pictures and you set more than one array, the picture is repeated once for each array. The last choice in every list is **Custom image…**, which opens a file browser so you can pick your own picture. You can also type the address of a picture you already have in Home Assistant, such as `/local/my-shed.png`. To go back, choose one of the built-in pictures in the list.

Batteries and the grid always show power going both ways, even when you list them under producer or consumer.

An **energy dump** is something that uses up spare power, such as a heater that runs when the batteries are full.

---

## Solar panels

- **More than one array in a block:** set **Solar arrays in this block** to 2, 3 or 4. Each array gets its own sensor, and the block shows the total. Tick **Show each array** to list them separately.
- **More than one block:** add another **Solar panels** item.
- **The sun:** only one sun appears on a card, so extra solar blocks don't look odd. Use the **Sun** setting to show or hide it, or add **Sun** as its own item and place it anywhere.

---

## Batteries

![The details of a battery stack](images/battery.png)

**Number of batteries.** Set **Batteries in this stack** from 1 to 16, and the picture changes to match. Battery 1 is at the bottom. For tall stacks, choose **Fit height to the batteries** so each one is easy to see.

**The lights.** They follow the real charge level. They turn amber and then red as the battery gets low. Change when they turn red with **Red lights at or below (%)**.

**Plus or minus.** Batteries, the grid and other items that both give and take power show a sign, so you can tell the direction at a glance. Normally a minus means the item is giving power: **−500 W** on a battery means it is discharging, and on the grid it means you are buying. A value without a sign means charging, or selling to the grid. To swap this round, open **Card** and change **Batteries, grid and other two-way items** to **Negative when taking power**, or choose **No sign, always positive**. To change one item only, use **Plus or minus sign** in that item's settings. Very small values below **Ignore flow below (W)** never get a minus sign.

**Time until full.** Fill in **Total capacity of the bank** and choose whether it is in **kWh** or **Ah (amp-hours)**. While the batteries charge, the card shows how long until they are full, for example *Full in 1 h 55 min*, under the battery's reading.

- **Ah:** the card also needs the bank's voltage to turn amp-hours into energy. Type it in **Bank voltage (for Ah)**, for example 51.2 for a 48 V lithium bank. Or leave it empty, and the card uses the battery's voltage reading if it has one.
- **Full at (%):** set this if you stop charging below 100%, for example at 90%.
- **Also show time until empty:** tick this to see *Empty in …* while the batteries are discharging. Set **Empty at (%)** to the level where your system stops, for example 20%.
- **How it's worked out:** the time uses the charging power right now, so it changes as the sun or the charger changes. It is a good guide, not an exact promise. Charging also slows down near full.
- **Battery details:** on the ready-made details card, each battery gets an equal share of the total capacity and shows its own time.

**A sensor for each battery.** Under **Sensors for each battery in the stack**:

1. Pick the **Charge level (%)** sensor for your first battery, for example `sensor.battery_1_level`.
2. If the others are named the same way, the number turns into `#` and they all fill in. `sensor.battery_#_level` means battery 1, battery 2 and so on.
3. Do the same for **Power**, and choose **Add a reading for each battery** for voltage, temperature or anything else.
4. If one battery has a different sensor name, pick it under **Name or change one battery** and set it there.

**See the details.** Click the stack on your dashboard to open a table with every battery. To always list them under the stack, change **Show each battery**.

**No sensors for the whole pack?** The card averages the charge levels and adds up the power.

---

## In-line parts

Pass-through parts sit between other items, like they do in real life. For example: solar panels, then a charge controller, then a bus bar, then an inverter.

**They don't need sensors.** The card works out the power through each part from whatever is connected to it. It traces the power back to where it comes from. For example, two chargeverters fed by a generator show 0 W, with still lines, while the generator is off, even if the battery they charge is being charged by solar. Power is never shown flowing into a generator or other producer, or out of a consumer. When one item with a sensor feeds several parts without sensors, such as a generator feeding two chargeverters, and nothing else tells the card how it splits, the card shares the power equally between them. To show the real split, give each part its own sensor.

**A generator without a sensor** is worked out from what is left over: it shows the power the rest of the system needs from it. For the most accurate picture, give the generator its own power sensor.

**Small leftovers are ignored.** Sensors rarely agree exactly: they update at slightly different moments, and an inverter loses some power as heat. So when a reading is worked out by taking one sensor from another, a leftover below 100 W is treated as nothing. Without this, a generator with no sensor could show a few dozen watts while it is off. To change the limit, open **Flow animation** and set **Ignore leftovers below (W)**. A generator, chargeverter or other part that really runs below that limit will show 0 W unless it has its own sensor.

**To put a part into an existing line:**

1. Click the line.
2. Under **Insert a part into this line**, choose the part.

**If you do have a sensor**, such as on a shunt, add it as the **Power sensor**. A positive number means power flowing from the line's **From** end to its **To** end. On a part with several branches, such as an electrical panel, the sensor is treated as the main feed.

The pictures of the smart breaker and transfer switch do not move with the real switch. Add an LED or a toggle switch to show or change the real state.

---

## Show any entity

**Entity (any reading)**, under **Information only**, shows any Home Assistant entity as a label and its value, with no picture: a fault code, a temperature, a status like "Self consumption", an inverter's firmware version, and so on. It has no flow lines.

- **Label** is the text shown above the value.
- **Entity** can be any entity, or a calculation starting with `=`.
- **Attribute** shows one of the entity's attributes instead of its state.
- **Unit** replaces the entity's own unit, and **Decimal places** sets the rounding. Numbers are rounded automatically when left blank, and words such as `self_consumption` are shown as "Self consumption".
- It has no item type, sub-type or artwork to choose. Move it like any other item. **Size** (or the round handle at the corner of its box) makes the text bigger or smaller.

In YAML it is `kind: entity`, with `name` (the label), `entity`, `attribute`, `unit` and `decimals`.

## Extra readings and calculations

### Show more values

Click any energy item and find **Extra readings**. Choose **Add a sensor** to show voltage, current, temperature, a status such as "Running", or anything else. You can set a label, a unit and the number of decimals for each one, and choose how many fit on a line.

On your dashboard, click a reading to open that sensor's history.

### Work out a value you don't have

If there is no sensor for something, the card can calculate it. Choose **Add a calculation**, or press the **ƒx** button beside a sensor box. Search for sensors to insert, and the result updates as you type.

| To get | Type |
|---|---|
| Watts from volts and amps | `sensor.voltage * sensor.current` |
| Amps from this item's power | `power / sensor.voltage` |
| Two loads added together | `sensor.load_1 + sensor.load_2` |
| Only the positive part | `max(0, sensor.grid)` |
| Yes or no, for an LED | `sensor.battery < 20 and sensor.grid > 0` |
| An inverter fault | `sensor.inverter_fault_code != 0` |
| A status in words | `sensor.inverter_status == "Grid lost"` |
| One value or another | `if(sensor.grid > 0, sensor.grid, 0)` |
| Inside a range | `between(sensor.battery_temp, 32, 113)` |

- `power` means this item's own power, in watts. It works inside extra readings.
- Sensors are converted to W, V, A and kWh first, so you can safely mix W and kW.
- You can use `+` `-` `*` `/` `%` `^` and brackets.
- You can use `min`, `max`, `avg`, `abs`, `round` and `sqrt`.
- You can compare with `<` `>` `<=` `>=` `==` (or `=`) and `!=` (or `≠` or `<>`), and combine with `and`, `or` and `not`. A comparison gives 1 when true and 0 when false, and the result line says **(true)** or **(false)**. The calculator has buttons for all of these.
- `if(test, then, else)` picks one value or the other, and `between(value, low, high)` is 1 when the value is in the range.
- To compare a sensor that shows words, put the words in quotes: `sensor.mode == "Off grid"`. Capital letters don't matter.

A calculation in the **Power sensor** box drives the line, arrow and ring too.

---

## Flow lines and animations

Open **All lines** (under **Settings for every card**) to change every line on every card. **Lines on this card** (under the card's own settings) changes just the lines on the main card or on one sub-card. To change only one line, click it: its own settings appear. To change several lines at once, hold Ctrl and click them.

| Setting | What it does |
|---|---|
| **Animation** | Electrons, dashes, comets, chevrons, energy surge, plasma bubbles, lightning, or none |
| **Line shape** | Right angles, curved or straight |
| **Arrowheads** | Show or hide the arrows |
| **Speed multiplier** | Makes everything faster or slower |
| **Full speed at (W)** | The power at which the animation reaches top speed |
| **Line width** | How thick the lines are |
| **Ignore flow below (W)** | Hides tiny flows, such as 3 W at night |
| **Moving item color** | The color of the dots, dashes and so on |
| **Line colors** | How lines are colored. See below |
| **Ignore flow below (W)** | Lines stay still when less power than this flows, 10 W unless you change it. It also decides when an item's ring shows power. A single line can have its own limit: click it and set **Ignore flow below (W)** under **Flow lines between items**. Set it to 0 to animate any power at all |
| **Size of moving items** | Smaller or bigger |
| **Density (how many)** | Fewer or more |

The direction always follows the real flow of power.

### Line colors

**Line colors** under **All lines** has three choices for every card (and **Lines on this card** can choose differently for one card):

- **By source** (the normal choice). Each line takes the color of the item its power comes from, so power from the solar panels is one color and power from the batteries another. Each item's color is its **Flow line color**, under **Items**.
- **By direction.** Each line shows one color when power flows the way the line was drawn, from its **From** item to its **To** item, and another color when power flows back. Draw a battery line from the inverter to the battery, for example: the first color then means charging and the second means discharging. A grid line drawn from the grid to the inverter shows buying in the first color and selling in the second.
- **One color for every line.** All lines use the color you pick.

You can also change a single line. Click it and set its **Line color**: **Card default**, **By source**, **By direction** (with its own two colors) or **Static color** (one color that never changes). **Use the card's animation settings** puts the line back to the card's choice.

---

## Glowing rings

Open **Glowing rings on every item** for every card, or use the ring settings at the bottom of any item to change just that one.

- **Follow power in and out:** one color for power going in, another for power going out, and a third for no power.
- **Static color:** always the same color.
- **No ring:** turns it off.
- **Fade in and out:** makes the ring pulse. Set how fast with **Fade cycle (seconds)**.

---

## Energy price and running cost

![An estimated bill](images/bill.png)

Add the **Energy price** item.

### Show the price

Use one of these:

- **Price sensor**, if your utility's price is in Home Assistant.
- **Fixed price per kWh**, if you always pay the same. Type `0.15` for 15 cents.

The currency comes from your Home Assistant settings. To change it, type a code such as `EUR` or a symbol such as `£`.

### Prices that change during the day

1. Under **Time-of-use rates**, choose **Add a time slot**.
2. Set the name, price, start time, end time, days and season.
3. Add a slot for each rate on your plan.

The first slot that fits is used. Any time not covered uses your normal price. The color bar shows a Wednesday and a Saturday, so gaps are easy to spot. A slot can run past midnight, for example 11 PM to 6 AM.

### Fees and taxes

Copy these from your bill, in the same order. Put taxes last.

| How it is charged | Example |
|---|---|
| Per kWh bought | Delivery charge |
| Per kWh sold | A fee for exporting |
| Per day | Daily supply charge |
| Per month | Monthly service charge |
| % of energy charges | A tax on energy only |
| % of everything above it | Sales tax |

Type a minus amount for a discount.

### Running total

1. Tick **Show running total cost**.
2. Choose whether it covers today, this week, this month or this year. Set **Month starts on day** to match your bill.
3. For **Energy bought** and **Energy sold**, pick sensors measured in **kWh**. If you leave them blank, the card uses the grid sensors from Home Assistant's Energy dashboard.
4. Set **Exported energy** to match how your utility treats solar you send back:

| Choice | What it means | Buy 10 kWh at $0.20, sell 4 at $0.05 |
|---|---|---|
| **No credit** | You get nothing for exported power | $2.00 |
| **Credit every kWh at export price** | Each exported kWh earns the export price | $1.80 |
| **Net metering** | Exports cancel imports. Only a surplus earns the export price | $1.20 |

The total updates about every 5 minutes. **Click the price item on your dashboard to see the bill line by line.** Compare it with a real bill to check your setup.

### This is an estimate

- Holidays are treated as normal days.
- Tiered rates and demand charges are not supported.
- With **This month** or **This year**, monthly charges count in full from the first day of each month.
- With net metering and time slots together, each rate is netted separately. Some utilities do this differently.

---

## Sub-cards and floor plans

A **sub-card** opens over the whole card when you click an item. For example, click the workshop to see everything inside it and where its power goes. A sub-card can open more sub-cards, so you can go from Home to Workshop to the shop's battery bank.

### Open a sub-card from an item

1. In the editor, click the item, open **Actions**, and set **Click** to **Open a sub-card**.
2. In **Sub-card to open**, pick a sub-card, or choose **New sub-card called "…"** to make one named after the item.
3. Click **Edit that sub-card** to start filling it in.

![The workshop sub-card with Back and Home buttons and blueprint walls](images/subcard.png)

When a sub-card is open, a bar along the top shows where you are, for example **Home › Workshop › Shop batteries details**.

- **Back** goes up one level.
- **Home** goes straight back to the main card.
- Click any name in the bar to jump back to that card.
- **Esc** on a keyboard also goes back one level.

### Edit a sub-card

At the top of the editor, **Card being edited** picks the main card or any sub-card. Everything below it then works on that card: items, flow lines, walls, room names and background. Each sub-card has its own items and lines. The flow animation, rings, price settings and card height are shared with the main card. You can also add, rename and delete sub-cards there.

### Effects when moving between cards

Open **Moving between cards** (under **Settings for every card**) to choose how sub-cards open and close. A sub-card can have its own: pick it under **Card being edited** and open **Opening and closing this sub-card**.

- **Opening effect:** Zoom from the item, Zoom through, Portal, Slide, Push, Drop down, Rise up, Card flip, Cube turn, Page turn, Cross-fade, Blur and focus, Dip to background, Power surge, Circuit wipe, Pixel dissolve, or **Instant** for no effect.
- **Going back:** **Same effect, played backwards**, or any of the effects above.
- **Speed:** Fast, Normal, Slow or Very slow.

You can choose these in three places. The most specific one wins:

1. **The item:** when an item's click action opens a sub-card, it can have its own opening effect, going-back effect and speed.
2. **The sub-card:** with a sub-card picked in **Card being edited**, these settings apply to that sub-card only.
3. **The main card:** the default for everything else.

Anyone who has **reduce motion** turned on in their device settings sees a short fade instead.

### Ready-made battery details

![The ready-made battery details card](images/battery-details.png)

For a battery, set **Click** to **Open battery details (ready-made)**. This opens a card showing:

- the whole pack at the top
- every battery in it below, with its level, power and any readings you set for each battery, such as voltage and temperature

A battery is marked **Low**, **Behind the others** or **Warmer than the others** when that applies. This uses the sensors you set under **Sensors for each battery in the stack**. If you'd rather lay out a battery card yourself, use **Open a sub-card** instead.

### Ready-made solar forecast

Give an item (usually your solar panels) the click action **Open solar forecast (ready-made)**. Clicking it opens a chart of the solar energy expected in each hour of today and tomorrow, in kWh. A legend in the top right corner names the two lines and gives each day's total. A dashed line marks the current time, and pointing at an hour shows both values. Three boxes underneath can show today's total, what is still to come today and tomorrow's total. **Total boxes under the chart** sets them to **Auto** (shown when the card is tall enough), **On** (always shown; the chart gets shorter to make room) or **Off**.

The forecast uses Home Assistant's location (**Settings → System → General**). Under the action you can choose:

- **Forecast from.** **Automatic** uses the Forecast.Solar integration if you have added it to Home Assistant, and otherwise Open-Meteo. You can also pick one of them.
  - **Forecast.Solar** is a Home Assistant integration (**Settings → Devices & services → Add integration**). It's the same forecast the Energy dashboard shows, and it uses the panels you set up in the integration.
  - **Open-Meteo** is a free weather forecast that needs no sign-up. Your browser fetches it directly, at most every 30 minutes. It is free for personal, non-commercial use.
- **Your panels** (for Open-Meteo): the size in kW, the tilt (0 is flat) and the compass direction they face (180 is south, 90 east, 270 west). Add a row for each group of panels that faces a different way.
- **System efficiency**, normally 85%. It covers losses in wiring, the inverter and heat. If the forecast is always a little high or low, adjust it.
- **Show what was actually produced** adds an orange line with what your panels really made in each finished hour of today, so you can compare it with the forecast. It uses the item's own sensor unless you pick another under **Actual production sensor**. A power sensor (W or kW) or an energy sensor (Wh or kWh) both work. The figures come from Home Assistant's hourly statistics, so the sensor needs a state class (most power and energy sensors have one), and the line reaches up to the last full hour. A fourth box, **Produced so far**, shows today's total.
- The title, a light or dark chart, the line colors, and a different latitude and longitude if the panels aren't at Home Assistant's location.

### Walls and room names

Open **Walls and room names** in the editor. Each card, including each sub-card, has its own walls.

![The Walls and room names section of the editor](images/walls-editor.png)

- **Draw walls:** click on the card at each corner. Double-click, or press Enter, to finish a wall. Walls snap to the grid, to straight lines and to corners you already drew.
- **Move a corner:** drag it.
- **Remove a corner:** double-click it.
- **Make a doorway:** double-click part of a wall to remove just that part.
- **Add a room name:** click **Add a room name**, then drag the name where you want it. Type the name in the list below the buttons.
- **Undo last wall** and **Remove all walls** do what they say.
- **Wall style:** choose **Flat, like a blueprint**, or **Raised (3-D)**, which shows low walls at the same angle as the artwork. You can also set the wall color, thickness, and the height of raised walls. A sub-card can use the main card's style or its own.

Walls sit underneath the items and flow lines.

![The same workshop with raised walls](images/walls-raised.png)

## Actions: click, hold and release

Any item can run something in Home Assistant. Click the item in the editor and find **Actions**.

| Event | When it happens |
|---|---|
| **Click** | A normal click or tap |
| **Press and hold** | After you hold it for half a second. You can change the time |
| **Press** | The moment your finger goes down |
| **Release** | When you let go, after a press or a hold |

For each one, choose what to do: toggle something, turn it on or off, run a script, trigger an automation, use a scene or button, show details, go to another page, open a web address, or call any Home Assistant action.

Click and **Press and hold** have two more choices:

- **Open a sub-card** opens another card over this one. See [Sub-cards and floor plans](#sub-cards-and-floor-plans).
- **Open battery details (ready-made)** is for batteries only. It opens a card that lists every battery in the pack.

With either of these, you can also pick the opening effect, the effect for going back, and the speed. See [Effects when moving between cards](#effects-when-moving-between-cards).

Tick **Ask first** to show an "are you sure?" message. It is available for click and hold.

**Example: run a script when you click the house**

1. Click the house in the editor.
2. Under **Actions**, set **Click** to **Run a script**.
3. Pick your script.

Triggering an automation this way skips its conditions, which is how Home Assistant normally works.

> **Safety first.** Don't depend on this card for anything that could hurt someone or cause damage. If your phone loses its connection while you are holding a button, the "off" command may never arrive. Add an automatic shut-off in Home Assistant for pumps, heaters and generators, and always keep proper physical safety devices.

---

## Buttons and switches

![Buttons, switches and LEDs](images/control.png)

**Button.** Choose a shape (square, round or wide), an icon and a color. Set **Status (on or off)** to the thing it controls. With no actions set, clicking the button controls that thing.

**Toggle switch.** Choose a slide switch or a metal lever, and set **What it switches**.

Both can have an **LED** and a **glow ring** that show whether the thing is on.

**Example: a button that only works while you hold it**

1. Add a **Button**.
2. Set **Press** to **Turn something on** and pick your device.
3. Set **Release** to **Turn something off** and pick the same device.

---

## LEDs

Add an **LED** anywhere, even on top of other items. It can be as small as a dot.

| Setting | What it does |
|---|---|
| **Status (on or off)** | What the LED follows. If blank, the LED stays on |
| **On color** | The color when on |
| **Off color** | A darker shade, chosen for you. Pick your own to override it |
| **Invert** | Swaps on and off |
| **When on** | Steady, flashing or fading |
| **Cycle time** | How fast it flashes or fades |
| **LED shape** | Round, square or bar |

### Change color with conditions

Conditions are checked from the top, and the first one that is true wins. **Check** can be **is on**, **is off**, **is equal to (=)**, **is not equal to (≠)**, **is above**, **is at or above**, **is below**, **is at or below** or **is unavailable**. Equal and not equal work with numbers and with words, such as a status of `Grid lost`.

**Several checks in one condition.** Choose **Add another check (and / or)** inside a condition, then set **Light it when** to **All checks are true (and)** or **Any check is true (or)**. For example, light red when the fault code **is not equal to** 0 **and** the inverter **is on**.

**Example: an inverter fault light.** Set the LED's condition to **If** `sensor.inverter_fault_code`, **Check** **is not equal to (≠)**, **Value** `0`, and a red, flashing LED. When there's no fault, the LED shows its normal status.

**Example: a battery warning light**

| Order | If | Check | Value | LED |
|---|---|---|---|---|
| 1 | `sensor.battery_level` | is below | 20 | Red, flashing |
| 2 | `sensor.battery_level` | is below | 40 | Amber, steady |
| 3 | `sensor.battery_level` | is at or above | 40 | Green, steady |

---

## Background, text and your own pictures

- **Background:** choose a solid color, a gradient of 2 to 5 colors, or transparent to match your theme.
- **Text color:** light or dark is chosen for you. Set your own under **Settings for every card → General**.
- **Title:** add one under **Settings for the main card only → Title**.
- **Your own pictures:** click an energy item and choose **Custom image…** in the **Artwork** list, then pick a picture. A PNG with a transparent background looks best. Choose a built-in picture in the same list to go back.
- **Full screen:** choosing a picture opens your computer's file window, which makes the browser leave full screen. The editor goes back to full screen when you've picked the file. If your browser doesn't allow that, a **Return to full screen** button appears at the top.
- **Picture size and position:** the card's artwork is 720 × 600 pixels (6 wide to 5 tall). A picture of that shape fills the space exactly; put the bottom of the object about 550 pixels down so it stands in the glowing ring. For other shapes, **Picture position** (under the picture) lines it up: **Middle** (the usual), **Bottom: sitting on the ring** or **Top**. In YAML: `image_pos: bottom` or `top`.

---

## Updating the card

1. Replace `caiec-card.js` in your `www` folder with the new file.
2. Go to **Settings > Dashboards > three dots > Resources** and choose the card.
3. Change the end of the address so your browser loads the new file. Use the next number each time:

   ```
   /local/caiec-card.js?v=2
   ```

4. Refresh your browser.

Your layout and settings are kept, because Home Assistant stores them with your dashboard.

---

## Fixing problems

| Problem | What to try |
|---|---|
| **"Custom element doesn't exist: caiec-card"** | Check that the file is named exactly `caiec-card.js`, is inside `www`, the address is `/local/caiec-card.js`, and the type is **JavaScript module**. Then refresh your browser |
| **Is the file in the right place?** | Open `http://homeassistant.local:8123/local/caiec-card.js` in your browser. Use your own Home Assistant address if it is different. You should see a page of code. "404: Not Found" means the file is in the wrong place, or you need to restart after creating `www` |
| **CAIEC is not in the card list** | Refresh with Ctrl+F5, or Cmd+Shift+R on a Mac. On a phone, close the app and open it again |
| **I updated, but nothing changed** | Change the number after `?v=` in the resource address, then refresh |
| **An arrow points the wrong way** | Click that item and tick **Reverse sensor direction** |
| **A line doesn't move** | The power may be below 10 W, or the item has no sensor. Check the sensor in Home Assistant |
| **An item shows a dash (—)** | Its sensor is unavailable, or the name is wrong |
| **In-line parts show 0 W** | The card needs enough sensors to work it out. Make sure the items at the ends of the lines have sensors. Only one can be left blank |
| **The numbers don't add up** | Sensors often update at different times. Small differences are normal |
| **Nothing is animated** | Your device may have "reduce motion" turned on. The card respects that setting |
| **The total says "Choose an energy sensor"** | Pick a kWh sensor for **Energy bought**, or set up Home Assistant's Energy dashboard |
| **The text is tiny on my phone** | Make a second, simpler card for your phone. The basic layout works well |

---

## Questions and answers

**Does this card use AI?**
No. "AI" is part of the name, and the AI hub is a picture that joins your lines together. The card runs in your browser and does not send your data to an AI service.

**Do I need to know how to code?**
No. Everything can be done in the visual editor.

**Can I have more than one card?**
Yes. For example, make a basic one for your phone and a detailed one for a wall tablet.

**Can the card control my inverter?**
Only if your inverter already has controls in Home Assistant. You can then connect them to buttons, switches and actions.

**Is the `www` folder private?**
No. Anyone who can reach your Home Assistant address can open files in it without logging in. The card itself is fine there, but never put private files in `www`.

---

## For YAML users

You can do everything in the visual editor. If you prefer YAML, this is the basic card. Change the sensor names to yours.

```yaml
type: custom:caiec-card
height: 560
items:
  - id: solar
    kind: solar
    name: Solar panels
    x: 150
    y: 150
    size: 210
    entity: sensor.solar_power
  - id: inverter
    kind: inverter
    name: Inverter
    x: 500
    y: 150
    size: 190
  - id: house
    kind: house
    name: House
    x: 850
    y: 150
    size: 210
    entity: sensor.house_power
  - id: battery_1
    kind: battery-stack
    name: Batteries
    x: 500
    y: 400
    size: 200
    count: 3
    entity: sensor.battery_power
    soc_entity: sensor.battery_level
links:
  - from: solar
    to: inverter
  - from: inverter
    to: house
  - from: inverter
    to: battery_1
```

### Values for `kind`

`kind` picks the artwork, and the artwork decides the item's sub-type. The easiest way to get the value is to pick the artwork in the visual editor and look at the YAML. Every value is listed here.

<details>
<summary>Show every <code>kind</code> value</summary>

| Item type | Sub-type | Artwork: `kind` value and name |
|---|---|---|
| Energy producer | Solar panels | `solar` Ground mount<br>`solar-roof` Roof-mounted<br>`solar-carport` Carport canopy<br>`solar-tracker` Pole-mounted tracker<br>`solar-portable` Portable folding<br>`solar-flat` Flat roof rows |
| Energy producer | Wind turbine | `wind` Three-blade<br>`wind-helix` Vertical axis (helix)<br>`wind-drum` Vertical axis (drum)<br>`wind-small` Small with tail fin<br>`wind-farm` Wind farm<br>`wind-roof` On a roof |
| Energy producer | Generator | `generator` Frame with top tank<br>`generator-inverter` Quiet inverter type<br>`generator-standby` Home standby<br>`generator-wheeled` Portable with wheels<br>`generator-trailer` Diesel on a trailer<br>`generator-red` Open frame, side tank |
| Energy consumer | House | `house` Two-story<br>`house-ranch` Single-story ranch<br>`house-modern` Modern two-story<br>`house-cabin` A-frame cabin<br>`house-townhouse` Townhouses<br>`house-farmhouse` Farmhouse with porch |
| Energy consumer | Garage | `garage` Single door<br>`garage-double` Double door<br>`garage-carport` Carport<br>`garage-ev` With EV charger<br>`garage-barn` Barn style<br>`garage-attached` Attached to house |
| Energy consumer | Workshop | `workshop` Woodshop<br>`workshop-steel` Steel building<br>`workshop-studio` Garden studio<br>`workshop-quonset` Quonset hut<br>`workshop-container` Shipping container<br>`workshop-polebarn` Pole barn |
| Energy consumer | Shed | `shed` Wooden shed<br>`shed-leanto` Lean-to<br>`shed-metal` Metal shed<br>`shed-greenhouse` Greenhouse<br>`shed-barn` Mini barn<br>`shed-resin` Resin storage |
| Energy consumer | Camper | `camper` Travel trailer<br>`camper-motorhome` Motorhome<br>`camper-van` Camper van<br>`camper-fifth` Fifth wheel<br>`camper-popup` Pop-up tent trailer<br>`camper-truck` Truck camper |
| Energy consumer | Energy dump | `dump` Space heater<br>`dump-water` Water heater<br>`dump-loadbank` Load bank<br>`dump-baseboard` Baseboard heater<br>`dump-pool` Pool heater<br>`dump-tub` Hot tub |
| Energy consumer | Well pump | `well` Jet pump and pressure tank<br>`well-cutaway` Submersible pump (cutaway)<br>`well-house` Well house<br>`well-controller` Constant pressure controller<br>`well-solar` Well head with solar pump controller |
| Energy consumer | Swimming pool | `pool` Rectangular in-ground<br>`pool-kidney` Kidney shaped<br>`pool-round` Above-ground round<br>`pool-diving` With diving board<br>`pool-lap` Lap pool with loungers |
| Energy consumer | Pool pump | `pool-pump` Standard pump<br>`pool-pump-vs` Variable speed<br>`pool-pump-sand` With sand filter<br>`pool-pump-cart` With cartridge filter<br>`pool-pump-small` Above-ground pool pump |
| Energy consumer | Pool heater | `pool-heater` Heat pump, top fan<br>`pool-heater-inline` Electric inline heater<br>`pool-heater-tall` Heat pump, front fan<br>`pool-heater-poolside` Beside the pool<br>`pool-heater-compact` Compact heater |
| Energy consumer | Hot tub | `hot-tub` Square with wood skirt<br>`hot-tub-barrel` Round wooden barrel<br>`hot-tub-inflatable` Inflatable<br>`hot-tub-cover` With cover lifted<br>`hot-tub-deck` Sunk into a deck |
| Energy consumer | Hot tub heater | `tub-heater` Inline heater tube<br>`tub-heater-pack` Control pack with heater<br>`tub-heater-display` With temperature display<br>`tub-heater-heatpump` Spa heat pump<br>`tub-heater-element` Heating element (cutaway) |
| Energy consumer | Hot tub ozone generator | `ozone` Small ozonator<br>`ozone-cd` Corona discharge<br>`ozone-uv` UV lamp<br>`ozone-injector` With injector<br>`ozone-module` Clip-on module |
| Energy consumer | Sauna | `sauna` Barrel sauna<br>`sauna-cabin` Cabin with chimney<br>`sauna-indoor` Indoor sauna room<br>`sauna-infrared` Infrared cabin<br>`sauna-porch` With front porch |
| Energy consumer | Electric sauna heater | `sauna-heater` Box heater with rocks<br>`sauna-heater-tower` Tower filled with stones<br>`sauna-heater-control` With wall control<br>`sauna-heater-ir` Infrared panel<br>`sauna-heater-guard` With wooden guard |
| Energy consumer | Shop air compressor | `compressor` Upright tank<br>`compressor-wheeled` Horizontal on wheels<br>`compressor-pancake` Pancake<br>`compressor-twin` Twin tank<br>`compressor-screw` Rotary screw cabinet |
| Energy consumer | Shop welder | `welder` MIG on a cart<br>`welder-stick` Stick welder<br>`welder-tig` TIG with foot pedal<br>`welder-multi` Compact multiprocess<br>`welder-bench` On a welding table |
| Energy consumer | Shop plasma table | `plasma` CNC table with gantry<br>`plasma-cutter` Plasma cutter unit<br>`plasma-water` Water table<br>`plasma-handheld` Hand torch cutting plate<br>`plasma-pendant` With control screen |
| Energy consumer | Refrigerator | `fridge` Top freezer<br>`fridge-side` Side by side<br>`fridge-french` French door<br>`fridge-mini` Mini fridge<br>`fridge-glass` Glass door drinks fridge |
| Energy consumer | Freezer | `freezer` Chest freezer<br>`freezer-upright` Upright freezer<br>`freezer-small` Small chest freezer<br>`freezer-glass` Glass door<br>`freezer-drawers` Drawer freezer |
| Energy consumer | Air conditioner | `aircon` Outdoor condenser<br>`aircon-window` Window unit<br>`aircon-split` Mini-split<br>`aircon-portable` Portable<br>`aircon-rv` Rooftop (RV) |
| Energy consumer | Furnace | `furnace` Upright with ducts<br>`furnace-electric` Electric with display<br>`furnace-wall` Wall furnace<br>`furnace-handler` Air handler with heat strips<br>`furnace-attic` Horizontal (attic) |
| Energy consumer | Incandescent light | `bulb` Classic bulb<br>`bulb-edison` Pendant with Edison bulb<br>`bulb-floor` Floor lamp<br>`bulb-table` Table lamp<br>`bulb-chandelier` Chandelier |
| Energy consumer | LED light | `led-light` LED bulb<br>`led-light-recessed` Recessed downlights<br>`led-light-panel` Flat panel<br>`led-light-flood` Flood light<br>`led-light-shop` Hanging shop light |
| Energy consumer | LED light strip | `led-strip` Strip on a reel<br>`led-strip-cabinet` Under cabinet<br>`led-strip-shelf` Along shelves<br>`led-strip-rgb` Color changing<br>`led-strip-neon` Neon flex sign |
| Energy consumer | Countertop stove | `cooktop` Induction with pot<br>`cooktop-double` Double hot plate<br>`cooktop-induction2` Two-zone glass<br>`cooktop-coil` Single hot plate with kettle<br>`cooktop-griddle` Electric griddle |
| Energy consumer | Full cook stove with oven | `range` White coil range<br>`range-steel` Stainless glass top<br>`range-double` Double oven<br>`range-pro` Professional six-burner<br>`range-retro` Retro style |
| Energy consumer | In-wall oven | `wall-oven` Single oven<br>`wall-oven-double` Double oven<br>`wall-oven-combo` Microwave over oven<br>`wall-oven-steam` Steam oven with warming drawer<br>`wall-oven-black` Black glass oven |
| Energy consumer | Water heater | `water-heater` Electric tank<br>`water-heater-tankless` Tankless<br>`water-heater-heatpump` Heat pump<br>`water-heater-point` Under-sink mini tank<br>`water-heater-big` Large tank with drain pan |
| Producer and consumer | Battery | `battery-stack` Stacked modules<br>`battery-tower` Tower<br>`battery-wall` Wall-mounted<br>`battery-rack` Server rack (cabinet)<br>`battery-open` Server rack (open frame)<br>`battery-floor` Floor-standing (on wheels) |
| Producer and consumer | Grid | `grid` Lattice tower<br>`grid-pole` Wooden pole<br>`grid-pad` Pad-mounted transformer<br>`grid-meter` Utility meter<br>`grid-substation` Substation<br>`grid-pedestal` Underground pedestal |
| Pass-through | Inverter | `inverter` Compact<br>`inverter-hybrid` Large hybrid (wall-mounted)<br>`inverter-aio` Off-grid all-in-one<br>`inverter-cabinet` With battery cabinet |
| Pass-through | Charge controller | `charge-controller` Standard<br>`cc-pwm` Small PWM<br>`cc-fins` Large with heat sink<br>`cc-dual` Two solar inputs<br>`cc-din` DIN rail modules<br>`cc-knob` Compact with dial |
| Pass-through | Chargeverter | `chargeverter` Twin fan<br>`cv-rack` Rack mount<br>`cv-portable` Portable with handle<br>`cv-wall` Slim wall mount<br>`cv-brick` Desktop brick<br>`cv-tower` Tower with fan |
| Pass-through | BMS | `bms` Bare board<br>`bms-box` Enclosed with display<br>`bms-smart` Smart module<br>`bms-active` Active balancer board<br>`bms-master` Master controller<br>`bms-rack` Rack mount |
| Pass-through | Shunt | `shunt` With readout<br>`shunt-monitor` With round monitor<br>`shunt-box` Enclosed smart shunt<br>`shunt-copper` Copper bar shunt<br>`shunt-clamp` Clamp-on sensor<br>`shunt-meter` Panel meter |
| Pass-through | Fuse | `fuse` Glass tube<br>`fuse-classt` Class T block<br>`fuse-terminal` Battery terminal fuse<br>`fuse-blade` Blade fuse box<br>`fuse-anl` Flat fuse in holder<br>`fuse-disconnect` Fused disconnect |
| Pass-through | Bus bar | `busbar` Red and black pair<br>`busbar-cover` With clear cover<br>`busbar-posts` Four large posts<br>`busbar-block` Distribution block<br>`busbar-studs` Pair of stud posts<br>`busbar-fused` Fused distributor |
| Pass-through | Smart breaker | `breaker` Smart breaker (Wi-Fi)<br>`breaker-din` Two-pole DIN breaker<br>`breaker-molded` Molded case<br>`breaker-dc` DC breaker<br>`breaker-rotary` Rotary disconnect<br>`breaker-row` Row of DIN breakers |
| Pass-through | Electrical panel | `panel` Breaker panel (open)<br>`panel-sub` Sub-panel (closed)<br>`panel-smart` Smart panel<br>`panel-meter` Meter and main<br>`panel-combiner` Solar combiner box<br>`panel-din` DIN enclosure |
| Pass-through | Transfer switch | `transfer` Rotary switch<br>`transfer-interlock` Panel interlock<br>`transfer-ats` Automatic cabinet<br>`transfer-manual` Manual with switches<br>`transfer-inlet` Generator inlet<br>`transfer-din` Small DIN module |
| Pass-through | AI hub | `hub` AI hub |
| Information only | Energy price | `price` Energy price |
| Information only | Sun | `sun` Sun |
| Buttons, switches and LEDs | Button, Toggle switch, LED | `button`, `switch`, `led` (drawn from their own settings) |

</details>

### Sub-cards, walls and effects in YAML

This adds a workshop sub-card with walls and room names. Clicking the workshop on the main card opens it, and clicking the battery opens its ready-made details card.

```yaml
type: custom:caiec-card
transition:            # defaults for every card
  open: zoom           # how sub-cards open
  back: reverse        # going back: reverse, or any effect
  speed: 0.45          # seconds: 0.25 fast, 0.45 normal, 0.8 slow, 1.3 very slow
wall_style: blueprint  # blueprint or raised
items:
  - id: workshop
    kind: workshop
    name: Workshop
    x: 300
    y: 700
    entity: sensor.workshop_power
    actions:
      click:
        do: card
        card: workshop_card
        transition: slide        # this item's own effect (optional)
        transition_back: fade
        transition_speed: 0.8
  - id: battery_1
    kind: battery-stack
    name: Batteries
    x: 700
    y: 700
    entity: sensor.battery_power
    actions:
      click:
        do: battery_card
cards:
  - id: workshop_card
    title: Workshop
    wall_style: raised       # optional: this sub-card's own style
    wall_color: '#eef2fa'
    wall_width: 10
    wall_height: 28
    transition:
      open: flip             # optional: this sub-card's own effects
    items:
      - id: panel
        kind: panel
        name: Shop panel
        x: 500
        y: 150
        entity: sensor.workshop_power
      - id: welder
        kind: welder
        name: Welder
        x: 400
        y: 600
        entity: sensor.welder_power
    links:
      - from: panel
        to: welder
    walls:
      - points: [[60, 330], [60, 880], [940, 880], [940, 330]]
      - points: [[620, 330], [620, 640]]
    labels:
      - text: Workshop
        x: 300
        y: 830
```

- **Sub-card settings:** each sub-card has its own `items`, `links`, `walls`, `labels` and, if you like, its own `background`, wall settings and `transition`.
- **Positions:** walls and room names use the same positions as items. The card is 1000 wide, and as tall as `height`.
- **Solar forecast:** the action is `do: solar_card`. Its settings sit on the item under `forecast:` with `source` (`auto`, `forecast_solar` or `open_meteo`), `planes` (a list of `kwp`, `tilt` and `azimuth`), `efficiency`, `title`, `style` (`light` or `dark`), `tiles` (`auto`, `on` or `off`), `color_today`, `color_tomorrow`, `show_actual` (true or false), `actual` (a sensor; blank uses the item's own), `color_actual`, `latitude` and `longitude`.
- **Lines on one card:** `lines:` on the main card, or on a sub-card under `cards:`, takes the same settings as `flow:` (`animation`, `line`, `arrows`, `speed`, `width`, `color_mode`, `color`, `forward_color`, `reverse_color`) for the lines on that card only.
- **Flow limit:** `threshold` on the card (watts, default 10), or on one line to override it there.
- **LED checks:** a condition in `led.rules` can have `and:` (a list of more checks, each with `entity`, `op` and `value`) and `match: any` to need just one of them. `op` can be `on`, `off`, `eq`, `ne`, `gt`, `ge`, `lt`, `le` or `none`.
- **Locks and groups:** `locked: true` on an item or a line locks it. `group: Name` on an item or a line puts it in a group. The card's `groups:` list holds each group's settings, for example `groups: [{name: Homes, locked: true}]`.
- **Plus or minus:** `signed_values` on the card, or `sign` on one item, is `out_negative` (the normal choice: minus when giving power), `in_negative` (minus when taking power) or `none`.
- **Line colors:** under `flow:`, `color_mode` is `source`, `direction` or `single`. For `single`, set `color`. For `direction`, set `forward_color` (power flowing from → to) and `reverse_color` (power flowing back). On one line, `color_mode` can be `source`, `direction` or `static`, with `color` for `static` and `forward_color` and `reverse_color` for `direction`.
- **Leftovers:** `balance_tolerance` (watts, default 100) sets the size of leftover to ignore.
- **Battery capacity:** on a battery item, `capacity` (a number), `capacity_unit` (`kWh` or `Ah`), `nominal_voltage` (for Ah), `full_level` (default 100), `show_empty` (`true` or `false`) and `empty_level` (default 0). `show_time: false` hides the time.
- **Effect names:** `instant`, `zoom`, `through`, `portal`, `slide`, `push`, `drop`, `rise`, `flip`, `cube`, `page`, `fade`, `blur`, `dip`, `surge`, `wipe` and `dissolve`.

Each item needs its own `id`. To see the YAML for anything you build in the editor, choose **Show code editor** in the card editor.
