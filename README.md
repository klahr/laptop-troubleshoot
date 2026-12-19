# Dead Laptop Troubleshooting Guide

## Start Here

**Who this guide is for.** Anyone with a laptop that won't turn on, including people who have never held a multimeter. You don't need to know any electronics. Each term is explained in plain words the first time it appears, and there is a [glossary](#16-glossary) at the end.

**What "completely dead" means.** You plug in the charger and press the power button, and nothing happens:

- no power light and no charging light
- no fan
- nothing on the screen
- no sound

If lights come on or the fan spins but there's no picture, the laptop isn't completely dead. Parts of this guide still help, but it is written for the "nothing at all" case.

**What you will learn.**

- The few electricity basics you need, explained with everyday comparisons.
- How to use a multimeter safely, and later an oscilloscope.
- How a laptop powers itself on, one step at a time.
- How to check those steps in order and find the step where it stops.

**How long it takes.**

- Reading the basics (sections 1–4): about an hour.
- The beginner checks (Stages 1–3): about 30–60 minutes with the laptop open.
- The advanced stages: several hours, and longer while you learn to read schematics.

**What you need.**

- A **digital multimeter**. A cheap one is fine for the beginner stages.
- Screwdrivers and a plastic pry tool to open the laptop.
- For the later stages: an **oscilloscope**, plus the **schematic and boardview** for your laptop's board (see [2.7](#27-schematics-and-boardviews)).

**When to stop and get a professional.** Be honest with yourself. Stop and hand the laptop over if:

- the battery is **swollen, hot, punctured or smells odd**. Don't charge it. See [Safety](#12-disconnect-the-battery).
- the fix means replacing tiny parts and you haven't soldered before. Practise on a scrap board first.
- the fault is inside a large chip (CPU, chipset, graphics chip). Replacing those needs a BGA rework station.
- the BIOS chip needs reprogramming and you don't have an SPI programmer.
- the laptop is still under warranty (opening it may void the warranty), or it holds data you can't lose and the storage is soldered to the board.

Stopping early is not failing. If you know what you've already checked, a repair shop can work faster, and that saves you money.

---

## How to Use This Guide

**Power flows through a laptop in a fixed order, so check it in that same order.** Think of a relay race. Each runner can only start when they get the baton. If the third runner never gets it, runners four to eight stand still, but nothing is wrong with them. Find the first runner who didn't get the baton, and you've found the fault.

Each stage has a difficulty level:

- 🟢 **Beginner.** Multimeter only. No soldering. Just follow the steps.
- 🟡 **Intermediate.** You need the boardview to find parts, and you'll read small parts of the schematic.
- 🔴 **Advanced.** Oscilloscope, careful schematic reading, and often fine soldering for the fix.

> ✅ **Beginner stopping point.** The 🟢 parts of Stages 1–3 cover the most common causes of a dead laptop: a bad charger, a broken cable, a loose DC jack, a blown fuse, and an obvious short on the main power line. If you stop there, you have either found the fault or ruled out the cheap causes. Both are useful.

Every stage follows the same pattern:

1. **What this part does**: one or two sentences.
2. **What you need**: tools and files.
3. **Step-by-step**: numbered actions.
4. **What the result means**: how to read what you measured.
5. **Next step**: where to go from here.

> **Important:** Every voltage, resistance and frequency in this guide is a **typical** value. Laptop designs differ a lot between manufacturers, generations and even board revisions. Always check the **schematic and boardview for your specific board** before you decide that a part is faulty.

---

## Table of Contents

- [Start Here](#start-here)
- [How to Use This Guide](#how-to-use-this-guide)

1. [Safety First](#1-safety-first)
2. [Electricity in Plain Words](#2-electricity-in-plain-words)
3. [Tool Basics](#3-tool-basics)
   - [3.1 Multimeter](#31-multimeter)
   - [3.2 Oscilloscope](#32-oscilloscope)
4. [How a Laptop Powers On](#4-how-a-laptop-powers-on)
5. [Overview Flowchart](#5-overview-flowchart)
6. [Stage 1: Charger, Cable and DC Jack](#6-stage-1-charger-cable-and-dc-jack) 🟢
7. [Stage 2: Fuse and Input Stage](#7-stage-2-fuse-and-input-stage) 🟢 / 🟡
8. [Stage 3: Shorts to Ground](#8-stage-3-shorts-to-ground) 🟢 / 🟡
9. [Stage 4: Always-On Power, EC and RTC](#9-stage-4-always-on-power-ec-and-rtc) 🟡
10. [Stage 5: Power Sequencing](#10-stage-5-power-sequencing) 🟡
11. [Stage 6: Main Rails and Buck Converters](#11-stage-6-main-rails-and-buck-converters) 🔴
12. [Stage 7: Clocks and Crystals](#12-stage-7-clocks-and-crystals) 🔴
13. [Stage 8: BIOS Chip (SPI Flash)](#13-stage-8-bios-chip-spi-flash) 🔴
14. [Common Failure Patterns](#14-common-failure-patterns)
15. [Typical Voltages and Readings](#15-typical-voltages-and-readings)
16. [Glossary](#16-glossary)
17. [Final Notes](#17-final-notes)

---

## 1. Safety First

Laptop boards run at low voltage, but you can still hurt yourself or the board. Read this whole section before you open the laptop.

### 1.1 Static Electricity (ESD)

The chips on a laptop board can be damaged by a static spark too small for you to feel. This is called **ESD** (electrostatic discharge). The damage is often hidden: the part works today and fails next week.

- Work on an **ESD mat** and wear a **grounded wrist strap**. The strap has a built-in 1 MΩ resistor for your safety, so don't bypass it.
- Keep boards in **anti-static bags**, not on carpet or plastic.
- Hold the board by its edges. Don't touch component legs or connector pins.
- Avoid wool and synthetic clothing, and very dry air.

### 1.2 Disconnect the Battery

The battery is always connected, and it can push **tens of amps** into a short. If a probe slips while the battery is connected, it can burn a trace or kill a chip in a millisecond.

- **Disconnect the main battery connector before you do anything else.** Removing a clip-on pack isn't always enough: some laptops have a second battery inside.
- **Unplug the coin cell** too (the small round RTC/CMOS battery) before resistance or diode-mode checks. A live coin cell gives false readings.
- Power the board from the **charger only**, ideally one you know works. A charger limits its current and shuts down on a hard short. A battery does not.
- A **swollen, punctured or hot lithium battery** is a fire hazard. Remove it carefully, put it in a fireproof container, and never charge it again.

### 1.3 Drain the Capacitors

Capacitors are small parts that store charge, like tiny water tanks. The big ones on the main power line (called VIN or B+, see [2.3](#23-rails)) can stay charged for seconds or minutes after you unplug.

1. Unplug the charger and disconnect the battery.
2. **Hold the power button for 15–30 seconds.** The board drains itself through its own circuits.
3. Before any resistance or diode-mode check, **measure DC voltage first** and confirm the line reads 0 V. Leftover charge ruins those readings and can damage some meters.
4. If a capacitor is still charged, drain it through a resistor (for example 1 kΩ, 1 W). **Never use a screwdriver.**

### 1.4 Oscilloscope Ground Clip

> ⚠️ **The ground clip on a bench oscilloscope probe is connected to mains earth.** Clip it to anything other than board ground and you create a short through the scope.

A normal oscilloscope plugs into the wall, and the **ground clip of every probe is wired to earth** through the power cord. That has three consequences:

- **The ground clip may only go to board ground (GND).** (More precisely: a point already at earth potential, or one that floats relative to earth. On a laptop board, that means GND.)
- If you clip the ground lead to anything else (a power rail, a MOSFET leg), you short that point to earth through the probe. You get sparks, a burnt ground lead, and possibly a dead board or scope channel.
- **All channels share the same ground.** On a 2- or 4-channel scope, every ground clip must go to board GND.

Also:

- **Never probe the mains side of a charger** (inside the charger brick) with a normal scope. That needs a differential probe or an isolated scope.
- **Never "float" the scope** by removing its earth pin or using a cheater plug. The scope's metal case then sits at whatever voltage you're probing.
- Most laptop chargers are double-insulated or connect their output ground to earth. Either way, you're safe as long as the probe ground only touches **board GND**.
- Use the **short ground spring** on the probe tip for clean readings, and fit it so it can't slip onto a nearby pad.

```mermaid
flowchart TD
    A["Before powering or probing the board"] --> B["Wrist strap on, work on ESD mat"]
    B --> C["Disconnect battery and coin cell"]
    C --> D["Hold power button 15-30 s"]
    D --> E{"Main power line VIN / B+ reads about 0 V?"}
    E -->|Yes| F["Safe for resistance and diode-mode checks"]
    E -->|No| G["Drain the big capacitors through a resistor"]
    G --> E
    F --> H{"Using the oscilloscope?"}
    H -->|Yes| I["Ground clip on board GND only, never on a rail"]
    H -->|No| J["Go on with multimeter checks"]
    I --> K["Power from charger only, never battery, while probing live"]
    J --> K
```

---

## 2. Electricity in Plain Words

You only need a handful of ideas. The comparison used throughout is **water in pipes**.

### 2.1 Voltage, Current and Resistance

- **Voltage** (volts, **V**) is the **pressure** that pushes electricity. A charger gives about 19 V of "pressure". A CPU needs only about 1 V.
- **Current** (amps, **A**) is the **flow**: how much electricity actually moves.
- **Resistance** (ohms, **Ω**) is **how narrow the pipe is**. High resistance means little flow. Low resistance means lots of flow.

They are linked: **current = voltage ÷ resistance**. Same pressure, wider pipe, more flow. Remember this one for short circuits.

### 2.2 Ground

**Ground (GND)** is the 0 V reference that every voltage is measured from. It is like sea level: "a 1000 m mountain" means 1000 m above sea level. "A 3.3 V rail" means 3.3 V above ground.

Ground is also the return path, like the drain that water flows back to. On a laptop board, ground is the large copper areas, the metal screw holes and the metal shields. Your black probe usually goes here.

### 2.3 Rails

A **rail** is a supply line held at one fixed voltage that feeds many parts. Think of a water main at a set pressure feeding many taps.

A laptop has dozens of rails. Their names usually tell you the voltage and when they're on:

- **VIN** or **B+**: the **main input rail**. It carries the charger (or battery) voltage, and every other rail is made from it.
- **+3VALW**, **+5VALW**: 3.3 V and 5 V **always-on** rails. They are live whenever the charger is plugged in, even when the laptop is "off".
- **VCORE**: the CPU core rail, about 1 V when running.

### 2.4 Short Circuits and Open Circuits

A **short circuit** (or just **short**) is an unwanted path straight to ground with almost no resistance. It is like a burst pipe that dumps straight into the drain: water rushes out and the pressure everywhere drops. Because current = voltage ÷ resistance, almost zero resistance means a huge current. The board's protection circuits sense this and shut off, so the laptop looks dead.

Shorts are **the most common cause of a dead board**. Usually one failed part is to blame, often a tiny capacitor.

An **open circuit** is the opposite: a break in the path, like a cut pipe. Nothing flows, so the voltage never arrives. A **blown fuse** is an open circuit. So is a cracked solder joint.

### 2.5 Parts You Will Meet

- **Capacitor**: a tiny tank that stores charge and smooths out the voltage. Usually small beige or brown blocks. When they fail, they often fail *short*.
- **Inductor**: a coil, usually a black square block. Part of every switching regulator.
- **Fuse**: a thin link that burns open if too much current flows, to protect the rest.
- **MOSFET**: an electrically controlled switch, like a valve a chip can open and close.
- **Regulator**: turns a higher voltage into a lower one, like a pressure-reducing valve. Most laptop regulators are **buck converters** (explained in [Stage 6](#11-stage-6-main-rails-and-buck-converters)). Simpler, smaller ones are called **LDOs**.
- **Crystal**: a small metal part that ticks at an exact frequency, like a metronome. Chips use it as their clock.
- **IC** (integrated circuit) or **chip**: a black package with many legs or balls underneath.

The chips that matter most for power-on:

- **Charger IC**: checks the charger and lets its power onto the board.
- **EC** (Embedded Controller, sometimes **KBC**): a small always-on chip that watches the power button and starts everything else. The starter in our relay race.
- **PCH** (Platform Controller Hub): Intel's name for the **chipset**. It manages power states and reads the BIOS. On many modern CPUs it sits inside the CPU package. AMD has an equivalent.
- **SPI flash**: the 8-pin chip that stores the **BIOS** (the first program the computer runs).

### 2.6 Signals: High, Low and Active-Low

A **signal** is a wire that carries a message using its voltage: **high** (for example 3.3 V) or **low** (0 V).

- An **enable** signal (EN) says "turn on" to a regulator.
- A **power-good** signal (PGOOD) answers "my output is ready".

A signal name ending in `#`, `_N` or `_L` (for example `PWRBTN#`) is **active-low**: it does its job when pulled to **0 V**, not when high.

> The Mermaid diagrams in this guide write signal names without the `#` to keep the syntax safe, so `PWRBTN` in a diagram means `PWRBTN#`.

### 2.7 Schematics and Boardviews

- A **schematic** is the circuit diagram of the board. It shows what connects to what, and the names of every rail and signal.
- A **boardview** is a file that shows where each part physically sits. Click a part to see its connections. Many boardviews also include reference diode-mode readings.

To find them, look for the **board number** printed on the motherboard (not the laptop's model name) and search for it. The free program **OpenBoardView** opens most boardview formats. From Stage 2 onward, you'll want both files.

---

## 3. Tool Basics

### 3.1 Multimeter

A **digital multimeter (DMM)** measures voltage, resistance and more. You'll use four dial settings.

**Before every session:**

1. Plug the **black** lead into the **COM** jack.
2. Plug the **red** lead into the **VΩ** jack (it may also show other symbols).
3. Never leave the red lead in the **10 A** or **mA** jack. In those jacks, your next voltage measurement is a dead short.
4. Know your ground point: a screw hole, a metal shield or a large GND pad.

**Golden rule:** measure **volts with power on**. Measure **resistance, diode mode and continuity with power off** (battery and coin cell out, capacitors drained).

#### How-to A: Measure DC voltage (power on)

Used for: charger output, rail voltages, signals.

1. Turn the dial to **V⎓** (V with a straight line). Not **V~**, which is for AC. On a manual-range meter, pick the 20 V range or higher for the charger.
2. Put the **black** probe on ground.
3. Touch the **red** probe to the point you want to measure.
4. Read the display.

- **Good:** close to the expected value (within about ±5 %).
- **0 V:** the voltage isn't arriving.
- **Much lower than expected:** something is overloading the rail, often a short.
- **A minus sign:** the probes are swapped. Harmless, just swap them.

#### How-to B: Continuity (power off)

Used for: fuses, cables, the DC jack, traces. Not for judging shorts on rails (see How-to C).

1. Turn the dial to the **🔊 / )))** symbol.
2. Touch the two probes together. The meter should beep and show about 0 Ω. Now you know it works.
3. Put one probe on each end of what you're testing.

- **Good:** beep, near 0 Ω. The path is connected.
- **Bad:** no beep, display shows **OL** ("open loop"). The path is broken.

> ⚠️ The meter beeps below a threshold (often 20–50 Ω). A healthy rail can read 30 Ω to ground and still beep. So a beep on a rail does **not** mean it's shorted. Use diode mode for that.

#### How-to C: Diode mode (power off): the short check

Used for: checking whether a rail is shorted to ground. This is the most useful reading in this guide.

The meter pushes a small, steady current (about 1 mA) and shows how many **volts** it takes to push it. Healthy rails need a few hundred millivolts. A shorted rail needs almost nothing.

1. Battery and coin cell out, capacitors drained. Confirm **0 V** on the rail with How-to A first.
2. Turn the dial to **▷|**. On many meters it shares a position with continuity. Press **SELECT** or **FUNC** to switch.
3. Put the **red** probe on **ground** and the **black** probe on the **rail**. (This guide uses that convention because it gives stable, comparable readings. Some repair communities use the opposite. Pick one and always use it, especially when you compare with a reference.)
4. Wait a few seconds for the reading to settle.

- **About 0.300–0.800 V:** normal for most rails.
- **About 0.000–0.010 V:** hard short (except CPU and GPU core rails, which are naturally very low; see [Stage 3](#8-stage-3-shorts-to-ground)).
- **OL:** normal on some rails, but it can also mean a broken connection.

#### How-to D: Resistance (power off)

Used for: rail-to-ground resistance, checking resistors.

1. Turn the dial to **Ω**.
2. Black probe on ground, red probe on the rail (or one probe on each end of a resistor).
3. The reading will **climb** for a while as the meter charges the capacitors. Wait until it settles.

- Compare with a reference (boardview, known-good board, similar rail).
- A few ohms is suspicious on most rails, but normal on CPU core rails.
- When in doubt, diode mode is more reliable.

### 3.2 Oscilloscope

A multimeter shows an **average**, like a photo. An oscilloscope (scope) draws **voltage over time**, like a video. It's the only way to see whether a regulator is switching, a crystal is ticking, or the BIOS chip is being read. You won't need it until Stage 4.

> ⚠️ **Ground clip safety: read [1.4](#14-oscilloscope-ground-clip) first.**
> The probe's ground clip is wired to mains earth. **Only ever connect it to board GND.** Every channel's ground clip goes to board GND. Never clip it to a rail or a component leg.

#### How-to E: First-time setup

1. **Set the probe to 10x** using the switch on the probe body.
2. **Set the scope channel to 10x** too (in the channel menu). If they don't match, every reading is off by 10 times.
   Why 10x: it loads the circuit far less than 1x (about 10 MΩ ∥ 10–15 pF instead of 1 MΩ ∥ 100+ pF) and has much more bandwidth.
3. **Compensate the probe.** Clip it to the scope's calibration output (a small square-wave tab). Turn the little screw on the probe until the square wave has flat tops and sharp corners, with no overshoot or rounding.

#### How-to F: Take a measurement

1. Power the board from the **charger only**. Battery disconnected.
2. Connect the **ground clip** (or better, the short ground spring) to **board GND first**, before the tip touches anything.
3. Set **coupling** to **DC**. That shows the true voltage. Use **AC** only for ripple (see [Stage 6](#11-stage-6-main-rails-and-buck-converters)).
4. Set **volts/div** and **time/div** using the table below. Aim for 2–5 cycles across the screen.
5. Set the **trigger** to *Edge*, *Rising*, with the level at about half the expected height. Start in **Auto** mode.
6. Touch the probe tip to the point and hold it steady. A slipping tip can short two tiny neighbouring pins.
7. For one-time events (a button press, a burst of data), switch the trigger to **Single**. Then do the action.

**What you see:**

- **A steady, repeating shape:** the signal is there.
- **A flat line in Auto mode:** no repeating signal right now. Auto keeps drawing even without a trigger, so a short burst can be missed. Use **Normal** or **Single** for bursts.
- **Readings 10 times too big or small:** the probe and channel 10x settings don't match.

**Settings cheat sheet** (starting points, adjust as needed):

| What you're checking | Coupling | Volts/div | Time/div |
|---|---|---|---|
| Rail level | DC | 0.5–1 V | any |
| Buck converter switching node (200 kHz–1 MHz) | DC | 5 V | 1–2 µs |
| Ripple on a rail (20 MHz bandwidth limit **on**) | AC | 10–50 mV | 1–2 µs |
| 32.768 kHz crystal | DC | 200–500 mV | 10–20 µs |
| 24–48 MHz crystal | DC | 200–500 mV | 20–50 ns |
| BIOS chip (SPI) signals, Single trigger | DC | 1–2 V | 20–100 ns |

> **Rule of thumb:** If you're not sure what a signal should look like, look at the **same signal on a known-good board**, or at a similar circuit on the same board (for example another regulator).

---

## 4. How a Laptop Powers On

Back to the relay race. Each step hands the baton to the next. Names vary between brands, but the order almost always looks like this:

1. **Charger → DC jack → fuse.** A barrel charger supplies 19–20 V. A USB-C charger supplies 5 V first and raises it to 15 or 20 V once the laptop asks for more.
2. **The charger IC opens the gate.** It checks that the charger is valid (signals **ACDET** / **ACOK**) and switches on the **input MOSFETs**. The main rail **B+** comes up at about the charger voltage (or battery voltage, on battery).
3. **The always-on rails start.** A regulator makes **3.3 V and 5 V ALW** from B+. These stay on even when the laptop is "off".
4. **The EC wakes up.** It runs on 3.3 V ALW, starts its firmware and watches the power button. It tells the chipset that standby power is good (**RSMRST#** on Intel; AMD has similar).
5. **You press the power button.** The EC sees it and sends **PWRBTN#** to the PCH (chipset).
6. **The PCH releases the sleep signals** **SLP_S5#**, **SLP_S4#**, **SLP_S3#**, in that order. These step the laptop from "soft-off" (state **S5**) to fully on (state **S0**).
7. **The EC switches on the remaining rails in groups:** memory rails (DDR VDDQ, VTT), then system rails (1.8 V, VCCIO and so on), then the CPU core regulator (**VR_ON**).
8. **Each regulator answers "power good" (PGOOD).** These combine into **PCH_PWROK / SYS_PWROK**. Then **PLTRST#** (platform reset) is released, and the CPU starts reading the BIOS from the **SPI flash**.

```mermaid
flowchart LR
    A["Charger"] --> B["Fuse and input MOSFETs"]
    B --> C["B+ main rail"]
    C --> D["3V / 5V always-on"]
    D --> E["EC wakes up"]
    E --> F["Power button"]
    F --> G["PCH sleep signals"]
    G --> H["Main rails"]
    H --> I["Power good, reset released"]
    I --> J["CPU reads BIOS"]
```

**Why this order matters:** each step needs the one before it. A missing CPU voltage is almost never a CPU-regulator problem if the 3.3 V always-on rail is missing. Always find the **first missing step**.

---

## 5. Overview Flowchart

This is the whole guide on one page. Each stage has its own section and smaller flowchart below.

```mermaid
flowchart TD
    START(["Laptop completely dead"]) --> SAFE["Safety prep: battery out, ESD, drain caps"]
    SAFE --> S1{"Stage 1 (Beginner): Charger and cable OK?"}
    S1 -->|No| F1["Replace charger, cable or DC jack"]
    S1 -->|Yes| S2{"Stage 2 (Beginner): Voltage on B+ main rail?"}
    S2 -->|No| S2X["Fuse, input MOSFETs or charger IC"]
    S2 -->|"Low, or charger shuts off"| S3["Stage 3 (Beginner): Find short to ground"]
    S2 -->|Yes| S4{"Stage 4 (Intermediate): 3V and 5V always-on present?"}
    S3 --> S2
    S4 -->|No| S4X["Always-on regulator, its enable, or short on that rail"]
    S4 -->|Yes| S4B{"EC powered and RTC OK?"}
    S4B -->|No| S4Y["EC power, EC crystal, coin cell, EC firmware"]
    S4B -->|Yes| S5{"Stage 5 (Intermediate): Does power-on sequence progress?"}
    S5 -->|No| S5X["Find first missing signal: button, PWRBTN, SLP_S, enables"]
    S5 -->|Yes| S6{"Stage 6 (Advanced): All main rails present and switching?"}
    S6 -->|No| S6X["Faulty regulator, missing enable or shorted rail"]
    S6 -->|Yes| S7{"Stage 7 (Advanced): Clocks running?"}
    S7 -->|No| S7X["Crystal, its capacitors, or chip not powered"]
    S7 -->|Yes| S8{"Stage 8 (Advanced): BIOS chip being read?"}
    S8 -->|No| S8X["Reset or PWROK missing, PCH or CPU fault"]
    S8 -->|"Yes, but no boot"| S8Y["Corrupt BIOS, RAM or CPU problem"]
```

---

## 6. Stage 1: Charger, Cable and DC Jack

**Difficulty:** 🟢 Beginner

**What this part does.** The charger turns wall power into the low DC voltage the laptop runs on. The cable and the DC jack (the socket on the laptop) carry it to the board. Many "dead" laptops just have a bad charger or a broken jack, so rule these out before anything else.

**What you need.**

- Multimeter.
- For USB-C: another device that charges over USB-C Power Delivery (a phone or another laptop). An inline USB-C power meter is cheap and very useful, if you can get one.

**Step-by-step.**

*A. Barrel charger (round plug)*

1. Plug the charger into the wall, but **not** into the laptop.
2. Set the meter to **DC volts** (How-to A).
3. Put the **red** probe on the **centre pin** (inside the plug) and the **black** probe on the **outer metal sleeve**.
4. Compare the reading with the voltage on the charger's label.
5. Keep watching the display and **wiggle the cable**, especially at the plug and where the cable enters the brick. A flickering reading means a broken wire inside.

*B. USB-C charger*

A USB-C Power Delivery (**PD**) charger **outputs only 5 V until the laptop asks for more** (9, 15 or 20 V, or 28 V and above with **EPR**, extended power range). The asking happens over the cable's **CC** wires.

1. Don't judge the charger by its 5 V output. **5 V is normal when idle.**
2. Plug the charger into another PD device. If that device charges at full speed (or the power meter shows 9 V or more), the charger works.

*C. DC jack (laptop open)*

1. Unplug the charger. Open the laptop and **disconnect the battery** (see [1.2](#12-disconnect-the-battery)).
2. Set the meter to **continuity** (How-to B).
3. Check from the jack's **centre pin** to its pad on the board (or to the board-side connector, if the jack sits on a short cable).
4. Check from the jack's **outer sleeve** to board ground.
5. Look closely at the jack's solder joints with a magnifier or your phone's camera zoom. **Cracked joints** are very common, because the jack takes a lot of mechanical stress.

**What the result means.**

- **Barrel charger within about ±5 % of its label** (for example 18.5–20.5 V for a 19.5 V charger): the charger is fine.
- **0 V, or a very low pulsing voltage:** the charger is dead or in protection mode. Replace it.
- **Flickers when wiggled:** the cable is broken. Replace the charger.
- **Some chargers have a third pin** (an "ID" pin, used by Dell and some HP and Lenovo models) that tells the laptop the charger's wattage. A broken ID pin can stop charging or slow the laptop down, but the laptop **usually still powers on**. A totally dead board is rarely caused by the ID line alone.
- **USB-C charger works on another device, but stays at 5 V on the laptop:** the charger is fine. The laptop's own **PD controller** (the chip that does the asking), its power supply or its firmware isn't doing its job. That's on the laptop side.
- **No continuity through the jack:** replace the jack or its cable, or reflow (re-melt) the cracked joints.

**Next step.** Charger, cable and jack all good → [Stage 2](#7-stage-2-fuse-and-input-stage).

```mermaid
flowchart TD
    A["Stage 1: Outside checks"] --> B{"Barrel or USB-C charger?"}
    B -->|Barrel| C["Measure centre pin to sleeve, charger not in laptop"]
    C --> D{"Matches label within about 5 percent?"}
    D -->|No| E["Faulty charger or cable: replace"]
    D -->|Yes| F["Wiggle the cable while measuring"]
    F --> G{"Reading steady?"}
    G -->|No| E
    G -->|Yes| J["Check DC jack continuity to board"]
    B -->|"USB-C"| H["Expect only 5 V until the laptop asks for more"]
    H --> I{"Charger works on another device?"}
    I -->|No| E
    I -->|Yes| J2["Charger OK, suspect laptop PD controller side"]
    J2 --> K["Go to Stage 2"]
    J --> L{"Jack centre and ground connected?"}
    L -->|No| M["Replace DC jack or its cable, reflow joints"]
    L -->|Yes| K
```

---

## 7. Stage 2: Fuse and Input Stage

**Difficulty:** 🟢 Beginner (fuse and B+) · 🟡 Intermediate (charger IC)

**What this part does.** This is the "front door" of the board. Power from the jack passes a **fuse**, a spike protector, and a pair of **input MOSFETs** (switches) that the **charger IC** opens only when it sees a valid charger. What comes out is **B+**, the main rail everything else runs from. This area takes every spike and spill, so it fails often.

A typical barrel-jack layout:

```
DC jack → fuse → (TVS spike protector) → input MOSFETs → current-sense resistor → B+ / VIN
                                              ↑
                                  Charger IC (checks charger, drives MOSFETs)
```

- **Fuse:** a small surface-mount part near the jack, often labelled "F" or "PF" in the boardview.
- **TVS diode:** absorbs voltage spikes. When it fails, it usually fails *short*, which pulls the input to ground and makes the charger shut off.
- **Input MOSFETs:** usually two, placed back to back so they can block current in both directions.
- **Charger IC** (for example TI BQ24xxx, Renesas ISL95xx, Richtek RT9xxx): senses the charger through a resistor divider on its **ACDET** pin. When the charger is valid, it tells the EC (**ACOK / ACIN**) and switches the MOSFETs on.
- On **USB-C** laptops, a **PD controller** (for example TI TPS65xxx, Infineon CCGx) sits in front of all this, and handles the voltage request and its own power switch.

**What you need.**

- Multimeter.
- Boardview, to find the fuse and the B+ rail.
- Schematic and the charger IC's datasheet, for the 🟡 part.

**Step-by-step.** Charger connected, battery **disconnected**.

🟢 *Fuse and B+*

1. Find the fuse near the DC jack (use the boardview).
2. **DC volts**: measure from **ground to the jack side** of the fuse.
3. Measure from **ground to the other side** of the fuse.
4. Find **B+** in the boardview (often named VIN, B+, or similar) and measure it at one of its large capacitors.
5. Watch the charger's light and your reading as you connect. Does the voltage **drop or pulse**?

🟡 *Charger IC*

6. **ACDET pin**: typically about 1–3 V. Check the datasheet for the threshold (often around 2.4 V).
7. **Charger IC supply (VCC/VDD)** and its **internal regulator output (REGN / VDDP)**, often about 5–6 V.
8. **MOSFET gates**: compare each gate voltage with its source pin. The gate should change when the charger is connected.

**What the result means.**

- **No voltage on the jack side of the fuse:** go back to the jack ([Stage 1](#6-stage-1-charger-cable-and-dc-jack)).
- **Voltage on the jack side, 0 V on the other side:** the fuse is **open** (blown). **Don't just replace it.** A fuse usually blows because of a short further down. Check for one first ([Stage 3](#8-stage-3-shorts-to-ground)).
- **Voltage drops or pulses when connected:** something is overloading the input. Go to [Stage 3](#8-stage-3-shorts-to-ground).
- **ACDET 0 V:** check the divider resistors that feed it.
- **VCC present but REGN missing:** the charger IC is likely faulty.
- **Gates never change:** the charger IC isn't driving them, or a MOSFET is damaged.
- **B+ close to the charger voltage** (minus a small drop): the input stage works.

**About the main battery.**

- You **don't need** the battery to diagnose a dead board. Leave it disconnected at first.
- Once the board runs on the charger, test the battery separately. Many boards **won't start on the charger if a deeply drained or faulty battery is connected**, because the charger IC tries to recover the battery and holds the system off.
- Some models (some business laptops in particular) **won't start on the charger alone without a battery**, by design or because of a firmware setting. Check notes for your model.

**Next step.** B+ present and steady → [Stage 4](#9-stage-4-always-on-power-ec-and-rtc). B+ low, pulsing, or the fuse is blown → [Stage 3](#8-stage-3-shorts-to-ground).

```mermaid
flowchart TD
    A["Stage 2: Charger on, battery out"] --> B{"Charger voltage at fuse, jack side?"}
    B -->|No| B1["Back to Stage 1: jack or its cable"]
    B -->|Yes| C{"Charger voltage at fuse, other side?"}
    C -->|No| C1["Fuse blown: look for a short before replacing"]
    C1 --> SHORT["Go to Stage 3"]
    C -->|Yes| D{"Voltage steady when connected?"}
    D -->|"No, drops or pulses"| SHORT
    D -->|Yes| E{"ACDET above threshold?"}
    E -->|No| E1["Check ACDET divider resistors"]
    E -->|Yes| F{"Charger IC REGN present?"}
    F -->|No| F1["Charger IC faulty or not powered"]
    F -->|Yes| G{"MOSFET gates switching?"}
    G -->|No| G1["Charger IC fault or ACOK path problem"]
    G -->|Yes| H{"B+ close to charger voltage?"}
    H -->|No| H1["Input MOSFET open: replace"]
    H -->|Yes| I["Input stage OK: go to Stage 4"]
```

---

## 8. Stage 3: Shorts to Ground

**Difficulty:** 🟢 Beginner (checking for a short) · 🟡/🔴 Intermediate to Advanced (finding the exact part)

**What this part does.** This isn't a part, it's a check. A failed capacitor, MOSFET or chip can connect a rail straight to ground. The regulator (or the charger) sees far too much current and shuts down to protect itself, so the board looks dead. This is the most common cause of a dead laptop.

**Typical signs:**

- The charger's light **dims or goes out** when you plug it into the laptop.
- B+ reads **much lower** than the charger voltage (for example 2–5 V), or **pulses** on and off (called "hiccup").

**What you need.**

- Multimeter.
- Boardview, ideally one with reference diode-mode values.
- For finding the exact part (optional): a current-limited bench power supply, isopropyl alcohol, freeze spray, or a thermal camera.

**Step-by-step.** 🟢 *Check a rail for a short*

1. Unplug the charger. Battery and coin cell **out**. Drain the capacitors ([1.3](#13-drain-the-capacitors)).
2. Confirm **0 V** on the rail.
3. Set the meter to **diode mode** (How-to C). **Red on ground, black on the rail.**
4. Measure at a **capacitor** or **inductor** on that rail. They have big pads and are easy to reach.
5. Start with **B+**, then any rail you suspect.
6. Compare with:
   - the **boardview's** reference values,
   - a **known-good board** of the same model,
   - **similar rails** on the same board.

**What the result means.**

| Reading (diode mode) | Meaning |
|---|---|
| **0.000–0.010 V** | Hard short. Exception: CPU and GPU core rails (see below). |
| **0.010–0.100 V** | Suspicious. A partial short, or normal for a very high-current rail. Compare with a reference. |
| **0.300–0.800 V** | Normal for most rails. |
| **OL** | Normal on some isolated rails, but it can also mean a broken trace or a missing part. |

- **CPU core rails (VCORE, VCCGT, VCCSA)** often read **very low** (a few mV in diode mode, or only a few ohms) on a healthy board, because the CPU is a large load. **Don't call a CPU rail shorted without a reference value.**
- A short on **B+** is usually a **shorted capacitor**, a **shorted MOSFET** (often the top switch of a regulator), the **charger IC**, or the **TVS diode**.

🟡/🔴 *Find the shorted part*

A rail can have dozens of capacitors. To find the bad one, pick a method:

**Method 1: Voltage injection** (needs a bench power supply)

1. Set the supply to the rail's **normal voltage or lower**. Never higher.
2. Set the **current limit** to about 1–3 A to start.
3. Connect the supply's positive lead to the shorted rail and its negative lead to GND.
4. The shorted part takes all the power and **warms up**. Find it by:
   - **touch** (carefully),
   - **isopropyl alcohol** (it evaporates first on the hot spot),
   - **freeze spray** (the frost melts first on the hot part),
   - a **thermal camera**, if you have one.
5. For **VCORE or other CPU rails**, stay below the rail's normal voltage. Above about 1 V can damage the CPU.

**Method 2: Compare along the rail** (multimeter only)

- With a sensitive meter and a small current flowing, the **millivolt drop** along the copper is lowest nearest the short.
- Without an injection source this is hard, but comparing resistance at different capacitors on the rail can sometimes point the way.

**Method 3: Remove parts one at a time**

- Lift one part (start with big capacitors, MOSFETs and anything near liquid damage), then measure again.
- Slow, but it needs no extra equipment. It does need soldering.

**Next step.** Short found and fixed → back to [Stage 2](#7-stage-2-fuse-and-input-stage) and check B+ again. No short → continue where you came from.

```mermaid
flowchart TD
    A["Stage 3: Suspected short"] --> B["Power off, battery and coin cell out, caps drained"]
    B --> C["Diode mode: red on GND, black on rail"]
    C --> D{"Reading near 0.000 V?"}
    D -->|No| E{"Matches reference value?"}
    E -->|Yes| F["Rail OK: return to previous stage"]
    E -->|No| G["Partial short or leak: compare with known-good board"]
    D -->|Yes| H{"CPU or GPU core rail?"}
    H -->|Yes| I{"Matches its very low reference?"}
    I -->|Yes| F
    I -->|No| J["Likely shorted CPU, GPU or MOSFET"]
    H -->|No| K["Confirmed short: find the part"]
    G --> K
    J --> K
    K --> L{"Bench supply available?"}
    L -->|Yes| M["Inject at or below rail voltage, current limited"]
    M --> N["Find hot spot: touch, alcohol, freeze spray, thermal cam"]
    L -->|No| O["Lift capacitors and MOSFETs one at a time"]
    N --> P["Replace the hot part and measure again"]
    O --> P
```

> ✅ **Beginner checkpoint.** If you've done the 🟢 parts of Stages 1–3, you have checked the charger, cable, DC jack, fuse, the B+ rail and the most obvious shorts. That covers a large share of dead laptops. If you're stopping here, write down what you measured. A repair shop will thank you for it. The stages below need a schematic, more patience, and from Stage 6 an oscilloscope.

---

## 9. Stage 4: Always-On Power, EC and RTC

**Difficulty:** 🟡 Intermediate

**What this part does.** The **always-on rails** (also called ALW, standby or S5 rails) power the parts that must run even when the laptop is "off": the **EC** (which watches the power button) and the **RTC** (real-time clock). If they're missing, pressing the button can't do anything.

**What you need.**

- Multimeter.
- Schematic and boardview, to find the always-on regulator, the EC and the RTC parts.
- Oscilloscope (optional here; needed for the switching check in step A5).

**Step-by-step.** Charger connected, battery out.

*A. The 3 V and 5 V always-on rails*

These are usually made by a **dual buck controller** (for example TI TPS51225, Richtek RT8223), or sometimes by a small LDO for the EC's 3.3 V. Typical names: **+3VALW, +5VALW, +3V_S5, +5V_S5, 3VPCU, 5VPCU, VCC3_SUS**.

1. Measure the controller's **input (VIN)**. It should equal B+.
2. Measure its **internal regulator outputs (VREG3 / VREG5)**, typically 3.3 V and 5 V. These are usually the first things to come up.
3. Measure its **enable pins** (EN, EN1/EN2). They must be high. They are often tied to B+ through a resistor, or driven by the EC or a small LDO.
4. Measure the **outputs**, 3.3 V and 5 V, at the output inductors.
5. With the scope: check the **switching node** at the inductor (see [Stage 6](#11-stage-6-main-rails-and-buck-converters) for how to read it).

*B. EC power*

1. Measure **every** 3.3 V supply pin on the EC (often several: VCC, VSTBY, AVCC).
2. Check the **EC reset** pin (VCC_RST / ECRST#). It must be high (released).
3. The EC needs a **clock**, either a 32.768 kHz crystal or an internal oscillator. See [Stage 7](#12-stage-7-clocks-and-crystals).

*C. RTC and coin cell*

The coin cell (CR2032 or a rechargeable ML type) powers the **RTC** inside the PCH and keeps the BIOS settings (the **CMOS**).

1. Measure **VCCRTC** at the PCH side: about **3.0 V** from the coin cell, or about 3.0–3.3 V from the board when powered.
2. Check **RTCRST#** and **SRTCRST#**. They must be high. They rise a moment after RTC power arrives, delayed by a resistor and capacitor.
3. Try **clearing CMOS**: unplug the coin cell for a few minutes (or short the CMOS jumper, if there is one). Cheap to try when everything looks fine but nothing starts.

**What the result means.**

- **Controller VIN missing:** broken path from B+ (a resistor or trace).
- **VIN present, VREG3/VREG5 missing:** the controller is faulty.
- **Enables low:** follow the enable back to its source (pull-up resistor, EC or LDO).
- **Enables high, outputs missing:** check the rail for a short ([Stage 3](#8-stage-3-shorts-to-ground)). No short → the controller or its MOSFETs are faulty.
- **EC supply pins missing:** check the trace, ferrite bead or LDO that feeds them.
- **EC reset stuck low:** check the reset circuit and the RSMRST# logic.
- **EC powered but dead:** **corrupt EC firmware** can make a board totally dead even with perfect rails. The EC often loads its firmware from the shared SPI flash or from its own internal flash.
- **RTC voltage missing or RTCRST# low:** replace the coin cell, and check the RTC diode and the delay circuit. On Intel systems, missing RTC power can stop the PCH from ever starting.

**Next step.** All always-on power, EC and RTC good → [Stage 5](#10-stage-5-power-sequencing).

```mermaid
flowchart TD
    A["Stage 4: B+ present"] --> B{"Controller VIN equals B+?"}
    B -->|No| B1["Broken path from B+: resistor or trace"]
    B -->|Yes| C{"VREG3 and VREG5 present?"}
    C -->|No| C1["Always-on controller faulty"]
    C -->|Yes| D{"Enable pins high?"}
    D -->|No| D1["Check enable source: pull-up, EC or LDO"]
    D -->|Yes| E{"3V and 5V always-on at output?"}
    E -->|No| E1{"Rail shorted to GND?"}
    E1 -->|Yes| E2["Go to Stage 3"]
    E1 -->|No| E3["Controller or its MOSFETs faulty"]
    E -->|Yes| F{"All EC 3.3 V supply pins present?"}
    F -->|No| F1["Trace, ferrite or LDO feeding EC"]
    F -->|Yes| G{"EC reset released?"}
    G -->|No| G1["Check reset circuit and RSMRST logic"]
    G -->|Yes| H{"RTC about 3 V and RTCRST high?"}
    H -->|No| H1["Replace coin cell, check RTC diode and delay"]
    H -->|Yes| I["Always-on side OK: go to Stage 5"]
```

---

## 10. Stage 5: Power Sequencing

**Difficulty:** 🟡 Intermediate (multimeter) · 🔴 Advanced (scope timing)

**What this part does.** When you press the button, a chain of signals passes the baton from the button to the EC, to the PCH, and back to the regulators. If B+ and the always-on rails are fine but the button does nothing, the chain is broken somewhere. Each signal is just high or low, so you can check it with a multimeter.

**What you need.**

- Multimeter.
- Schematic, to find each signal (names vary).
- Oscilloscope (optional, to see the timing).

**The signal chain.** Typical for **Intel**. AMD is similar with different names (for example **S0A3_GPIO, RSMRST_L, SLP_S3_L, SLP_S5_L**).

| # | Signal | What it should do | From → to |
|---|---|---|---|
| 1 | **ACOK / ACIN** | High when the charger is valid | Charger IC → EC |
| 2 | **RSMRST#** | High when always-on rails are good | EC (or logic) → PCH |
| 3 | **NBSWON# / PWRSW#** | 3.3 V idle; **low while the button is pressed** | Power button → EC |
| 4 | **PWRBTN#** | High; **short low pulse** when the EC passes the press on | EC → PCH |
| 5 | **SLP_S5#** | Low when off; **goes high** to leave S5 | PCH → EC / regulators |
| 6 | **SLP_S4#** | Goes high | PCH → EC / memory rail enables |
| 7 | **SLP_S3#** | Goes high | PCH → EC / system rail enables |
| 8 | **Enables** (SUSP#, SYSON, MAINON, VR_ON…) | Go high | EC → regulators |
| 9 | **PGOOD** signals | Go high when each rail is ready | Regulators → EC / PCH |
| 10 | **PCH_PWROK, SYS_PWROK, PM_DRAM_PWRGD** | Go high | EC → PCH |
| 11 | **PLTRST#** | Goes high (reset released) | PCH → CPU and devices |

**Step-by-step.** Charger connected, battery out.

1. **Check the power button line first.** Measure it to ground: it should be **3.3 V idle** and **0 V while pressed**. On laptops, the button often sits on a small separate board with a flex cable.
2. Go down the table. Measure each signal **before and after** pressing the button.
3. Stop at the **first signal that doesn't do what it should**. The fault is in the part that should produce it, or one of that part's inputs is missing.
4. 🔴 With the scope: put channel 1 on **PWRBTN#**, trigger in **Single** mode on the falling edge, and put channel 2 on **SLP_S3#** or an enable. Press the button. You'll see the real timing.

**What the result means.**

- **Button line always 0 V:** the button, flex cable or daughterboard is shorted.
- **Button line always 3.3 V, even when pressed:** the button, flex or connector is open.
- **No pulse on PWRBTN# when pressed:** the EC isn't running (power, clock, firmware), or the button circuit is faulty.
- **PWRBTN# pulses but the SLP_S signals stay low:** the PCH isn't ready: RSMRST# missing, RTC power, PCH standby power, or a faulty PCH.
- **SLP_S3# goes high but an enable stays low:** EC firmware or EC pin problem, or a missing input to the EC.
- **Enable high but PGOOD low:** that regulator is failing or its rail is overloaded. Go to [Stage 6](#11-stage-6-main-rails-and-buck-converters).
- **Rails come up, then everything shuts off after 1–5 seconds:** a missing PGOOD, or the EC is waiting for a signal that never comes. Strictly that isn't "completely dead", but the cause is in this same chain.

**Next step.** The chain completes up to PLTRST# → [Stage 7](#12-stage-7-clocks-and-crystals) and [Stage 8](#13-stage-8-bios-chip-spi-flash). A PGOOD is missing → [Stage 6](#11-stage-6-main-rails-and-buck-converters).

```mermaid
flowchart TD
    A["Stage 5: Always-on OK, EC powered"] --> B{"ACOK high at EC?"}
    B -->|No| B1["Charger IC or ACOK pull-up fault"]
    B -->|Yes| C{"RSMRST high at PCH?"}
    C -->|No| C1["Always-on PGOOD logic, EC not running, PCH standby rails"]
    C -->|Yes| D{"Button line 3.3 V idle, 0 V pressed?"}
    D -->|"Always 0 V"| D1["Shorted button, flex cable or daughterboard"]
    D -->|"Always 3.3 V"| D2["Open button, flex or connector"]
    D -->|Yes| E{"PWRBTN pulses low on press?"}
    E -->|No| E1["EC not running: power, clock, firmware"]
    E -->|Yes| F{"SLP_S5, SLP_S4, SLP_S3 go high?"}
    F -->|No| F1["PCH not ready: RTC, standby rails, PCH fault"]
    F -->|Yes| G{"EC enables go high?"}
    G -->|No| G1["EC firmware or EC pin fault"]
    G -->|Yes| H{"PGOOD signals go high?"}
    H -->|No| H1["Go to Stage 6: check the rail whose PGOOD is low"]
    H -->|Yes| I{"PWROK and PLTRST go high?"}
    I -->|No| I1["EC or PCH logic, a PGOOD missing in the chain"]
    I -->|Yes| J["Sequence OK: go to Stage 7 and 8"]
```

---

## 11. Stage 6: Main Rails and Buck Converters

**Difficulty:** 🔴 Advanced

**What this part does.** The main rails feed the CPU, memory and chipset. Almost all of them come from **buck converters**: regulators that step B+ down to a low voltage. The multimeter tells you *whether* the voltage is there. The scope tells you *why* it isn't.

**How a buck converter works.** Imagine filling a bucket from a high-pressure hose by flicking the tap on and off very fast. The longer the tap is open in each cycle, the higher the level. A buck converter does this electrically:

- A **high-side MOSFET** connects the inductor to B+ for a short moment.
- Then a **low-side MOSFET** connects it to ground.
- The point where the two MOSFETs and the inductor meet is the **switching node** (also called **PHASE**, **LX** or **SW**).
- The inductor and the output capacitors smooth the pulses into a steady voltage.
- The fraction of time the high side is on (the **duty cycle**) sets the output: `Vout ≈ Vin × duty cycle`. For example, 1.2 V from 19 V B+ is a duty cycle of about 6 %. This way of regulating is called **PWM** (pulse width modulation).

**Typical main rails:**

| Rail | Typical voltage | Feeds |
|---|---|---|
| **VCORE / VCC_CORE** | About 0.6–1.5 V (changes all the time; the CPU requests it via VID/SVID) | CPU cores |
| **VCCGT / VGFX** | About 0.6–1.3 V (changes) | Built-in graphics |
| **VCCSA** | About 0.8–1.05 V | CPU System Agent |
| **VCCIO / VCC1P05 / VCCPRIM** | About 0.95–1.05 V | CPU and PCH input/output |
| **1.8 V (VCC1P8)** | 1.8 V | PCH, SPI flash on some boards, misc. |
| **DDR VDDQ / VDDR** | 1.5 V (DDR3), 1.35 V (DDR3L), 1.2 V (DDR4), 1.1 V (DDR5), 0.6 V (LPDDR4X VDDQ) | Memory |
| **VTT** (memory termination) | Half of VDDQ: 0.75 / 0.675 / 0.6 V | Memory |
| **VPP (DDR4)** | 2.5 V | DDR4 |
| **3V / 5V S0** (switched) | 3.3 / 5 V | USB, SSD, other peripherals |

**What you need.**

- Multimeter and oscilloscope.
- Schematic, to find each rail's controller, enable pin and PGOOD.

**Step-by-step.** Charger connected, battery out, laptop "on" (button pressed, sequence started).

1. **Multimeter:** measure each rail at its output inductor or capacitor. Note any that are missing or wrong.
2. For a missing rail, measure the controller's **supply (VIN, VCC)** and its **enable pin**.
3. **Scope on the switching node** (the inductor pad on the MOSFET side): **DC coupling**, about **5 V/div** (B+ can be 20 V), **1–2 µs/div**.
4. If the switching node is flat, probe the **gate drive** pins (**UGATE / LGATE**) to see whether the controller is trying.
5. Check the **BOOT capacitor** voltage (the high-side gate supply). It should be roughly B+ + 5 V.
6. **Ripple** (the small leftover wobble on a rail), for rails that are present:
   1. Probe **at the output capacitor**, not at the inductor, with the **ground spring** on the capacitor's own GND pad.
   2. **AC coupling**, **20 MHz bandwidth limit on**, about **10–50 mV/div**.

**What the result means.**

*Switching node:*

| What you see | Meaning |
|---|---|
| **Clean rectangular pulses from 0 V to B+**, steady frequency (often 200 kHz–1 MHz) | Switching normally. |
| **Flat at 0 V** | Not switching: no enable, no controller supply, faulty controller, or it's in protection. |
| **Flat at B+** | High-side MOSFET **shorted** or stuck on. Dangerous: the output may be at full B+. |
| **Short bursts, then a pause** (hiccup) | **Overcurrent protection.** The rail is overloaded or shorted. Go to [Stage 3](#8-stage-3-shorts-to-ground). |
| **Uneven pulse widths or gaps at light load** | Often **normal** power-saving mode (PFM / skip mode). Not a fault. |
| **Pulses look fine but output voltage is wrong** | Feedback resistor, output capacitor or inductor problem. |

*Other checks:*

- **Gates driven but switching node flat:** the MOSFETs are faulty.
- **No gate drive:** the controller is faulty or in protection.
- **Ripple of tens of mV or less:** healthy.
- **Ripple of hundreds of mV,** or much larger than on similar rails: dried-out or cracked **output capacitors** (polymer capacitors especially), or an unstable feedback loop.

**Next step.** All rails present with low ripple → [Stage 7](#12-stage-7-clocks-and-crystals). Enable missing → back to [Stage 5](#10-stage-5-power-sequencing).

```mermaid
flowchart TD
    A["Stage 6: Check each main rail"] --> B{"Rail voltage right on multimeter?"}
    B -->|Yes| C["Scope: ripple at output cap"]
    C --> C1{"Ripple low, tens of mV?"}
    C1 -->|Yes| OK["Rail OK: check next rail"]
    C1 -->|No| C2["Output caps or feedback loop fault"]
    B -->|No| D{"Controller VIN and VCC present?"}
    D -->|No| D1["Missing supply: trace back upstream"]
    D -->|Yes| E{"Enable pin high?"}
    E -->|No| E1["Back to Stage 5: sequencing"]
    E -->|Yes| F{"Switching node on scope?"}
    F -->|"Flat at 0 V"| G{"Gate drive signals present?"}
    G -->|No| G1["Controller faulty or in protection"]
    G -->|Yes| G2["MOSFETs faulty: replace"]
    F -->|"Flat at B+"| H["High-side MOSFET shorted: replace, check load for damage"]
    F -->|"Bursts then pause"| I["Overcurrent hiccup: go to Stage 3"]
    F -->|"Normal pulses"| J{"Output voltage still wrong?"}
    J -->|Yes| J1["Check feedback resistors, inductor, output caps"]
    J -->|No| OK
```

---

## 12. Stage 7: Clocks and Crystals

**Difficulty:** 🔴 Advanced

**What this part does.** Digital chips need a steady beat to work, like musicians need a metronome. A **crystal** provides it. If the crystal for the EC or PCH doesn't tick, the chip has power but does nothing, and the board looks dead even though every rail is correct.

**Common crystals:**

| Crystal | Typical frequency | Used by | When it runs |
|---|---|---|---|
| **RTC crystal** | **32.768 kHz** | PCH RTC, sometimes EC | Always (from coin cell or always-on power) |
| **EC crystal** (if fitted) | 32.768 kHz, or none (internal oscillator) | EC | When the EC is powered |
| **PCH / SoC main crystal** | **24 MHz** (older Intel), **38.4 MHz** (newer Intel), **48 MHz** (AMD), 25 MHz on some | PCH / SoC | When the PCH's standby or main power is on |
| **LAN / Wi-Fi / audio crystals** | 25 MHz, 24.576 MHz, etc. | Those chips | When that chip is powered |

> A crystal only ticks when **the chip that drives it is powered**. A silent 24/38.4 MHz crystal on a board that hasn't left S5 can be completely normal. Check the power state first.

**Why probing can stop the clock.** A crystal circuit is delicate. It uses tiny **load capacitors** of a few pF (often 6–22 pF), and the probe adds its own:

- **1x probe: about 100 pF or more.** This often **stops the crystal completely**. Never use 1x on a crystal.
- **10x probe: about 10–15 pF and 10 MΩ.** Still similar to the load capacitors. It can **shift the frequency, shrink the signal, or stop a weak crystal**.

So: **if the signal stops when the probe touches, that doesn't prove the crystal is bad.** It was working until you loaded it.

**What you need.**

- Oscilloscope with a **10x** probe and a **short ground spring**.
- Schematic, to find the crystals and any buffered clock outputs.

**Step-by-step.**

1. Scope setup: 10x, ground spring, **Normal** trigger. Timebase about 10–20 µs/div for 32.768 kHz, or 20–50 ns/div for main crystals.
2. Probe the crystal's **output pin (XOUT)** rather than its input. Even better, use a **buffered clock output** from the chip, which doesn't care about probe loading. For example **SUSCLK** (32.768 kHz from the PCH).
3. Check the **32.768 kHz RTC clock** first, then the **EC clock** (if it has an external crystal), then the **main PCH crystal** (only once the board has left S5).

**What the result means.**

- **Sine-like wave,** a few hundred mV to about 1 V peak-to-peak on 32.768 kHz, often 0.5–1.5 V peak-to-peak on main crystals: running.
- **No RTC clock, no RTC voltage:** go back to [Stage 4](#9-stage-4-always-on-power-ec-and-rtc).
- **No RTC clock on the crystal, but SUSCLK present:** it's running; the probe was loading it.
- **No RTC clock and no SUSCLK:** replace the RTC crystal and its load capacitors, then suspect the PCH.
- **No EC clock:** EC crystal, its capacitors, or the EC.
- **No main crystal, board still in S5:** may be normal, not yet a fault.
- **No main crystal after leaving S5:** main crystal, its capacitors, or the PCH.
- **A multimeter can't verify a crystal.** You may see about 0.2–0.6 V DC on each pin of a working 32.768 kHz crystal, but that doesn't prove it's ticking.

**Next step.** Clocks running → [Stage 8](#13-stage-8-bios-chip-spi-flash).

```mermaid
flowchart TD
    A["Stage 7: Clocks"] --> B["Scope: 10x probe, ground spring, Normal trigger"]
    B --> C{"32.768 kHz RTC clock present?"}
    C -->|No| C1{"RTC voltage present?"}
    C1 -->|No| C2["Back to Stage 4: RTC power"]
    C1 -->|Yes| C3["Try buffered SUSCLK output instead"]
    C3 --> C4{"SUSCLK present?"}
    C4 -->|Yes| D
    C4 -->|No| C5["Replace RTC crystal and its caps, then suspect PCH"]
    C -->|Yes| D{"EC clock running, if external crystal?"}
    D -->|No| D1["EC crystal or its caps, or EC fault"]
    D -->|Yes| E{"Board has left S5, per Stage 5?"}
    E -->|No| E1["Main crystal may be idle: not yet a fault"]
    E -->|Yes| F{"Main PCH crystal ticking?"}
    F -->|No| F1["Main crystal, its caps, or PCH fault"]
    F -->|Yes| G["Clocks OK: go to Stage 8"]
```

---

## 13. Stage 8: BIOS Chip (SPI Flash)

**Difficulty:** 🔴 Advanced

**What this part does.** The **BIOS** is the first program the computer runs. It lives in the **SPI flash**, an 8-pin chip (usually 16–32 MB, marked for example W25Q, MX25L or GD25). Once all rails are good and PLTRST# is released, the PCH and CPU must read it.

- **Never read:** the problem is earlier (reset, PWROK, PCH or CPU).
- **Read, but no boot:** the contents may be corrupt, or the RAM or CPU may be faulty.

**Typical pinout (8-pin SOIC / WSON).** Pin 1 is marked with a dot.

| Pin | Name | Function |
|---|---|---|
| 1 | **CS#** | Chip select: goes low when the chip is being talked to |
| 2 | **DO / IO1** | Data out (MISO) |
| 3 | **WP# / IO2** | Write protect |
| 4 | **GND** | Ground |
| 5 | **DI / IO0** | Data in (MOSI) |
| 6 | **CLK** | Clock |
| 7 | **HOLD# / RESET# / IO3** | Hold |
| 8 | **VCC** | 3.3 V or 1.8 V (check the part number!) |

**What you need.**

- Multimeter.
- Oscilloscope, ideally 2 channels.
- To actually reprogram the chip: an external **SPI programmer** and a known-good BIOS image (beyond the two instruments in this guide).

**Step-by-step.** Charger connected, battery out.

1. **Multimeter on pin 8 (VCC):** 3.3 V or 1.8 V, depending on the chip.
   On many modern Intel boards the flash runs on standby power and is read **soon after RSMRST# is released, even before you press the button** (the Intel ME/CSME reads it first).
2. **Multimeter on WP# (pin 3) and HOLD# (pin 7):** both should be high.
3. **Scope channel 1 on CS# (pin 1)**, **channel 2 on CLK (pin 6)**. **Single** trigger on the falling edge of CS#, fast timebase.
4. Power on (or press the button) and watch for activity:
   - CS# idles **high** with **short low pulses** during reads.
   - CLK shows **bursts** (often 17–50 MHz, sometimes faster).
5. Move one channel to **DO (pin 2)** to check that the flash **answers** with toggling data.

**What the result means.**

| What you see | Meaning |
|---|---|
| **VCC missing** | No supply to the flash. Trace it back and check its regulator. |
| **WP# or HOLD# low** | Check their pull-up resistors and look for a short. |
| **No CS# / CLK activity at all** | The PCH never tries to read. Check reset, RSMRST#, PWROK, PCH power and clocks. |
| **Short burst, then nothing** | The PCH starts but gives up. Often a **corrupt BIOS** (bad descriptor or ME region), or a fault right after the first read. |
| **Repeating bursts in a loop** | The system keeps resetting and retrying. Often **corrupt BIOS, RAM fault or CPU fault**. |
| **Long, continuous activity, then it stops** | BIOS read normally. If there's still no picture, look at RAM, display or the rest of the start-up process (POST). |
| **CLK toggles but DO stays flat** | The flash isn't answering: wrong supply voltage, faulty flash, or WP#/HOLD# held low. |

> Many EC chips share this flash, or have their own. On those boards, the EC reads the flash **right after always-on power comes up**, before the button is pressed. Activity at that moment means the EC is starting.

**Next step.** BIOS read fine but still no picture → check RAM (try a known-good module) and the display path. Corrupt BIOS → reprogram the chip with a known-good image, or take it to a shop with an SPI programmer.

```mermaid
flowchart TD
    A["Stage 8: BIOS chip"] --> B{"Pin 8 VCC correct, 3.3 V or 1.8 V?"}
    B -->|No| B1["Missing flash supply: trace back, check regulator"]
    B -->|Yes| C{"WP and HOLD pins high?"}
    C -->|No| C1["Check pull-ups and shorts on WP and HOLD"]
    C -->|Yes| D["Scope: CH1 on CS, CH2 on CLK, Single trigger on CS falling"]
    D --> E{"Any CS and CLK activity?"}
    E -->|No| E1["PCH not starting: check RSMRST, PWROK, PLTRST, clocks"]
    E -->|Yes| F{"DO answers with data?"}
    F -->|No| F1["Flash not answering: replace or reprogram"]
    F -->|Yes| G{"Activity pattern?"}
    G -->|"Short burst, then stops"| H["Likely corrupt BIOS: reprogram with known-good image"]
    G -->|"Repeating loop"| I["Corrupt BIOS, RAM or CPU fault"]
    G -->|"Long read, then idle"| J["BIOS read OK: check RAM, display, POST"]
```

---

## 14. Common Failure Patterns

Most dead boards fall into a few patterns. Use this table as a shortcut, but **confirm with measurements** before you replace anything.

| Symptom | Likely cause | Where to look |
|---|---|---|
| Charger light **dims or goes out** when connected | **Short on B+ / VIN** | Input MOSFETs, charger IC, TVS diode, capacitors on B+, high-side MOSFETs of regulators |
| Charger voltage fine, **0 V at the board input** | Broken DC jack, blown fuse, broken cable | DC jack, input fuse, cable |
| Voltage at input, **0 V on B+** | Input MOSFETs not switching on | Charger IC (ACDET, REGN), MOSFETs, gate resistors |
| **B+ low and pulsing** (a few volts, on and off) | Overcurrent hiccup on B+ or a rail after it | Find the short ([Stage 3](#8-stage-3-shorts-to-ground)) |
| B+ OK, **no 3V/5V always-on** | Always-on controller dead or not enabled, or a short on those rails | Always-on controller, its enables, diode readings on its rails |
| Always-on rails OK, **nothing when the button is pressed** | EC not running, faulty button or flex, RTC problem | EC power and clock, EC firmware, button line, coin cell |
| Button press: **PWRBTN# pulses, no SLP_S signals** | PCH not ready | RSMRST#, RTC voltage, PCH standby rails, PCH |
| SLP_S3# goes high, **one rail missing** | Regulator fault, missing enable, or shorted rail | That rail's controller, MOSFETs, PGOOD |
| **Fan spins briefly, then shuts down** | A PGOOD missing, or a rail in overcurrent | Each PGOOD, VCORE, memory rails |
| All rails good, **no BIOS chip activity** | Reset/PWROK chain, or PCH/CPU fault | PWROK, PLTRST#, clocks, CPU/PCH |
| BIOS chip read **in a loop** | Corrupt BIOS, RAM or CPU fault | Reflash the BIOS, try known-good RAM |
| **Liquid damage** | Corrosion, shorts and broken traces in random places | Clean with isopropyl alcohol; look around connectors, EC, button flex, keyboard connector |
| **USB-C laptop**, charger stays at 5 V | PD controller not powered, faulty, or bad PD firmware | PD controller supply, CC lines, PD firmware |
| Dead after a **BIOS update** | Corrupt BIOS / EC firmware | Reprogram the SPI flash (needs an external programmer) |
| Dead after the **coin cell died** (some models) | Board won't start without RTC power | Replace the coin cell, clear CMOS |

---

## 15. Typical Voltages and Readings

> ⚠️ **These are typical values for orientation only.** Exact voltages, rail names and diode readings depend on the model, platform generation and board revision. **Always check the schematic and boardview for the specific model** before deciding that a value is wrong. Diode-mode readings assume **red probe on GND, black probe on the rail**, battery and coin cell disconnected.

| Rail / signal | Typical voltage (powered) | Typical diode-mode reading (unpowered) | Notes |
|---|---|---|---|
| Barrel charger | 19–20 V (not connected) | — | Some models 14 V or 15 V; check the label |
| USB-C PD (before negotiation) | 5 V | — | 9 / 15 / 20 V after negotiation; up to 28–48 V with EPR |
| VIN / B+ (on charger) | About charger voltage | 0.3–0.6 V | Lower on battery (11–17 V) |
| Charger IC REGN / VDDP | About 5–6 V | — | Charger IC's internal regulator |
| ACDET (charger IC) | About 2.4–3 V | — | Above threshold when charger valid |
| 3V always-on (+3VALW, +3V_S5) | 3.3 V | 0.3–0.5 V | Present whenever the board has power |
| 5V always-on (+5VALW, +5V_S5) | 5.0 V | 0.3–0.6 V | Present whenever the board has power |
| RTC (VCCRTC) | About 3.0 V | 0.4–0.7 V | From coin cell or 3V always-on |
| EC supply | 3.3 V | — | All VCC pins of the EC |
| Power button line (idle) | 3.3 V | — | 0 V while pressed |
| RSMRST#, PWROK, PLTRST# (released) | 3.3 V or 1.8 V / 1.05 V | — | Logic level depends on platform |
| DDR4 VDDQ | 1.2 V | 0.2–0.5 V | DDR3L 1.35 V; DDR3 1.5 V; DDR5 1.1 V |
| DDR VTT | Half of VDDQ | 0.2–0.5 V | 0.6 V for DDR4 |
| VCCIO / 1.05 V | 0.95–1.05 V | 0.2–0.5 V | Name varies: VCCIO, VCC1P05, VCCPRIM |
| 1.8 V | 1.8 V | 0.3–0.6 V | |
| VCORE (CPU) | 0 V in S5; 0.6–1.5 V running | **Very low: about 0.005–0.05 V** | Normal to be very low; only compare with a reference |
| VCCGT (built-in graphics) | 0 V idle; 0.6–1.3 V running | Very low | May be 0 V until graphics are used |
| SPI flash VCC | 3.3 V or 1.8 V | — | Check the flash part number |
| 32.768 kHz crystal | — (scope) | — | Sine wave, a few hundred mV to about 1 V p-p |
| PCH main crystal | — (scope) | — | 24, 25, 38.4 or 48 MHz depending on platform |
| Buck switching node | Rectangular, 0 V to B+ | — | Typically 200 kHz – 1 MHz |
| Rail ripple | Tens of mV p-p | — | AC coupling, 20 MHz bandwidth limit |

---

## 16. Glossary

| Term | Meaning |
|---|---|
| **ACDET** | Adapter Detect. Charger IC pin that senses the charger voltage through a resistor divider. |
| **ACOK / ACIN** | Signal from the charger IC to the EC meaning "a valid charger is connected". |
| **Active-low** | A signal that is "on" at 0 V. Written with `#`, `_N` or `_L` (for example `PWRBTN#`). |
| **ALW (always-on)** | Rails that are live whenever the board has power, even when "off" (S5). Also called standby, S5, PCU or SUS rails. |
| **B+ / VIN** | The main input rail, fed from the charger or battery. Every other rail is made from it. |
| **BIOS** | The first program a computer runs at power-on. Stored in the SPI flash. |
| **Boardview** | A file that shows where each part sits on a specific board, with net names and often reference readings. |
| **Buck converter** | A switching regulator that steps a higher voltage down to a lower one, using MOSFETs and an inductor. |
| **Capacitor** | A part that stores a little charge and smooths voltage. Often fails short. |
| **Charger IC** | Chip that checks the charger, charges the battery and controls the input MOSFETs. |
| **CMOS** | Battery-backed memory that holds BIOS settings and the clock. |
| **Continuity mode** | Multimeter mode that beeps below a low resistance. |
| **Current** | How much electricity flows, in amps (A). The "flow" in the water comparison. |
| **Diode mode** | Multimeter mode that shows the voltage needed to push a small fixed current. Used to check rails for shorts. |
| **Duty cycle** | Fraction of each switching cycle that the high-side MOSFET is on. Sets a buck converter's output voltage. |
| **EC / KBC** | Embedded Controller / Keyboard Controller. Small always-on chip that handles the power button, battery, fan, keyboard and the power-on sequence. |
| **Enable (EN)** | A signal that tells a regulator or chip to turn on. |
| **EPR** | Extended Power Range (USB PD 3.1). Allows 28, 36 and 48 V. |
| **ESD** | Electrostatic discharge. A static spark that can damage chips invisibly. |
| **Ground (GND)** | The 0 V reference everything is measured from, and the return path for current. |
| **Hiccup mode** | Protection mode where a regulator keeps restarting and shutting down because of overcurrent. |
| **IC** | Integrated circuit: a chip. |
| **Inductor** | A coil that stores energy in a magnetic field. Part of every buck converter. |
| **LDO** | Low-dropout linear regulator. Simple and quiet, but wastes power as heat. |
| **LX / PHASE / SW** | The switching node of a buck converter, where the MOSFETs and inductor meet. |
| **MOSFET** | A transistor used as an electrically controlled switch. |
| **Open circuit** | A break in a path, so no current flows. A blown fuse is one. |
| **PCH** | Platform Controller Hub. Intel's chipset. Handles power states, input/output and the SPI flash. On many modern CPUs it's inside the CPU package. |
| **PD (USB Power Delivery)** | USB-C protocol in which the charger and the device agree on voltage and current. |
| **PGOOD / PG** | Power Good. A regulator output that goes high when its rail is ready. |
| **PLTRST#** | Platform Reset. Released by the PCH as the last step before the CPU starts running. |
| **PWM** | Pulse Width Modulation. How buck converters control their output. |
| **PWRBTN#** | Power-button signal from the EC to the PCH. |
| **PWROK** | Power OK signals (PCH_PWROK, SYS_PWROK) telling the PCH/CPU that all needed rails are stable. |
| **Rail** | A supply line held at a fixed voltage that feeds many parts. |
| **Regulator** | A circuit that turns one voltage into another, steady one. |
| **Resistance** | How much a path resists current, in ohms (Ω). The "narrow pipe" in the water comparison. |
| **Ripple** | The small leftover wobble on a DC rail from a switching regulator. |
| **RSMRST#** | Resume Reset. Released when the standby rails are stable, which lets the PCH start its standby logic. |
| **RTC** | Real-Time Clock. Runs from the coin cell with a 32.768 kHz crystal. |
| **S0 / S3 / S4 / S5** | Power states: S0 on, S3 sleep (RAM kept powered), S4 hibernate, S5 soft-off. |
| **Schematic** | The circuit diagram of the board, with the names of every rail, signal and part. |
| **Short circuit** | An unwanted, near-zero-resistance path, usually to ground. Draws huge current and makes protection shut the board off. |
| **Signal** | A wire that carries a message as a high or low voltage. |
| **SLP_S3# / SLP_S4# / SLP_S5#** | Sleep-state signals from the PCH. When they go high, the system moves towards S0. |
| **SPI flash** | 8-pin memory chip that holds the BIOS (and often ME and EC firmware). |
| **SUSCLK** | 32.768 kHz clock output from the PCH. A buffered way to check the RTC clock. |
| **TVS diode** | Transient Voltage Suppressor. Protects the input against spikes; often fails short. |
| **VCCIO / VCC1P05** | Input/output supply for the CPU and PCH, usually about 1.05 V. |
| **VCORE** | CPU core supply, adjusted constantly by the CPU through VID/SVID. |
| **VDDQ** | Memory (DDR) input/output supply. |
| **Voltage** | Electrical pressure, in volts (V). The "pressure" in the water comparison. |
| **VR_ON** | Enable signal for the CPU core regulator. |
| **VTT** | Memory termination voltage, half of VDDQ. |

---

## 17. Final Notes

- **Work in order.** The most common mistake is measuring the CPU before checking whether the board has standby power.
- **Write down every measurement.** A notebook with rail names, readings and observations saves you repeating work, and makes it much easier to ask for help.
- **Compare against references.** A known-good board, the boardview's values, or similar rails on the same board are often more useful than absolute numbers.
- **Find the root cause.** A blown fuse or a burnt MOSFET is often a *symptom*. Replace it without finding the short behind it, and it fails again.
- **Know when to stop.** See [Start Here](#start-here). Recognizing a fault that needs a BGA rework station or an SPI programmer is part of a good diagnosis.
