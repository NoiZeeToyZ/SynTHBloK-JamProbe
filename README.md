# JAM PROBE

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/JamProbe.png" height="380" alt="JAM Probe in VCV Rack">

Shows every MIDI message your controller sends, and sends test messages back to find out which lights they turn on. It can also teach the JAM modules a new grid controller.

## First use

1. Click the box under **MIDI IN** and choose your controller.
2. Press its pads and turn its knobs. Each message appears in the **MESSAGE LOG**, with its channel, number and value.
3. Choose the same controller under **MIDI OUT** to send messages to its lights.

In the log, RX is a message coming in and TX is one you sent.

## Auto probe

This sends every number in turn, so you can watch which lights come on.

| Control | What it does |
|---|---|
| **AUTO** | Starts and stops it |
| **SPEED** | Time between messages |
| **+ CC** | Sends control changes after the notes |
| Button labelled **LOOP** | Press it when something lights up. The log notes the number that was just sent. |

## Test messages

| Control | What it does |
|---|---|
| **NUM** | Note or CC number |
| **VAL** | Velocity or value. On many controllers, this picks the colour. |
| Knob labelled **NOTE/CC** | MIDI channel, 1 to 16 |
| Button labelled **SWEEP** | Switches between notes and control changes |
| **SEND** | Sends the message |
| **ALL OFF** | Turns every note off |
| **CLEAR** | Empties the log |
| **SAVE** | Saves a summary to a text file in Rack's user folder |
| **COPY** | Copies the summary |

Three labels on the 2.4.1 panel don't match their controls. The table above says what each one really does. Hover over a control in Rack to see its real name.

## Teaching it a new grid

Any 8x8 grid can work with MTX-1, MTX-8, MTX-LOOP and GLITCH-ECHO.

1. Set **MIDI IN** to your grid.
2. Right-click and choose **LEARN: start**.
3. Follow the instructions in the log. Choose **LEARN: skip this button** for anything your grid doesn't have.
4. Choose **LEARN: finish and save**.
5. On the other module, right-click, **Controller**, and pick your grid.

**LEARN: lights** sets how your grid shows colours. **Decode as controller** makes the log name a known controller's pads and buttons.

## In this repo

Module: **JAM Probe**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/GridController.hpp`](src/GridController.hpp)
- [`src/GridLearn.hpp`](src/GridLearn.hpp)
- [`src/GridPort.hpp`](src/GridPort.hpp)
- [`src/GridProfiles.hpp`](src/GridProfiles.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/SynTHBloKJamProbe.cpp`](src/SynTHBloKJamProbe.cpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-JamProbe/commits): from when JAM PROBE was its own plugin, then these updates from SynTHBloK
- [Every change to `src/SynTHBloKJamProbe.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKJamProbe.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
