

# CSMA/CA Interactive Animation Demo



[中文版](README.md)



## Introduction

An interactive web animation demo based on the IEEE 802.11 wireless LAN protocol, visualizing the **CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)** mechanism. It demonstrates how wireless stations compete for the channel, execute backoff algorithms, and use RTS/CTS for channel reservation.



## Features

- **Real-time Channel Visualization**: Dynamic display of channel idle/busy status with frame transmission animations

- **Dual-Station Competition Simulation**: Stations A and B compete simultaneously; observe backoff freezing and countdown process

- **RTS/CTS Channel Reservation**: Complete handshake demonstration (Request-to-Send / Clear-to-Send) with NAV (Network Allocation Vector)

- **Auto Demo Mode**: One-click conflict scenario to observe how CSMA/CA resolves contention automatically

- **Detailed Timing Panel**: Real-time progress bars for DIFS, SIFS, random backoff, and NAV timers

- **Event Log**: Records state transitions and key events per time slot with color coding

- **Frame Animation**: Visualized transmission of RTS, CTS, DATA, and ACK frames on the channel



## Protocol Mechanisms

This demo covers the following core 802.11 MAC layer mechanisms:



1. **DIFS Waiting**: Wait for Distributed Inter-Frame Space after channel becomes idle

2. **Random Backoff**: Enter contention window and execute countdown; **freeze timer** if channel becomes busy during backoff

3. **Virtual Carrier Sensing**: Avoid hidden station problem via NAV timer

4. **SIFS Priority**: Response frames (ACK/CTS) use shorter SIFS and can transmit directly without backoff

5. **RTS/CTS Reservation**: Optional handshake mechanism to reserve channel and reduce collision cost



## Usage

1. Open `csma_ca.html` directly in any browser — **no server or dependencies required**

2. Click **"Auto Demo"** to observe the complete contention process between two stations

3. Click **"RTS/CTS Reservation"** to view channel reservation and NAV mechanism

4. Click **Station A/B Send Data** for manual step-by-step control

5. Observe the log panel below to understand protocol state changes per time slot



## Known Issues / TODO

Contributions welcome! Currently identified issues:



- **Backoff counter may turn negative**: After random backoff completes, the counter occasionally continues decrementing into negative values, causing the station to delay transmission indefinitely. Likely missing boundary condition check (`counter <= 0` should stop decrement).

- **Frame animation positioning accuracy**: Short frames (RTS/CTS) use percentage-based positioning for animation start/end points, which may have slight deviation from actual slot progress.

- **SIFS-to-DATA timing logic**: The handoff from CTS reception to DATA transmission needs optimization; current implementation has occasional latency in SIFS waiting and state transition.

- **Single-file architecture limitation**: CSS and JavaScript are fully embedded in HTML. Long-term maintenance recommended to split into separate files.



## How to Contribute

If you find more issues or have improvement ideas:

1. Fork this repository

2. Submit a Pull Request with your changes

3. Or describe the issue and reproduction steps in Issues



## Technical Notes

- Single-file HTML (embedded CSS & JavaScript), works out of the box

- Pure frontend implementation, no backend dependencies, supports offline use

- Code generated with **AI (Kimi) assistance**, for computer networking education and 408 exam preparation



## Use Cases

- Computer networking course supplementary material

- Graduate entrance exam 408 preparation (Wireless LAN / Data Link Layer)

- Introduction to 802.11 MAC layer protocols



## Roadmap



### Timeline Visualization

Current demo focuses on "real-time animation" with station states in separate cards. Planned enhancement: **vertical timeline diagram** following standard networking textbook sequence diagram style:



**Layout Design**

- **Vertical time axis**: Top to bottom, time `t` increasing, grid background for alignment

- **Horizontal columns**: Station A (📱), AP (📶), Station B (💻) each occupy one column; channel status displayed separately or merged

- **State color blocks**: Different colored rectangles for each phase

  - 🟢 Channel idle / DIFS waiting

  - 🔴 Channel busy / occupied

  - 🟡 Propagation delay

  - 🔵 Data frame / ACK frame transmission

  - 🩵 SIFS interval



**Frame Transmission Representation**

- Data, ACK, RTS, CTS frames shown as **diagonal arrows** representing electromagnetic wave propagation, annotated with propagation delay (e.g. `=2ms`)

- Frames themselves shown as horizontal color blocks with type labels (e.g. "Data", "ACK")



**CSMA/CA-Specific Mechanism Visualization**

- **Backoff process**: Annotate "backoff 5ms" when channel busy; use dashed lines or special texture to indicate timer **frozen**

- **NAV virtual carrier sensing**: NAV countdown annotated in corresponding station column, synchronized