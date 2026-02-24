# 🚀 Quick Start

## Prerequisites

| Requirement | Version | Purpose |
|---|---|---|
| **Python** | `≥ 3.13` | Runtime |
| **uv** | Latest | Package manager (recommended) |
| **System font** | JetBrainsMono NF | UI rendering (fallback: Arial) |

## Installation & Launch

#### Clone the repository and install dependencies:
```
git clone https://github.com/manojpisini/ipl-viz.git
```
```
cd ipl-viz
```
#### Requirements
```
uv sync  
```
##### Or 
```
pip install -r requirements.txt
```
#### Launch the application (opens in a resizable window at 92% of your screen resolution):
```
uv run python main.py
```
##### Or 
```
 python main.py
```

## 🎮 Controls

### Match Selection Screen
-   **Select season:** Dropdown (top-right)    
-   **Select match:** Click any row in the match table    
-   **Navigate pages:** `◀` / `▶` buttons at table footer
    

### Match Replay Screen

-   **Play / Pause:** `Space` or HUD ▶️ button    
-   **Next ball / Previous ball:** `→` Arrow / `←` Arrow    
-   **Speed up / Slow down:** HUD `⏩` button (max `4.0×`) / HUD `⏪` button (min `0.5×`)    
-   **Restart:** HUD `⏮` button    
-   **Return to selection:** `Esc` or `← Back` button
    

### View Modes

Switch between views using the sidebar tab selector:
-   **🏏 Field:** Stadium diagram + tactical fielding overlay with live positions    
-   **👥 Teams:** Team rosters, playing XI, and match officials    
-   **🏏 Batting / 🎳 Bowling:** Detailed batting/bowling scorecards    
-   **🏆 Points:** Season standings table + playoff bracket visualization

---