# Basketball Statistics Tracker

**MATLAB | Software engineering | Sports analytics**

> **Academic achievement:** 100% project mark (reported by the project author).

## Overview

A MATLAB application designed around the practical workflow of a basketball statistician. It records game events as they occur, maintains player statistics for two teams and presents live box scores through a graphical window. On-demand reports and CSV export turn recorded events into useful analytical output.

## Features

- Register players by team, jersey number and name.
- Record made and missed shots, rebounds, assists, steals, blocks and turnovers using validated command-line input.
- Maintain an event history and undo the most recent action.
- Automatically update shooting percentages, points and player efficiency.
- Display live team and player box scores in a MATLAB GUI.
- Produce reports identifying top scorers, field-goal percentage leaders, turnover leaders and an efficiency-based MVP.
- Export both teams' box scores as CSV files.

## Application workflow

```mermaid
flowchart TD
    A[Register team rosters] --> B[Enter game event]
    B --> C[Validate team, player and event]
    C --> D[Update player statistics]
    D --> E[Recalculate percentages and efficiency]
    E --> F[Refresh live box scores]
    F --> B
    F --> G[On-demand report or CSV export]
    F --> H[Undo last event]
    H --> E
```

The application separates event-entry commands from graphical output. Input is entered through the MATLAB command window; the GUI displays and updates the two box-score tables. Undo reverses the latest recorded event and refreshes calculated statistics.

## Software design

| Component | Responsibility |
|---|---|
| `basketballStatTracker.m` | Roster setup, event validation, command loop, reporting and export |
| `updateStat.m` | Apply a statistical event and recalculate metrics |
| `reverseStat.m` | Reverse a recorded event and recalculate metrics |
| `displayBoxScore.m` / `printTeamBoxScore.m` | Console box-score presentation |
| `updateBoxScoreGUI.m` | Create and update graphical box-score tables |
| `sanitizeTableForGUI.m` | Prepare MATLAB table values for GUI display |

## Testing and limitations

The original project documentation describes testing with simulated game events, checking statistic updates, undo behaviour, calculated metrics and GUI presentation. The author reports receiving 100% for this project; no official mark sheet was supplied. The implementation was inspected but not executed in MATLAB during portfolio preparation.

Future enhancements could include persistent multi-game storage, richer visualisation, improved input ergonomics and season-level analytics.

## Scope

This is a documentation-only portfolio showcase. The original MATLAB coursework source is kept private pending publication permission. No actual player records or third-party assets are included. Original course attribution should be retained where applicable.

**Ahmed Al-Nawasany** · Computer Science · Artificial Intelligence
