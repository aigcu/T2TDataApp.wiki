# EEG Headset Setup Protocol — OpenBCI Cyton + Daisy with Gelfree BCI Cap

> **Sources:** Gelfree BCI Cap User Manual (Wuhan Greentek, V2.3, Jun 17 2021) and the lab's earlier *OpenBCI EEG Setup and Data Collection* guide.
> Read this whole page before your first session.

> ⚠️ **DO NOT PRESS THE RST BUTTON ON THE CYTON BOARD.** It can "brick" the board.

---

## Contents

1. [Lab Conventions](#1-lab-conventions)
2. [Kit Contents](#2-kit-contents)
3. [Board and Wiring Setup](#3-board-and-wiring-setup)
4. [Saline Solution](#4-saline-solution)
5. [Fitting the Cap](#5-fitting-the-cap)
6. [Power and Software](#6-power-and-software)
7. [Loading Sponges and Preparing the Scalp](#7-loading-sponges-and-preparing-the-scalp)
8. [Impedance Check](#8-impedance-check)
9. [Collecting Data](#9-collecting-data)
10. [Troubleshooting](#10-troubleshooting)
11. [Cleaning](#11-cleaning)
12. [Disinfection](#12-disinfection)
13. [Storage](#13-storage)
14. [Reference](#14-reference)

---

## 1. Lab Conventions

- **The gray electrode cables stay clicked into the cap between sessions.** Each cable lives in its own port, so the channel-to-port mapping never has to be redone. Only the Hydro-Link sponges go in and come out each session.
- **Only the Hydro-Link sponges are soaked in saline.** Never put the gray cable holders (or their connectors) into the saline.
- If a cable ever has to come out of the cap, put it back in the **same port**, using the number printed on the cable and the GUI head plot.

---

## 2. Kit Contents

| Item | Notes |
|---|---|
| Cyton board + Daisy board | Stacked together they record **16 channels** |
| 2 sets of colored HPTA cables | Header-pin to touch-proof adapter cables |
| Y-splitter cable | Two female ends to one male end |
| 21 gray electrode cables | Sponge holder on one end, touch-proof connector on the other; numbered on both ends. **Kept in the cap.** |
| Hydro-Link sponges | White cylindrical sponges that hold the saline |
| Gelfree BCI Cap | 21 labelled ports (10–20 system). Sizes S 50–54 cm, M 54–58 cm, L 58–62 cm |
| Velcro chin strap | I think you can figure this one out |
| Beaker (250 mL) and teaspoon | For the saline |
| Towel and cotton swabs | Blotting sponges; parting hair |
| Clear board case | Holds the Cyton + Daisy |
| 3.7 V 500 mAh battery + USB charger | Powers the Cyton |
| USB Bluetooth dongle | PC-to-board link |

---

## 3. Board and Wiring Setup

Skip any step that is already done (the boards are often left wired).

1. **Stack the boards.** Plug the Daisy onto the top of the Cyton, with the pins on both boards facing the same way.
2. **SRB (reference).** Connect the Y-splitter to the far-right **bottom** pin, labelled **SRB**, on each board.
3. **Channels.** Connect the HPTA cables to the bottom-row pins **N1P–N8P** on each board, metal clip facing up, in this order: **gray, purple, blue, green, yellow, orange, red, brown.**
   - Done correctly, each board has two open pins on its left, the white and black HPTA wires hang free, and the top row of pins is empty.
4. **REF wire.** Plug the male end of the Y-splitter into one of the free **white** HPTA wires. Either one works; note which.
5. **BIAS (ground).** Connect the bottom **black** HPTA wire to the **BIAS** pin (second-to-last bottom pin) on the **Cyton** board.
   - Result: a single white wire (REF) and a single black wire (BIAS/GND) leading off the boards, one open pin left on the Cyton and two on the Daisy.

**Channel mapping**

| Board | Pins | GUI channels |
|---|---|---|
| Cyton | N1P–N8P | 1–8 |
| Daisy | N1P–N8P | 9–16 |
| Y-splitter (SRB) | white HPTA | REF port on cap |
| Cyton BIAS | black HPTA | GND port on cap |

---

## 4. Saline Solution

1. Pour about **200 mL of tap water** into the beaker.
2. Add **1 level teaspoon of salt (about 6 g)** and stir until it dissolves.
3. Drop **18 Hydro-Link sponges** into the saline (16 channels + REF + GND) and let them soak for **5–10 minutes**.

> Soak the **sponges only**. Do not put the gray cables or their holders in the saline.

---

## 5. Fitting the Cap

1. Pick the cap size from the participant's head circumference.
2. Put the cap on and fasten the chin strap.
3. **GND** and **REF** ports sit on the **midline** of the scalp.
4. **Cz** should sit halfway along the nasion–inion line; left and right ports should be symmetric.
5. The blue and green OpenBCI / Greentek tags sit at the **back left** of the head.

> Ports **Fz, Cz and Pz** are not used in the 16-channel montage and stay empty.

---

## 6. Power and Software

1. Check the battery is charged (USB charger). Plug it into the beige port on the bottom of the Cyton.
2. Set the Cyton's side switch to **BLE**. Put the boards in the clear case.
3. Plug the USB dongle into the computer and set its switch to **GPIO_6**.
4. Open the **OpenBCI GUI**. On Windows, make sure the Cyton dongle drivers are installed.
5. In **System Control Panel → Data Source**:
   - **CYTON (Live)**
   - Transfer protocol: **Serial (from Dongle)**
   - Channel count: **16**
   - Optional: set a file name under **Session Data** (default is date and time)
6. Click **AUTO-CONNECT**.
7. Change the bottom-right widget (Accelerometer) to **Head Plot**. It shows the channel number for each port. Use it to confirm the cables in the cap match their channels.

---

## 7. Loading Sponges and Preparing the Scalp

Work **one port at a time** so no cable ends up in the wrong port.

1. Take a soaked sponge from the saline and blot it on the towel so it is wet but **not dripping**.
2. Twist the gray cable's holder out of its port.
3. **Slide the sponge into the holder from the side opening.** This is easier than pushing it in from the top.
4. With a saline-wetted cotton swab, **part the hair** under that port using small circular motions until the scalp shows.
5. Put the holder back into the **same port**, align it, and **twist until it clicks**.
6. Repeat for every used port, including **REF** and **GND**.

> ⚠️ Keep the touch-proof connector ends of the gray cables away from water and saline.

---

## 8. Impedance Check

Target: **below 20 kΩ** per channel (cap manual spec).

1. In the GUI, change a widget to **Cyton Signal**.
2. Click **Check All Channels**. Low values show **green** = good contact.
3. If a channel is **yellow or red**:
   - Gently press or rock that port back and forth
   - Part the hair under it again
   - Re-wet or swap the sponge
   - Check that cable's connection on the board
4. To recheck a single channel, click **test** or its value under **N Status**. This is faster than rechecking every channel.
5. Continue once **all channels are green**.

---

## 9. Collecting Data

1. Click **Start Data Stream**. Each start makes a new folder inside the session folder (usually in **Documents**).
2. Most useful widgets:
   - **Time Series** — the signal on each channel
   - **FFT Plot** — signal power across frequencies
   - **Head Plot** — signal strength by location on the cap
3. To review a past session, use **Playback** on the GUI home screen.
4. Saline dries out over time. Impedance usually starts to rise after about **2 hours**, so recheck between blocks.

> **Quick sanity check — alpha waves:** ask the participant to close their eyes. Channels **5–8** (over the visual cortex) should show a stronger signal, and the FFT plot should show a peak near **10 Hz**.

---

## 10. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| High impedance on some channels | Sponge not touching scalp, or not enough saline | Rock the port; part hair again; re-wet or swap the sponge |
| Impedance climbs mid-session | Saline evaporated (often after ~2 h) | Same as above |
| Channel flat or noisy | Loose HPTA or gray-cable connection | Reseat the connector on the board |
| GUI won't connect | Dongle switch, drivers, or BLE switch | Dongle on **GPIO_6**, Cyton on **BLE**, drivers installed, battery charged |

---

## 11. Cleaning

Do this after every session. **The gray cables stay in the cap.**

1. Power off the Cyton board.
2. Unplug the gray cables' **connector ends** from the HPTA wires.
3. Take each holder out of its port, pull out the sponge, and **put the holder straight back into the same port**.
4. **Sponges:** wash in tap water at least **3 times**, squeezing out the water each time. Air-dry.
5. **Cap and holders:** rinse the holder ends and the cap with tap water.
   - ⚠️ Keep the **connector ends dry**. Hold them up and out of the water, or wrap them in the towel, while you rinse.
6. Hang the cap (with cables attached) to air-dry, **out of sunlight**.

---

## 12. Disinfection

Only after cleaning, and only when needed.

1. Use a **very low concentration** of disinfectant and the **shortest soak time** its instructions allow.
2. Fully cover the parts being disinfected (keep connector ends out).
3. Rinse thoroughly with water and air-dry.

Recommended: Perfektan TB (Dr. Schumacher), Envirocide, Metricide or Cavicide (Metrex), or diluted household bleach.

---

## 13. Storage

- Dry place, away from sunlight.
- Cap shelf life: 2 years.

---

## 14. Reference

**Cap specifications**

| Parameter | Value |
|---|---|
| Electrode–scalp impedance | < 20 kΩ at 10 Hz |
| AC impedance | ≤ 2.5 kΩ·cm² at 10 Hz |
| DC offset voltage | ≤ 30.0 mV |
| Potential drift | ≤ ±5 mV / 10 min |

**Quick reference**

| Step | Action | Key detail |
|---|---|---|
| 1 | Check board wiring | SRB → Y-splitter, BIAS → black wire |
| 2 | Mix saline | 1 tsp salt in 200 mL water |
| 3 | Soak sponges only | 18 sponges, 5–10 min |
| 4 | Fit cap | REF/GND on midline, tags back-left |
| 5 | Power + GUI | BLE / GPIO_6 / Cyton Live / 16 ch |
| 6 | Load sponges one port at a time | Same port, listen for click |
| 7 | Impedance check | All green, < 20 kΩ |
| 8 | Start Data Stream | Recheck after ~2 h |
| 9 | Clean | Cables stay in cap, connectors dry |

**Cap manufacturer:** Wuhan Greentek Pty Ltd. — greentek@gtsensor.com — +86-27-59262126 — <http://www.greenteksensor.com>