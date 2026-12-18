# Dead Laptop Troubleshooting Guide

A step-by-step guide to diagnosing a laptop motherboard that is **completely dead**: no power LED, no charging LED, no fan, no display, and no reaction at all when you press the power button.

You only need two instruments:

- a **digital multimeter (DMM)**
- an **oscilloscope**

The guide is built around a simple idea. **Power flows through a laptop in a fixed order, so you follow it in that same order.** Each stage depends on the one before it. If you measure in order, the first stage that fails shows you where the fault is, and you don't waste time on rails that are dead only because something upstream is missing.

The decision logic is written as [Mermaid](https://mermaid.js.org/) flowcharts, which GitHub renders directly. The text around each flowchart explains *why* each measurement matters. That way you learn the method, not only the steps.

> **Important:** Every voltage, resistance and frequency in this guide is a **typical** value. Laptop designs differ a lot between manufacturers, generations and even board revisions. Always check the **schematic and boardview for your specific board** before you decide that a part is faulty.

---

## Table of Contents

1. [Safety First](#1-safety-first)
2. [Tool Basics](#2-tool-basics)
   - [2.1 Digital Multimeter](#21-digital-multimeter)
   - [2.2 Oscilloscope](#22-oscilloscope)
3. [How a Laptop Powers On (The Big Picture)](#3-how-a-laptop-powers-on-the-big-picture)
4. [Overview Flowchart](#4-overview-flowchart)
5. [Stage 1 – External Checks: Adapter, Cable, DC Jack](#5-stage-1--external-checks-adapter-cable-dc-jack)
6. [Stage 2 – Input Stage: Fuse, MOSFETs, Charger IC, Battery](#6-stage-2--input-stage-fuse-mosfets-charger-ic-battery)
7. [Stage 3 – Checking for Shorts to Ground](#7-stage-3--checking-for-shorts-to-ground)
8. [Stage 4 – Always-On Rails, EC and RTC](#8-stage-4--always-on-rails-ec-and-rtc)
9. [Stage 5 – Power Sequencing](#9-stage-5--power-sequencing)
10. [Stage 6 – Main Rails and Buck Converters](#10-stage-6--main-rails-and-buck-converters)
11. [Stage 7 – Clocks and Crystals](#11-stage-7--clocks-and-crystals)
12. [Stage 8 – BIOS / SPI Flash Activity](#12-stage-8--bios--spi-flash-activity)
13. [Common Failure Patterns](#13-common-failure-patterns)
14. [Typical Voltages and Readings](#14-typical-voltages-and-readings)
15. [Glossary](#15-glossary)
16. [Final Notes](#16-final-notes)

---

## 1. Safety First

Laptop boards run at low voltage, but you can still hurt yourself or the board. Read this section before you probe anything.

### 1.1 Electrostatic Discharge (ESD)

Modern chips (EC, PCH, CPU, SPI flash) can be damaged by a static discharge too small for you to feel. ESD damage is often *latent*: the part works today and fails next week.

- Work on an **ESD mat** and wear a **grounded wrist strap** (it has a built-in 1 MΩ resistor, so don't bypass it).
- Store boards in **anti-static bags**, not on carpet or plastic.
- Touch the board by its edges. Don't touch component leads or connector pins.
- Avoid wool and synthetic clothing, and very dry air.

### 1.2 Disconnect the Battery

The battery stays connected all the time and can deliver **tens of amps** into a short. A slipped probe on a board powered by the battery can vaporize a trace or kill a chip in a millisecond.

- **Disconnect the main battery connector before you do anything else.** Don't just remove a removable pack and assume the board is safe: some boards have a second internal battery.
- Also **unplug the RTC/CMOS coin cell** when you do resistance or diode-mode measurements. A live coin cell gives false readings.
- Do diagnostics on the **adapter only** (ideally a known-good one). The adapter has built-in current limiting and shuts down on a hard short. The battery does not.
- A **swollen, punctured or hot lithium battery** is a fire hazard. Remove it carefully, put it in a fireproof container, and don't charge it again.

### 1.3 Discharge the Capacitors

The input rail (VIN / B+) has bulk capacitors that can hold charge for seconds or minutes after you unplug.

- After you unplug the adapter and battery, **hold the power button for 15–30 seconds**. This lets the board drain the rails through its own circuits.
- Before any resistance or diode-mode reading, **measure DC voltage first** and confirm the rail is at 0 V. A charged capacitor ruins resistance readings and can damage some meters.
- If a capacitor still holds charge, discharge it through a resistor (for example 1 kΩ, 1 W). **Never use a screwdriver.**

### 1.4 Oscilloscope Grounding: the Probe Ground Clip Hazard

This is the safety rule people know least, and breaking it destroys equipment.

On a normal **mains-powered bench oscilloscope**, the **ground clip of every probe is connected to mains earth** through the scope's power cord. That has three consequences:

- **The ground clip may only go to a point that is already at earth potential**, or to a point that is floating relative to earth. In practice, on a laptop board that means **board ground (GND)**.
- If you clip the ground lead to a point that is **not** ground (for example a rail or a MOSFET drain), you short that point to earth through the probe. You get sparks, a burnt ground lead, and possibly a dead board or scope channel.
- **All channels share the same ground.** On a 2- or 4-channel scope, every ground clip must go to the same node: board GND.

Other rules:

- **Never measure the mains (primary) side of a power adapter** with a ground-referenced scope. Use a differential probe or an isolated scope.
- **Never "float" the scope** by removing the earth pin or using a cheater plug. That puts the scope chassis at whatever voltage you are probing.
- Most laptop adapters are double-insulated, or tie DC-out ground to earth. Either way, as long as the probe ground only touches **board GND**, you are safe.
- Use the **short ground spring** on the probe tip for clean measurements, and fit it carefully so it can't slip onto a nearby pad.

```mermaid
flowchart TD
    A["Before powering or probing the board"] --> B["Wear grounded wrist strap, work on ESD mat"]
    B --> C["Disconnect main battery and RTC coin cell"]
    C --> D["Hold power button 15-30 s to drain rails"]
    D --> E{"DC voltage on VIN / B+ near 0 V?"}
    E -->|Yes| F["Safe for resistance and diode-mode checks"]
    E -->|No| G["Discharge bulk caps through a resistor"]
    G --> E
    F --> H{"Using the oscilloscope?"}
    H -->|Yes| I["Ground clip on board GND only, never on a rail"]
    H -->|No| J["Proceed with multimeter checks"]
    I --> K["Power from adapter only, never battery, during live probing"]
    J --> K
```

---

## 2. Tool Basics

### 2.1 Digital Multimeter

You will use four modes most of the time. Knowing what each one *actually measures* helps you read the results correctly.

| Mode | Symbol | What it does | Used for |
|---|---|---|---|
| **DC voltage** | V⎓ | Measures potential difference with very high input impedance (about 10 MΩ), so it barely loads the circuit. | Live rail voltages, enable and power-good signals, adapter output. |
| **Continuity** | 🔊 / ))) | Pushes a small current and beeps below a threshold (often 20–50 Ω). | Fuses, cables, traces, the DC jack. **Not** for shorts on rails: a rail at 30 Ω can beep and still be healthy. |
| **Diode mode** | ▷\| | Pushes a constant small current (about 1 mA) and shows the **voltage drop** in volts. Usually goes up to about 2–3 V, then shows "OL". | The best way to check rails for shorts. Also MOSFET body diodes and protection diodes. |
| **Resistance** | Ω | Pushes a small test current and calculates the resistance. | Rail-to-ground resistance, pull-up resistors, divider values. |

**Practical tips:**

- **Black probe in COM, red probe in VΩ.** Check that you haven't left the red lead in the 10 A jack from a current measurement. If you have, your next voltage measurement is a dead short.
- **Measure rails relative to ground.** Put the black probe on a solid ground point, such as a screw hole, a shield or a large GND pad.
- **Diode-mode convention for rails:** this guide uses **red probe on GND and black probe on the rail**. This forward-biases the protection and substrate diodes inside the ICs on that rail, which gives a stable, comparable reading. Many repair communities use this convention. Some use the opposite. Pick one and use it every time, especially when you compare against a reference.
- **Resistance readings on rails drift** while capacitors charge from the meter's test current. Wait for the reading to settle, or rely on diode mode.
- Measure **with power off** for Ω, diode and continuity. Measure **with power on** for DC volts.

### 2.2 Oscilloscope

A multimeter shows an *average*. A scope shows *what happens over time*. That is the only way to know whether a buck converter is switching, a crystal is oscillating, or the SPI flash is being read.

**Basic setup for laptop work:**

| Setting | Recommended | Why |
|---|---|---|
| **Probe attenuation** | **10x** (switch on probe) **and** set the scope channel to 10x | 10x has a much higher input impedance (about 10 MΩ ∥ 10–15 pF, compared with about 1 MΩ ∥ 100+ pF at 1x) and much more bandwidth. If the probe and channel settings don't match, every reading is off by 10 times. |
| **Probe compensation** | Adjust once on the scope's calibration output | A badly compensated probe distorts square edges (overshoot or rounded corners). |
| **Coupling: DC** | For rail levels, logic signals, switching nodes | Shows the true voltage including the DC level. |
| **Coupling: AC** | For ripple on a DC rail | Removes the DC level so you can zoom in on millivolts of ripple. |
| **Bandwidth limit** | 20 MHz on for ripple measurements | Cuts high-frequency noise picked up by the probe so you see real ripple. |
| **Timebase** | About 1–2 µs/div for buck converters (200 kHz–1 MHz); about 10–20 µs/div for 32.768 kHz; about 20–50 ns/div for 24–38.4 MHz crystals | Aim for 2–5 cycles across the screen. |
| **Trigger** | Edge, rising, level at about 50 % of the expected amplitude. Use **Normal** or **Single** mode for bursts | **Auto** mode keeps the trace moving even without a trigger, so a flat line in Auto does *not* mean there is no signal at all. For one-off events (SPI bursts, power-on sequencing) use **Single**. |
| **Ground connection** | Short ground spring to a nearby GND pad | A long ground lead forms an antenna and adds ringing and noise. |

> **Rule of thumb:** If you're not sure what a signal should look like, look at the **same signal on a known-good board**, or at a similar circuit elsewhere on the same board (for example another buck converter).

---

## 3. How a Laptop Powers On (The Big Picture)

Before you troubleshoot, you need a mental model of the power-on sequence. Names and details vary between vendors, but the structure is almost always the same:

1. **Adapter → DC jack → input protection.** The adapter supplies 19–20 V (barrel jack), or 5 V that is later negotiated up to 15/20 V (USB-C PD).
2. **Charger IC → input MOSFETs → VIN / B+.** The charger IC detects a valid adapter (ACDET/ACOK) and turns on the input MOSFETs. B+ (the main system input rail) comes up at roughly adapter voltage, or at battery voltage when running on battery.
3. **Always-on rails (3V/5V ALW).** A dual buck controller or an LDO creates the standby rails from B+. These exist whenever the board has power, even when the laptop is "off".
4. **Embedded Controller (EC/KBC).** The EC runs on 3.3 V ALW. It boots its firmware, watches the power button, and controls the rest of the sequence. It also signals to the chipset that the standby power is good (**RSMRST#** on Intel, similar on AMD).
5. **The power button is pressed.** The EC sees the button and sends **PWRBTN#** to the PCH/chipset.
6. **The PCH releases the sleep signals** **SLP_S5#**, **SLP_S4#**, **SLP_S3#** in order (S5 → S4 → S3 → S0).
7. **The EC enables rails in stages:** suspend/memory rails (DDR VDDQ, VTT), then system rails (1.8 V, VCCIO, and so on), then the CPU core regulator (**VR_ON**).
8. **Each regulator reports PGOOD.** The power-good signals are combined into **PCH_PWROK / SYS_PWROK**. Then **PLTRST#** is released and the CPU starts fetching BIOS code from the **SPI flash**.

**Why this order matters:** each step is a precondition for the next. A missing VCORE is almost never a VCORE problem if 3V ALW is missing. Always find the **first missing step**.

> **Note on signal names:** A `#` or `_N` suffix (for example `PWRBTN#`) means the signal is **active-low**: it does its job when pulled to 0 V. The Mermaid diagrams below write these names without the `#` to keep the syntax safe, so `PWRBTN` in a diagram means `PWRBTN#`.

---

## 4. Overview Flowchart

This is the whole process at a glance. Each box links to a detailed stage further down.

```mermaid
flowchart TD
    START(["Laptop completely dead"]) --> SAFE["Safety prep: battery out, ESD, discharge"]
    SAFE --> S1{"Stage 1: Adapter and cable OK?"}
    S1 -->|No| F1["Replace adapter, cable or DC jack"]
    S1 -->|Yes| S2{"Stage 2: Voltage on VIN / B+?"}
    S2 -->|No| S2X["Fault in fuse, input MOSFETs or charger IC"]
    S2 -->|"Low or adapter shuts down"| S3["Stage 3: Find short to ground"]
    S2 -->|Yes| S4{"Stage 4: 3V and 5V ALW present?"}
    S3 --> S2
    S4 -->|No| S4X["Check ALW regulator, enables, shorts on ALW rails"]
    S4 -->|Yes| S4B{"EC powered and RTC OK?"}
    S4B -->|No| S4Y["EC power, EC crystal, RTC battery, EC firmware"]
    S4B -->|Yes| S5{"Stage 5: Power sequencing progresses?"}
    S5 -->|No| S5X["Find first missing signal: button, PWRBTN, SLP_S, enables"]
    S5 -->|Yes| S6{"Stage 6: All main rails present and switching?"}
    S6 -->|No| S6X["Faulty regulator, missing enable or shorted rail"]
    S6 -->|Yes| S7{"Stage 7: Clocks running?"}
    S7 -->|No| S7X["Crystal, load caps or IC not powered"]
    S7 -->|Yes| S8{"Stage 8: SPI flash activity?"}
    S8 -->|No| S8X["Reset or PWROK missing, PCH or CPU fault"]
    S8 -->|"Yes, but no boot"| S8Y["Corrupt BIOS, RAM or CPU issue"]
```

---

## 5. Stage 1 – External Checks: Adapter, Cable, DC Jack

**Why start here?** It's the cheapest and fastest check, and a surprising number of "dead" laptops just have a bad adapter or a broken jack. Never open a board before you have ruled out what's outside it.

### 5.1 Barrel-Jack Adapters

- Set the DMM to **DC voltage**. Measure **between the center pin and the outer sleeve** of the adapter plug (with the adapter plugged into the wall and *not* connected to the laptop).
- Typical result: within about ±5 % of the label (for example 18.5–20.5 V for a 19.5 V adapter).
- **0 V or a very low, pulsing voltage** usually means the adapter is in protection (hiccup) mode or is dead.
- Many adapters have a **third (ID) pin**. Dell uses a center ID pin, and some HP and Lenovo models use a similar design. The ID pin tells the laptop the adapter's wattage. If the ID pin is broken, the laptop may refuse to charge or may throttle, but it **usually still powers on**. A totally dead board is rarely caused by the ID line alone.
- **Wiggle the cable** while you measure, especially at the plug and at the strain relief. An intermittent break shows up as a flickering reading.

### 5.2 USB-C Power Delivery

USB-C adapters behave differently, and this confuses many people:

- A USB-C PD charger **only outputs 5 V until the laptop negotiates a higher voltage** (9, 15 or 20 V, or 28 V and above with EPR). The negotiation happens over the **CC lines**.
- So a 5 V reading on a USB-C charger **does not mean the charger is faulty**. It's the default state.
- If the laptop is dead, its **PD controller** may not be negotiating. The bus then stays at 5 V. That points to the laptop side (PD controller, its power supply, or its firmware), not the charger.
- With only a DMM and a scope, the easiest way to test a USB-C charger is to try it on **another device that negotiates PD** (a phone, another laptop). An inline USB-C power meter is cheap and very useful if you can get one.

### 5.3 DC Jack and Cable

- With the adapter **disconnected** and the battery out, check **continuity** from the jack's center pin to its pad on the board (or to the board-side connector if the jack sits on a cable harness).
- Check the jack's ground sleeve to board GND.
- Look for **cracked solder joints** at the jack. They are very common because the jack is under mechanical stress.

```mermaid
flowchart TD
    A["Stage 1: External checks"] --> B{"Barrel or USB-C adapter?"}
    B -->|Barrel| C["Measure center pin to sleeve, unloaded"]
    C --> D{"Voltage matches label within about 5 percent?"}
    D -->|No| E["Faulty adapter or cable: replace"]
    D -->|Yes| F["Wiggle test on cable and plug"]
    F --> G{"Reading stable?"}
    G -->|No| E
    G -->|Yes| J["Check DC jack continuity to board"]
    B -->|"USB-C"| H["Expect 5 V only until PD negotiation"]
    H --> I{"Charger negotiates on another device?"}
    I -->|No| E
    I -->|Yes| J2["Charger OK, suspect laptop PD controller side"]
    J2 --> K["Go to Stage 2"]
    J --> L{"Jack center and ground pins continuous?"}
    L -->|No| M["Replace DC jack or harness, reflow joints"]
    L -->|Yes| K
```

---

## 6. Stage 2 – Input Stage: Fuse, MOSFETs, Charger IC, Battery

**Why this stage?** Everything on the board runs from **VIN/B+**. If the adapter voltage doesn't reach B+, nothing else can work. The input stage is also the part that is exposed to adapter faults, voltage spikes and liquid, so it fails often.

### 6.1 What the Input Stage Looks Like

A typical barrel-jack laptop:

```
DC jack → input fuse → (TVS / protection) → input MOSFETs (back-to-back) → current-sense resistor → B+ / VIN
                                    ↑
                            Charger IC (ACDET, gate drive)
```

- **Input fuse:** a small SMD fuse (often marked "F" or "PF" on the boardview). It should measure near **0 Ω** in continuity mode.
- **TVS diode:** protects against spikes. A **shorted TVS** pulls the input to ground and the adapter shuts down.
- **Input MOSFETs:** usually two P- or N-channel MOSFETs back to back (so that their body diodes block in both directions). The **charger IC** drives their gates. They decide whether adapter power reaches B+.
- **Charger IC** (for example the TI BQ24xxx family, Intersil/Renesas ISL95xx, or Richtek RT9xxx): detects a valid adapter through a resistor divider on the **ACDET** pin. When the adapter is valid it asserts **ACOK/ACIN** to the EC and turns on the MOSFETs.
- On **USB-C** laptops, a **PD controller** (for example TI TPS65xxx or Cypress/Infineon CCGx) sits in front of this. It negotiates the voltage and switches its own power path.

### 6.2 What to Measure

With the adapter connected (battery still disconnected):

1. **Voltage at the input side of the fuse.** It should equal the adapter voltage. If it doesn't, go back to the jack.
2. **Voltage on the output side of the fuse.** If the input side is OK but the output side reads 0 V, the fuse is **open**. Check *why* before replacing it, because a fuse usually blows due to a short further downstream.
3. **ACDET pin on the charger IC.** Typically about 1–3 V (check the datasheet for the threshold, often around 2.4 V). If it's 0 V, check the divider resistors.
4. **Charger IC supply (VCC/VDD) and its internal regulator output (REGN/VDDP, often about 5–6 V).** If REGN is missing while VCC is present, the charger IC is likely faulty.
5. **MOSFET gates.** Compare the gate voltage with the source voltage. A gate that doesn't change means the charger IC isn't driving it, or the MOSFET is damaged.
6. **B+ / VIN.** It should be close to the adapter voltage (minus a small drop).

### 6.3 The Battery

- The main battery is **not needed** to diagnose a dead board, and you should leave it disconnected at first (see Safety).
- Once the board is known to power up on the adapter, test the battery separately. Many boards **won't start from adapter if a deeply discharged or faulty battery is connected**: the charger tries to recover it and holds the system off.
- Some models (certain business laptops in particular) **won't power on from adapter alone without a battery**, by design or because of a firmware setting. Check model-specific notes.

```mermaid
flowchart TD
    A["Stage 2: Adapter on, battery disconnected"] --> B{"Adapter voltage at fuse input?"}
    B -->|No| B1["Back to Stage 1: jack or harness"]
    B -->|Yes| C{"Adapter voltage at fuse output?"}
    C -->|No| C1["Fuse open: check for downstream short before replacing"]
    C1 --> SHORT["Go to Stage 3"]
    C -->|Yes| D{"Adapter voltage stays stable when connected?"}
    D -->|"No, drops or pulses"| SHORT
    D -->|Yes| E{"ACDET at charger IC above threshold?"}
    E -->|No| E1["Check ACDET divider resistors"]
    E -->|Yes| F{"Charger IC REGN / VDDP present?"}
    F -->|No| F1["Charger IC faulty or not powered"]
    F -->|Yes| G{"MOSFET gates driven?"}
    G -->|No| G1["Charger IC fault or ACOK path issue"]
    G -->|Yes| H{"B+ close to adapter voltage?"}
    H -->|No| H1["Input MOSFET open: replace"]
    H -->|Yes| I["Input stage OK: go to Stage 4"]
```

---

## 7. Stage 3 – Checking for Shorts to Ground

**Why this stage?** A short on a rail is the most common cause of a "dead" board. A failed ceramic capacitor, MOSFET or IC on a rail can pull it to ground. The regulator (or the adapter) sees overcurrent and shuts down. To protect itself, the board looks dead.

The typical sign is: **the adapter LED dims or goes out when you plug into the laptop**, or **the voltage at B+ is much lower than the adapter voltage** (for example 2–5 V, or a pulsing hiccup).

### 7.1 Measuring Rail-to-Ground

**Board unpowered, battery and coin cell disconnected, capacitors discharged.**

1. Use **diode mode**, red probe on GND and black probe on the rail (the convention from [Tool Basics](#21-digital-multimeter)).
2. Measure at a **capacitor** or **inductor** on the rail (easy to reach, large pads).
3. Compare with:
   - the **boardview's diode/resistance values** (many boardviews include them),
   - a **known-good board** of the same model,
   - **similar rails** on the same board.

**How to read the result:**

| Reading (diode mode) | Interpretation |
|---|---|
| **0.000 – 0.010 V** | Hard short. Exception: **VCORE / VCCGT**, which are naturally very low (see below). |
| **0.010 – 0.100 V** | Suspicious. Could be a partial short, or normal for a very high-current rail. Compare with a reference. |
| **0.300 – 0.800 V** | Normal range for most rails. |
| **OL / open** | Normal on some isolated rails, but can also mean an open trace or missing component. |

- **CPU core rails (VCORE, VCCGT, VCCSA)** often read **very low** (a few mV in diode mode, or only a few ohms) on a healthy board, because the CPU is a large, low-impedance load. **Don't call a CPU rail shorted without a reference value.**
- A short on **B+** is often caused by a **shorted ceramic capacitor**, a **shorted MOSFET** (a high-side switch in a buck converter), the **charger IC**, or the **TVS diode**.

### 7.2 Finding the Shorted Component

Once you know *which* rail is shorted, you need to find *which part* on that rail is shorted. A rail can have dozens of capacitors.

**Method 1 – Voltage injection (needs a current-limited bench power supply as an extra tool):**

- Set the supply to the rail's **normal voltage or lower** (never above), with a **current limit** of about 1–3 A to start.
- Connect it to the shorted rail (and ground to GND).
- The shorted component dissipates all the power and **warms up**. Find it by:
  - **touch** (careful),
  - **isopropyl alcohol** (it evaporates fastest on the hot spot),
  - **freeze spray** (the frost melts first on the hot part),
  - a **thermal camera**, if you have one.
- Remember: injecting into **VCORE or a CPU rail** above about 1 V can damage the CPU. Stay below the rail's normal voltage.

**Method 2 – Measuring along the trace (DMM only):**

- On a short, the current path's copper resistance is a few milliohms. With a sensitive DMM, measure **millivolt drops** along the rail while a small current flows. The reading is lowest closest to the short.
- Without an injection source, this is hard to do well with a DMM, but comparing resistance readings at different capacitors on the rail can sometimes point in the right direction.

**Method 3 – Isolation:**

- Lift components one at a time (start with large caps, MOSFETs, and parts near liquid damage) and measure again after each one.
- Slower, but it works without extra equipment.

```mermaid
flowchart TD
    A["Stage 3: Suspected short"] --> B["Power off, battery and coin cell out, caps discharged"]
    B --> C["Diode mode: red on GND, black on rail"]
    C --> D{"Reading near 0.000 V?"}
    D -->|No| E{"Matches reference value?"}
    E -->|Yes| F["Rail OK: return to previous stage"]
    E -->|No| G["Partial short or leak: compare with known-good board"]
    D -->|Yes| H{"CPU core or GPU core rail?"}
    H -->|Yes| I{"Matches very low reference value?"}
    I -->|Yes| F
    I -->|No| J["Likely shorted CPU, GPU or MOSFET"]
    H -->|No| K["Confirmed short: find component"]
    G --> K
    J --> K
    K --> L{"Bench supply available?"}
    L -->|Yes| M["Inject at or below rail voltage, current limited"]
    M --> N["Locate hot spot: touch, alcohol, freeze spray, thermal cam"]
    L -->|No| O["Isolate: lift caps and MOSFETs one at a time"]
    N --> P["Replace the hot component and measure again"]
    O --> P
```

---

## 8. Stage 4 – Always-On Rails, EC and RTC

**Why this stage?** The always-on (ALW / standby / S5) rails power the parts that must run even when the laptop is "off": the **EC**, the power button logic and the RTC. If they're missing, pressing the power button can't do anything.

### 8.1 3V and 5V Always-On Rails

- Usually produced by a **dual buck controller** (for example TI TPS51225, Richtek RT8223, or similar) or, on some designs, an LDO for the 3.3 V EC supply.
- Typical names: **+3VALW, +5VALW, +3V_S5, +5V_S5, 3VPCU, 5VPCU, VCC3_SUS**.
- The controller usually has an **enable pin** (EN, EN1/EN2, or a single enable) that is either tied to B+ through a resistor or driven by the EC or a small LDO.

**What to measure (adapter in, battery out):**

1. **Controller VIN** = B+.
2. **Controller internal LDO output (VREG3/VREG5)**, typically 3.3 V and 5 V. This is usually the first thing that comes up.
3. **Enable pins:** must be high.
4. **Outputs:** 3.3 V and 5 V at the output inductors.
5. With the scope: **switching node (LX/PHASE) waveform** at the inductor. See [Stage 6](#10-stage-6--main-rails-and-buck-converters) for how to read it.

### 8.2 EC / KBC Power

- The EC has an **always-on 3.3 V supply** (often on several pins: VCC, VSTBY, AVCC). Check all of them.
- **EC reset (VCC_RST / ECRST#)** must be released (high).
- The EC needs a working **clock**: either an external 32.768 kHz crystal or an internal oscillator. See [Stage 7](#11-stage-7--clocks-and-crystals).
- The EC often loads its firmware **from the shared SPI flash** or from an internal flash. Corrupted EC firmware gives a totally dead board even when all ALW rails are fine.

### 8.3 RTC / CMOS Battery

- The coin cell (CR2032 or a rechargeable ML type) powers the **RTC** inside the PCH and keeps settings.
- Measure **RTC voltage (VCCRTC)** at the PCH side: typically about **3.0 V** with the coin cell, or about 3.0–3.3 V from the board when it's powered.
- **RTCRST# and SRTCRST#** must be high (they're RC-delayed after RTC power).
- A **dead coin cell or missing RTC power** can make some boards completely unresponsive. On Intel systems, a missing RTC can prevent the PCH from ever starting.
- **Clearing CMOS** (unplugging the coin cell for a few minutes, or shorting the CMOS jumper) is a cheap test when the board looks fine but won't start.

```mermaid
flowchart TD
    A["Stage 4: B+ present"] --> B{"Controller VIN equals B+?"}
    B -->|No| B1["Open path from B+: check resistor or trace"]
    B -->|Yes| C{"VREG3 and VREG5 internal LDOs present?"}
    C -->|No| C1["ALW controller faulty"]
    C -->|Yes| D{"Enable pins high?"}
    D -->|No| D1["Check enable source: pull-up, EC or LDO"]
    D -->|Yes| E{"3V and 5V ALW at output?"}
    E -->|No| E1{"Rail shorted to GND?"}
    E1 -->|Yes| E2["Go to Stage 3"]
    E1 -->|No| E3["Controller or its MOSFETs faulty"]
    E -->|Yes| F{"EC 3.3 V supply pins all present?"}
    F -->|No| F1["Trace, ferrite or LDO feeding EC"]
    F -->|Yes| G{"EC reset released?"}
    G -->|No| G1["Check reset circuit and RSMRST logic"]
    G -->|Yes| H{"RTC voltage about 3 V and RTCRST high?"}
    H -->|No| H1["Replace coin cell, check RTC diode and RC delay"]
    H -->|Yes| I["Always-on domain OK: go to Stage 5"]
```

---

## 9. Stage 5 – Power Sequencing

**Why this stage?** If B+ and the ALW rails are present but the laptop still doesn't react to the power button, the problem is usually in the **chain of signals** between the button and the main rails. Each signal in the chain is a simple logic level, which you can check with the DMM, or better, capture with the scope while you press the button.

### 9.1 The Signal Chain

Signal names vary between vendors. The sequence below is typical for **Intel** platforms. AMD is similar, with different names (for example **S0A3_GPIO, RSMRST_L, SLP_S3_L, SLP_S5_L**).

| Step | Signal | Typical level | Comes from → goes to |
|---|---|---|---|
| 1 | **ACOK / ACIN** | High when adapter valid | Charger IC → EC |
| 2 | **RSMRST#** | High when ALW rails are good | EC (or logic) → PCH |
| 3 | **NBSWON# / PWRSW#** | Pulled high (3.3 V); goes **low while button pressed** | Power button → EC |
| 4 | **PWRBTN#** | High; **low pulse** when the EC passes the press on | EC → PCH |
| 5 | **SLP_S5#** | Low in S5; **goes high** to leave S5 | PCH → EC / regulators |
| 6 | **SLP_S4#** | Goes high | PCH → EC / memory rail enables |
| 7 | **SLP_S3#** | Goes high | PCH → EC / system rail enables |
| 8 | **Enables (SUSP#, SYSON, MAINON, VR_ON…)** | Go high | EC → regulators |
| 9 | **PGOOD signals** | Go high when each rail is in range | Regulators → EC / PCH |
| 10 | **PCH_PWROK, SYS_PWROK, PM_DRAM_PWRGD** | Go high | EC → PCH |
| 11 | **PLTRST#** | Goes high (reset released) | PCH → CPU and devices |

### 9.2 How to Check It

- **Find the first signal in the chain that doesn't change state.** The fault is either in the part that should produce it, or a missing input to that part.
- With the DMM: measure each signal **before and after** pressing the button.
- With the scope: put one channel on **PWRBTN#** and trigger in **Single** mode on the falling edge. Use a second channel to watch **SLP_S3#** or an enable signal. You'll see the actual timing.
- **Power button check:** with the board powered, measure the button line. It should be **3.3 V idle and 0 V when pressed**. If it's 0 V all the time, the button, flex cable or a pull-up resistor is shorted or faulty. On a laptop the button often sits on a separate daughter board and flex cable.

### 9.3 Typical Faults

- **No change on PWRBTN# when the button is pressed** → EC not running (power, clock, firmware) or button circuit faulty.
- **PWRBTN# pulses but SLP_S signals stay low** → PCH not ready: missing RSMRST#, RTC power, PCH standby power, or a faulty PCH.
- **SLP_S3# goes high but an enable stays low** → EC firmware or EC GPIO problem, or a missing input to the EC.
- **Enable goes high but PGOOD stays low** → the regulator fails or the rail is overloaded. Go to [Stage 6](#10-stage-6--main-rails-and-buck-converters).
- **Rails come up, then everything shuts down after 1–5 seconds** → a missing PGOOD, or the EC is waiting for a signal that never arrives. Strictly that isn't a "completely dead" board, but it's caused by the same chain.

```mermaid
flowchart TD
    A["Stage 5: ALW rails OK, EC powered"] --> B{"ACOK high at EC?"}
    B -->|No| B1["Charger IC or ACOK pull-up fault"]
    B -->|Yes| C{"RSMRST high at PCH?"}
    C -->|No| C1["ALW PGOOD logic, EC not running, PCH standby rails"]
    C -->|Yes| D{"Button line 3.3 V idle, 0 V pressed?"}
    D -->|"Always 0 V"| D1["Shorted button, flex cable or daughterboard"]
    D -->|"Always 3.3 V"| D2["Open button, flex or connector"]
    D -->|Yes| E{"PWRBTN to PCH pulses low on press?"}
    E -->|No| E1["EC not running: power, clock, firmware"]
    E -->|Yes| F{"SLP_S5, SLP_S4, SLP_S3 go high?"}
    F -->|No| F1["PCH not ready: RTC, standby rails, PCH fault"]
    F -->|Yes| G{"EC enables go high?"}
    G -->|No| G1["EC firmware or EC GPIO fault"]
    G -->|Yes| H{"PGOOD signals go high?"}
    H -->|No| H1["Go to Stage 6: check the rail whose PGOOD is low"]
    H -->|Yes| I{"PWROK and PLTRST go high?"}
    I -->|No| I1["EC or PCH logic, missing PGOOD in the chain"]
    I -->|Yes| J["Sequencing OK: go to Stage 7 and 8"]
```

---

## 10. Stage 6 – Main Rails and Buck Converters

**Why this stage?** The main rails feed the CPU, memory and chipset. Almost all of them are made by **synchronous buck converters**. A buck converter can fail in several ways: no switching, wrong output voltage, too much ripple, or shutting down because of overcurrent. The DMM tells you *whether* the voltage is there. The scope tells you *why* it isn't.

### 10.1 Typical Main Rails

| Rail | Typical voltage | Feeds |
|---|---|---|
| **VCORE / VCC_CORE** | About 0.6–1.5 V (dynamic, set by VID/SVID) | CPU cores |
| **VCCGT / VGFX** | About 0.6–1.3 V (dynamic) | Integrated GPU |
| **VCCSA** | About 0.8–1.05 V | CPU System Agent |
| **VCCIO / VCC1P05 / VCCPRIM** | About 0.95–1.05 V | CPU and PCH I/O |
| **1.8 V (VCC1P8)** | 1.8 V | PCH, SPI flash on some boards, misc. |
| **DDR VDDQ / VDDR** | 1.5 V (DDR3), 1.35 V (DDR3L), 1.2 V (DDR4), 1.1 V (DDR5), 0.6 V (LPDDR4X VDDQ) | Memory |
| **VTT (DDR termination)** | Half of VDDQ: 0.75 / 0.675 / 0.6 V | Memory termination |
| **VPP (DDR4)** | 2.5 V | DDR4 |
| **3V / 5V S0 (switched)** | 3.3 / 5 V | Peripherals, USB, SSD |

### 10.2 How a Buck Converter Works (Briefly)

A buck converter uses a **high-side MOSFET** that connects the inductor to B+ for a short time, then a **low-side MOSFET** that connects it to ground. The node where the two MOSFETs and the inductor meet is the **switching node (PHASE / LX / SW)**. The ratio of on-time to period (the **duty cycle**) sets the output voltage:

`Vout ≈ Vin × duty cycle`

For example, a 1.2 V rail from 19 V B+ has a duty cycle of about 6 %.

### 10.3 Reading the Switching Node With the Scope

Probe the **switching node** (the inductor pad on the MOSFET side). Use **DC coupling**, about **5 V/div** (B+ is up to 20 V), and **1–2 µs/div**.

| What you see | Meaning |
|---|---|
| **Clean rectangular pulses from 0 V to B+**, at a stable frequency (often 200 kHz–1 MHz) | Converter switching normally. |
| **Flat line at 0 V** | Not switching: no enable, no supply to the controller, faulty controller, or the converter is in protection mode. |
| **Flat line at B+** | High-side MOSFET **shorted** (or stuck on). Dangerous: the output may be at B+ voltage. |
| **Short bursts, then a pause** (hiccup) | **Overcurrent protection**: the rail is overloaded or shorted. Go to [Stage 3](#7-stage-3--checking-for-shorts-to-ground). |
| **Pulses with varying width or gaps at light load** | Often **normal** in power-saving mode (PFM / skip mode). Don't mistake this for a fault. |
| **Pulses present but output voltage wrong** | Feedback resistor, output capacitor or inductor problem. |

**Also check:**

- **Gate drive (UGATE / LGATE)** if the switching node is flat. If the controller drives the gates but the switching node doesn't move, the MOSFETs are faulty.
- **BOOT capacitor voltage** (the high-side gate drive supply), roughly B+ + 5 V.

### 10.4 Measuring Ripple

- Probe **at the output capacitor**, not at the inductor, with the **ground spring** directly on the capacitor's GND pad.
- **AC coupling**, **20 MHz bandwidth limit**, about **10–50 mV/div**.
- Typical: **tens of mV peak-to-peak** or less on a healthy rail. Large ripple (hundreds of mV) or a sawtooth that's much larger than on similar rails points to **dried-out or cracked output capacitors** (especially polymer capacitors) or an unstable feedback loop.

### 10.5 Main Rail Decision Flow

```mermaid
flowchart TD
    A["Stage 6: Check each main rail"] --> B{"Rail voltage correct on DMM?"}
    B -->|Yes| C["Scope: measure ripple at output cap"]
    C --> C1{"Ripple low, tens of mV?"}
    C1 -->|Yes| OK["Rail OK: check next rail"]
    C1 -->|No| C2["Output caps or feedback loop fault"]
    B -->|No| D{"Controller VIN and VCC present?"}
    D -->|No| D1["Missing supply: trace back upstream"]
    D -->|Yes| E{"Enable pin high?"}
    E -->|No| E1["Back to Stage 5: sequencing"]
    E -->|Yes| F{"Switching node waveform?"}
    F -->|"Flat at 0 V"| G{"Gate drive signals present?"}
    G -->|No| G1["Controller faulty or in protection"]
    G -->|Yes| G2["MOSFETs faulty: replace"]
    F -->|"Flat at B+"| H["High-side MOSFET shorted: replace, check load for damage"]
    F -->|"Bursts then pause"| I["Overcurrent hiccup: go to Stage 3"]
    F -->|"Normal pulses"| J{"Output voltage still wrong?"}
    J -->|Yes| J1["Check feedback divider, inductor, output caps"]
    J -->|No| OK
```

---

## 11. Stage 7 – Clocks and Crystals

**Why this stage?** Digital chips need a clock to run. If the crystal for the EC or PCH doesn't oscillate, the chip stays powered but does nothing. The board looks dead even though every rail is correct.

### 11.1 Common Crystals

| Crystal | Typical frequency | Used by | When it runs |
|---|---|---|---|
| **RTC crystal** | **32.768 kHz** | PCH RTC, sometimes EC | Always (from coin cell or ALW) |
| **EC crystal** (if used) | 32.768 kHz, or none (internal oscillator) | EC | When EC is powered |
| **PCH / SoC main crystal** | **24 MHz** (older Intel), **38.4 MHz** (newer Intel), **48 MHz** (AMD), 25 MHz on some | PCH / SoC | When the PCH's standby or primary domain is powered |
| **LAN / Wi-Fi / audio crystals** | 25 MHz, 24.576 MHz, etc. | Peripheral chips | When the peripheral is powered |

> A crystal only oscillates when **the chip that drives it is powered**. A silent 24/38.4 MHz crystal on a board that hasn't left S5 can be completely normal. Check the power state first.

### 11.2 Probe Loading: Why You Might Stop What You're Measuring

A crystal oscillator is a **high-impedance, finely tuned** circuit. It uses **load capacitors** of a few pF (often 6–22 pF). The scope probe adds its own capacitance and resistance:

- **1x probe: about 100 pF or more.** This will often **stop the oscillation completely**. Never use 1x on a crystal.
- **10x probe: about 10–15 pF and 10 MΩ.** Still comparable to the load capacitors. It can **shift the frequency, reduce the amplitude, or stop a weak oscillator**.

**Practical consequences:**

- Use the **10x** setting and a **short ground spring**.
- Prefer probing the **output (XOUT)** pin, or better, a **buffered clock output** from the chip (for example **SUSCLK** at 32.768 kHz from the PCH), which isn't sensitive to loading.
- **A stopped oscillation while probing doesn't prove the crystal is bad.** If you see the signal stop when the probe touches, the circuit was working until you loaded it.
- Expect a **sine-like** waveform with an amplitude from a few hundred mV to about 1 V peak-to-peak on 32.768 kHz crystals. Main crystals often show 0.5–1.5 V peak-to-peak.
- A **DMM** can't verify a crystal. You may see about **0.2–0.6 V DC** on each pin of a working 32.768 kHz oscillator (the bias level), but that's not proof it's oscillating.

### 11.3 Clock Decision Flow

```mermaid
flowchart TD
    A["Stage 7: Clocks"] --> B["Scope: 10x probe, ground spring, Normal trigger"]
    B --> C{"32.768 kHz RTC clock present?"}
    C -->|No| C1{"RTC voltage present?"}
    C1 -->|No| C2["Back to Stage 4: RTC power"]
    C1 -->|Yes| C3["Try buffered SUSCLK output instead"]
    C3 --> C4{"SUSCLK present?"}
    C4 -->|Yes| D
    C4 -->|No| C5["Replace RTC crystal and load caps, then suspect PCH"]
    C -->|Yes| D{"EC clock running, if external crystal?"}
    D -->|No| D1["EC crystal or load caps, EC fault"]
    D -->|Yes| E{"Board has left S5 per Stage 5?"}
    E -->|No| E1["Main crystal may be idle: not yet a fault"]
    E -->|Yes| F{"Main PCH crystal oscillating?"}
    F -->|No| F1["Main crystal, load caps or PCH fault"]
    F -->|Yes| G["Clocks OK: go to Stage 8"]
```

---

## 12. Stage 8 – BIOS / SPI Flash Activity

**Why this stage?** When all rails are good and PLTRST# has been released, the CPU and PCH must read the **BIOS firmware from the SPI flash** (an 8-pin chip, usually 16–32 MB, marked for example W25Q, MX25L, GD25). If the flash is never read, the problem is before it (reset, PWROK, PCH/CPU). If it *is* read but the board still doesn't boot, the contents may be corrupt, or the RAM or CPU may be faulty.

### 12.1 SPI Pinout (Typical 8-Pin SOIC / WSON)

| Pin | Name | Function |
|---|---|---|
| 1 | **CS#** | Chip select (active-low) |
| 2 | **DO / IO1** | Data out (MISO) |
| 3 | **WP# / IO2** | Write protect |
| 4 | **GND** | Ground |
| 5 | **DI / IO0** | Data in (MOSI) |
| 6 | **CLK** | Clock |
| 7 | **HOLD# / RESET# / IO3** | Hold |
| 8 | **VCC** | 3.3 V or 1.8 V (check the part number!) |

### 12.2 What to Measure

1. **VCC on pin 8** with the DMM: 3.3 V or 1.8 V depending on the chip. On many modern Intel boards, the flash is powered from the **standby domain** and is read **soon after RSMRST# is released, even before the power button is pressed** (the Intel ME/CSME reads it first).
2. **CS# (pin 1)** on the scope: idle **high**, with **short low pulses** during access.
3. **CLK (pin 6)** on the scope: **bursts of clock** (often 17–50 MHz, sometimes higher) during access. Use a fast timebase and **Single** trigger on the falling edge of CS#.
4. **DO (pin 2)**: data toggling during reads. Shows the flash is answering.

**How to read it:**

| Observation | Interpretation |
|---|---|
| **No CS# / CLK activity at all** | The PCH never tries to read. Check reset, RSMRST#, PWROK, PCH power, and clocks. |
| **Short burst, then nothing** | The PCH starts reading but gives up. Often a **corrupt BIOS** (wrong descriptor or ME region), or a fault right after the first read. |
| **Repeating bursts in a loop** | The system is resetting and retrying. Often **corrupt BIOS, RAM fault, or CPU fault**. |
| **Long, continuous activity, then stops** | BIOS read normally. If there's still no display, look at RAM, display or the rest of the POST process. |
| **CLK toggles but DO is flat** | Flash isn't answering: wrong supply voltage, faulty flash, or WP#/HOLD# held low. |

> Many EC chips also share this SPI flash, or have their own. On those boards, the EC reads the flash **right after ALW power comes up**, even before the button is pressed. Activity at that moment is a sign the EC is starting.

### 12.3 SPI Decision Flow

```mermaid
flowchart TD
    A["Stage 8: SPI flash"] --> B{"VCC on pin 8 correct, 3.3 V or 1.8 V?"}
    B -->|No| B1["Missing flash supply: trace back, check regulator"]
    B -->|Yes| C{"WP and HOLD pins high?"}
    C -->|No| C1["Check pull-ups and shorts on WP and HOLD"]
    C -->|Yes| D["Scope: CH1 on CS, CH2 on CLK, Single trigger on CS falling"]
    D --> E{"Any CS and CLK activity?"}
    E -->|No| E1["PCH not starting: check RSMRST, PWROK, PLTRST, clocks"]
    E -->|Yes| F{"DO toggles back with data?"}
    F -->|No| F1["Flash not responding: replace or reprogram flash"]
    F -->|Yes| G{"Activity pattern?"}
    G -->|"Short burst, then stops"| H["Likely corrupt BIOS: reprogram with known-good image"]
    G -->|"Repeating loop"| I["Corrupt BIOS, RAM or CPU fault"]
    G -->|"Long read, then idle"| J["BIOS read OK: check RAM, display, POST"]
```

---

## 13. Common Failure Patterns

Experience shows that most dead boards fall into a few patterns. Use this table as a shortcut, but **confirm with measurements** before replacing anything.

| Symptom | Likely cause | Where to look |
|---|---|---|
| Adapter LED **dims or goes out** when connected | **Short on B+ / VIN** | Input MOSFETs, charger IC, TVS diode, ceramic caps on B+, high-side MOSFETs of buck converters |
| Adapter voltage fine, **0 V at the board input** | Broken DC jack, open fuse, broken harness | DC jack, input fuse, cable |
| Voltage at input, **0 V on B+** | Input MOSFETs not turning on | Charger IC (ACDET, REGN), MOSFETs, gate resistors |
| **B+ low and pulsing** (a few volts, periodic) | Overcurrent hiccup on B+ or a downstream rail | Find the short (Stage 3) |
| B+ OK, **no 3V/5V ALW** | ALW controller dead or not enabled, or a short on ALW | ALW controller, its enables, rails' diode readings |
| ALW rails OK, **nothing when the button is pressed** | EC not running, faulty button or flex, RTC problem | EC power and clock, EC firmware, power button line, coin cell |
| Button press: **PWRBTN# pulses, no SLP_S signals** | PCH not ready | RSMRST#, RTC voltage, PCH standby rails, PCH |
| SLP_S3# goes high, **one rail missing** | Regulator fault, missing enable, or shorted rail | That rail's controller, MOSFETs, PGOOD |
| **Fans spin briefly, then the board shuts down** | A PGOOD missing, or a rail in overcurrent | Check each PGOOD, VCORE, DDR rails |
| All rails good, **no SPI activity** | Reset/PWROK chain or PCH/CPU fault | PWROK, PLTRST#, clocks, CPU/PCH |
| SPI read in a **loop** | Corrupt BIOS, RAM or CPU fault | Reflash the BIOS, test with known-good RAM |
| **Liquid damage** | Corrosion, shorts and open traces in random places | Clean with isopropyl alcohol; look around connectors, EC, button flex, keyboard connector |
| **USB-C laptop**, charger stays at 5 V | PD controller not powered, faulty, or corrupt PD firmware | PD controller's supply, CC lines, PD firmware |
| Dead after **BIOS update** | Corrupt BIOS / EC firmware | Reprogram SPI flash (needs an external programmer) |
| Dead after **dead coin cell** (some models) | Board won't start without RTC power | Replace the coin cell, clear CMOS |

---

## 14. Typical Voltages and Readings

> ⚠️ **These are typical values for orientation only.** Exact voltages, rail names and diode readings depend on the model, platform generation and board revision. **Always check the schematic and boardview for the specific model** before deciding that a value is wrong. Diode-mode readings assume **red probe on GND, black probe on the rail**, battery and coin cell disconnected.

| Rail / signal | Typical voltage (powered) | Typical diode-mode reading (unpowered) | Notes |
|---|---|---|---|
| Adapter, barrel jack | 19–20 V (unloaded) | — | Some models 14 V or 15 V; check the label |
| USB-C PD (before negotiation) | 5 V | — | 9 / 15 / 20 V after negotiation; up to 28–48 V with EPR |
| VIN / B+ (adapter) | About adapter voltage | 0.3–0.6 V | Lower if running on battery (11–17 V) |
| Charger IC REGN / VDDP | About 5–6 V | — | Internal regulator of charger IC |
| ACDET (charger IC) | About 2.4–3 V | — | Above threshold when adapter valid |
| 3V ALW (+3VALW, +3V_S5) | 3.3 V | 0.3–0.5 V | Present whenever board has power |
| 5V ALW (+5VALW, +5V_S5) | 5.0 V | 0.3–0.6 V | Present whenever board has power |
| RTC (VCCRTC) | About 3.0 V | 0.4–0.7 V | Coin cell or derived from 3V ALW |
| EC supply | 3.3 V | — | All VCC pins of the EC |
| Power button line (idle) | 3.3 V | — | 0 V while the button is pressed |
| RSMRST#, PWROK, PLTRST# (released) | 3.3 V or 1.8 V / 1.05 V | — | Logic level depends on platform |
| DDR4 VDDQ | 1.2 V | 0.2–0.5 V | DDR3L 1.35 V; DDR3 1.5 V; DDR5 1.1 V |
| DDR VTT | Half of VDDQ | 0.2–0.5 V | 0.6 V for DDR4 |
| VCCIO / 1.05 V | 0.95–1.05 V | 0.2–0.5 V | Name varies: VCCIO, VCC1P05, VCCPRIM |
| 1.8 V | 1.8 V | 0.3–0.6 V | |
| VCORE (CPU) | 0 V in S5; 0.6–1.5 V running | **Very low: about 0.005–0.05 V** | Normal to be very low; only compare with reference |
| VCCGT (iGPU) | 0 V idle; 0.6–1.3 V running | Very low | May be 0 V until the GPU is used |
| SPI flash VCC | 3.3 V or 1.8 V | — | Check the flash part number |
| 32.768 kHz crystal | — (scope) | — | Sine wave, a few hundred mV to about 1 V p-p |
| PCH main crystal | — (scope) | — | 24, 25, 38.4 or 48 MHz depending on platform |
| Buck switching node | Rectangular 0 V to B+ | — | Frequency typically 200 kHz – 1 MHz |
| Rail ripple | Tens of mV p-p | — | AC coupling, 20 MHz bandwidth limit |

---

## 15. Glossary

| Term | Meaning |
|---|---|
| **ACDET** | Adapter Detect. Charger IC pin that senses the adapter voltage through a resistor divider. |
| **ACOK / ACIN** | Signal from the charger IC to the EC meaning "a valid adapter is connected". |
| **Active-low** | A signal that is "on" (asserted) at 0 V. Written with `#`, `_N` or `_L` (for example `PWRBTN#`). |
| **ALW (Always-on)** | Rails that are present whenever the board has power, even when "off" (S5). Also called standby, S5, PCU or SUS rails. |
| **B+ / VIN** | The main system input rail, fed from the adapter or battery. Every other rail is made from it. |
| **Boardview** | A file that shows component locations, net names and often reference diode/voltage values for a specific board. |
| **Buck converter** | A switching regulator that steps a higher voltage down to a lower one, using MOSFETs and an inductor. |
| **Charger IC** | Chip that manages adapter detection, battery charging and the input MOSFETs. |
| **CMOS** | Battery-backed memory that holds BIOS settings and the real-time clock. |
| **Continuity mode** | DMM mode that beeps below a low resistance threshold. |
| **Diode mode** | DMM mode that shows the voltage drop across a junction with a small constant current. Used for short-checking rails. |
| **Duty cycle** | Fraction of each switching period that the high-side MOSFET is on. Sets a buck converter's output voltage. |
| **EC / KBC** | Embedded Controller / Keyboard Controller. Small microcontroller that handles the power button, battery, fan, keyboard and power sequencing. |
| **ESD** | Electrostatic Discharge. Can damage chips invisibly. |
| **EPR** | Extended Power Range (USB PD 3.1). Allows 28, 36 and 48 V. |
| **Hiccup mode** | Protection mode where a regulator repeatedly restarts and shuts down because of overcurrent. |
| **LDO** | Low-Dropout linear regulator. Simple and low-noise, but inefficient. |
| **LX / PHASE / SW** | The switching node of a buck converter, where the MOSFETs and inductor meet. |
| **MOSFET** | Transistor used as a switch in power stages and the input path. |
| **PCH** | Platform Controller Hub. Intel's chipset. Handles power states, I/O and the SPI interface. On many modern CPUs it's built into the same package. |
| **PD (USB Power Delivery)** | USB-C protocol for negotiating voltage and current between charger and device. |
| **PGOOD / PG** | Power Good. Output from a regulator that goes high when its output is in range. |
| **PLTRST#** | Platform Reset. Released by the PCH as the final step before the CPU starts executing. |
| **PWM** | Pulse Width Modulation. How buck converters regulate their output. |
| **PWRBTN#** | Power button signal from the EC to the PCH. |
| **PWROK** | Power OK signals (PCH_PWROK, SYS_PWROK) telling the PCH/CPU that all needed rails are stable. |
| **Ripple** | The small AC variation left on a DC rail from a switching regulator. |
| **RSMRST#** | Resume Reset. Released when the standby rails are stable, which allows the PCH to start its standby logic. |
| **RTC** | Real-Time Clock. Runs from the coin cell with a 32.768 kHz crystal. |
| **S0 / S3 / S4 / S5** | ACPI power states: S0 on, S3 sleep (RAM powered), S4 hibernate, S5 soft-off. |
| **Schematic** | The circuit diagram of the board. Gives net names, components and connections. |
| **SLP_S3# / SLP_S4# / SLP_S5#** | Sleep-state signals from the PCH. When they go high the system moves towards S0. |
| **SPI flash** | 8-pin memory chip that holds the BIOS (and often ME and EC firmware). |
| **SUSCLK** | 32.768 kHz clock output from the PCH. A buffered way to check the RTC clock. |
| **TVS diode** | Transient Voltage Suppressor. Protects the input against spikes and often fails short. |
| **VCCIO / VCC1P05** | I/O supply for the CPU and PCH, usually about 1.05 V. |
| **VCORE** | CPU core supply, dynamically controlled by the CPU through VID/SVID. |
| **VDDQ** | Memory I/O supply (DDR). |
| **VR_ON** | Enable signal for the CPU core voltage regulator. |
| **VTT** | DDR termination voltage, half of VDDQ. |

---

## 16. Final Notes

- **Work methodically and in order.** The most common mistake is to start measuring the CPU before checking whether the board has standby power.
- **Write down every measurement.** A notebook with rail names, readings and observations saves you from repeating work, and makes it much easier to ask for help.
- **Compare against references.** A known-good board, the boardview's values, or similar rails on the same board are often more useful than absolute numbers.
- **Find the root cause.** A blown fuse or a burnt MOSFET is often a *symptom*. Replace it without finding the short behind it, and it fails again.
- **Know when to stop.** Some faults (a shorted PCH or CPU, a BGA problem) need tools and skills beyond a multimeter and a scope, such as BGA rework stations and SPI programmers. Recognizing that is part of a good diagnosis.
