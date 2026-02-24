```markdown
# ⚙️ Configuration & Data

## 📊 Data Source
Match data is sourced from Cricsheet in JSON format, covering 1,170 IPL matches across 18 seasons (2008–2025). Files are stored in `data/ipl_json/`.

## 🌡️ Weather API Configuration
Weather data is fetched from Open-Meteo Archive API and cached to `data/weather_cache.json`. No API key is required as Open-Meteo is free for non-commercial use.
* **Endpoint:** `archive-api.open-meteo.com/v1/archive` (`engine/weather.py`)
* **User-Agent:** `IPLViz/1.0` (`engine/weather.py`)
* **Target hour:** `19:00` local time (index 19)

## UI Configuration Constants
All runtime constants are defined in `main.py::Config`:
* `FPS`: `60` (Target frame rate)
* `BG_COLOR`: `(18, 18, 18)`
* Panel Heights: `HEADER_HEIGHT` (`72`), `P_MATCH` (`260`), `P_GAME` (`240`), `P_VENUE` (`190`), `P_WEATHER` (`240`)

## 🛡️ System Health Metrics
* **Frame Rate:** `60 FPS` (vsync) via `pygame.display.set_mode(vsync=1)`
* **State Mutations:** `0` (immutable) via `@dataclass(frozen=True, slots=True)`
* **Memory per Event:** Minimized (`slots=True` eliminates `__dict__` overhead)
* **Network Calls:** `1 per venue/date` (JSON file cache)