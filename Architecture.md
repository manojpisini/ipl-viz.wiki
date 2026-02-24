# 🏗️ Architecture

## 🔀 State Management Pattern
The engine follows a **unidirectional data flow** inspired by Redux/Elm:
1. **Event Source**: Cricsheet JSON → immutable `BallEvent` objects
2. **State Store**: `MatchState` — a frozen, slotted dataclass. Never mutated.
3. **Reducer**: `apply_ball(state, event) → new_state` — pure function, no side effects
4. **Timeline**: Controls which event is "current" via seek/play mechanics
5. **Views**: Read `MatchState` + `BallEvent` and render. No write-back.

This architecture makes the entire replay **deterministic and seekable** — you can jump to ball 47 of the second innings and the full match state is reconstructed from scratch.

## 📐 Data Flow Diagram



```text
┌─────────────┐     ┌──────────────┐     ┌───────────────┐
│  Cricsheet  │────▶│  parser.py   │────▶│List[BallEvent]│
│  JSON File  │     │ (transform)  │     │  (immutable)  │
└─────────────┘     └──────────────┘     └───────┬───────┘
                                                 │
                                                 ▼
                                        ┌───────────────┐
                               ┌───────▶│   Timeline    │
                               │        │(seek/play/dt) │
                               │        └───────┬───────┘
                               │                │ current event
                               │                ▼
┌─────────────┐     ┌──────────┴──┐     ┌───────────────┐
│   Stadium   │────▶│  Renderer   │◀────│  reducer.py   │
│ Dimensions  │     │  (60 FPS)   │     │ apply_ball()  │
└─────────────┘     └──────┬──────┘     └───────────────┘
                           │                    │
                           ▼                    ▼
                    ┌─────────────┐     ┌───────────────┐
                    │   Pygame    │     │  MatchState   │
                    │   Display   │     │  (immutable)  │
                    └─────────────┘     └───────────────┘

---