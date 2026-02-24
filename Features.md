# ⚡ Feature Highlights

### 🏏 Ball-by-Ball Replay Engine
* Deterministic timeline with play, pause, seek, and variable-speed playback (`0.5×` to `4.0×`). 
* Every delivery updates an immutable `MatchState` through a pure reducer function — no side effects, no drift.

### 🗺️ Tactical Fielding Overlay
* Real-time fielding position visualization with labeled player markers, batting/bowling ends, and arc-rendered team names.
* Rendered directly onto a scaled stadium diagram derived from actual ground dimensions.

### 📊 Live Scorecard & Statistics
* Tabbed batting/bowling scorecards with per-player breakdowns. 
* Tracks runs, balls, 4s, 6s, SR for batters; overs, maidens, runs, wickets, economy for bowlers.
* Auto-switches between innings views.

### 🌦️ Historical Weather Integration
* Fetches actual match-day weather from Open-Meteo's archive API — temperature, humidity, wind speed, rain, and "feels like".
* Cached locally to avoid redundant network calls.

### 🏆 Points Table & Playoffs
* Season standings with NRR calculations and a matplotlib-rendered playoff bracket. 
* Covers all 18 IPL seasons (2008–2025) with historical winner annotations.

### 🏟️ Stadium-Aware Rendering
* 37+ real IPL venues with actual dimensions (width, length, straight/square boundaries, lat/lon). 
* Fuzzy venue-name matching resolves Cricsheet inconsistencies automatically.