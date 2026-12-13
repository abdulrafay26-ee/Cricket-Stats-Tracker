# Cricket-Stats-Tracker

A responsive, browser-based cricket match scorecard and player statistics tracker built for managing matches up to 20 overs per innings and up to 16 players per team.

## Live Demo
- **Live Site:** https://abdulrafay26-ee.github.io/Cricket-Stats-Tracker/

---

## 1. Project Planning
### Problem Statement
Manual paper scorekeeping during cricket matches often causes errors in strike rates, run rates, bowling economies, and wicket totals, while making it difficult to organize batting orders or track player roles dynamically.

### Objectives & Scope
- Provide a clean browser interface to configure Team 1 and Team 2 names, match overs (1–20), and match status.
- Support manual squad entry for up to 16 players per team with role labels (`Batter`, `Bowler`, `All-Rounder`).
- Enforce cricket scorecard rules such as a maximum of 10 wickets per innings, valid over decimals (`.0` to `.5`), and role-based bowler selection.
- Automatically calculate live match stats including runs, balls, strike rate, run rate, bowling overs, wickets conceded, bowling economy, top batter, top bowler, and match result.
- Persist match setup, squads, and stats locally in the browser using `localStorage` with a reset option.

### Development Milestones
1. **Requirement Analysis & UI Layout:** Designed summary cards, match setup controls, dual-innings scorecards, and match result banner.
2. **Squad & Role Management:** Built player addition for up to 16 players per team, role tags, inline role updates, deletion, and undo-delete support.
3. **Scorecard & Drag-and-Drop Logic:** Created batting and bowling tables with drag-and-drop batting order rearrangement.
4. **Validation, Calculations & Persistence:** Added input validation, live strike rate / run rate / economy formulas, and `localStorage` saving.
5. **Testing & Deployment:** Tested match scenarios and published the app on GitHub Pages.

---

## 2. System Design & Architecture
### System Overview
The application is built as a client-side web application inside `index.html` using HTML5, CSS3, and vanilla JavaScript.

### Data Model & State Management
- **Match State:** Stores team names, overs limit, and current match status.
- **Squad & Player Stats State:** Tracks each player's team, role (`Batter`, `Bowler`, `All-Rounder`), batting status/dismissal, runs, balls faced, bowling selection, bowling style, overs bowled, runs conceded, and wickets taken.
- **Undo Stack:** Keeps recently removed squad members so accidental deletions can be undone.
- **Persistence Layer (`localStorage`):** Saves and restores match data automatically across page refreshes.

### Core Processing Flow
1. **User Input:** Team/overs setup, player entries, score updates, and drag-and-drop reordering trigger UI event handlers.
2. **Validation:** Checks non-negative values, caps wickets at 10 per innings, validates over ball counts (`.0`–`.5`), and restricts bowling selections to `Bowler` and `All-Rounder` players.
3. **Calculations:** Computes strike rate, run rate, bowling economy, top performers, and match outcome.
4. **DOM Rendering:** Updates scorecards, summary metrics, and badges dynamically.

---

## 3. Key Features
- **Custom Match Setup:** Configure both teams, overs limit (up to 20 overs), and match status.
- **16-Player Squads & Roles:** Add up to 16 players per team with `Batter`, `Bowler`, and `All-Rounder` tags plus undo support.
- **Batting & Bowling Scorecards:** Track dismissals, reorder batters via drag-and-drop, filter bowlers by role, and view live strike rate, run rate, and economy.
- **Live Match Summary & Persistence:** Automatically highlights top batter/bowler, shows match result, and saves state in `localStorage`.

---

## 4. How to Run Locally
1. Clone or download the repository:
   ```bash
   git clone [https://github.com/abdulrafay26-ee/Cricket-Stats-Tracker.git](https://github.com/abdulrafay26-ee/Cricket-Stats-Tracker.git)
