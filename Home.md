# Welcome to IPL VIZ

**Real-Time IPL Match Replay & Visualization Engine**

A broadcast-grade cricket analytics dashboard that replays every ball of every IPL match from 2008–2025, rendered in a TV-style interface with live weather, tactical fielding overlays, and ball-by-ball state management.

<sup>🏎️ Inspired by <a href="https://github.com/IAmTomShaw/f1-race-replay"><b>F1 Race Replay</b></a> by Tom Shaw</sup>
<br>



## 📋 Overview

**ipl-viz** is a desktop application that transforms raw Cricsheet JSON match data into an interactive, ball-by-ball replay experience. 
* Every delivery is parsed into a typed event, fed through an immutable state reducer, and rendered across multiple synchronized views — all at 60 FPS.
* The engine treats each match as a **timeline of immutable state transitions**, borrowing patterns from event-sourcing architectures. 
* The result is a deterministic, seekable replay where any ball can be jumped to instantly with full state reconstruction.