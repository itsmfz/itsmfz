<img src="docs/assets/banner.svg" alt="Mohammed Fawwaaz · Computer engineer based in Los Angeles" width="100%">

<p align="center">
  <a href="https://itsmfz.github.io/itsmfz/"><b>Portfolio</b></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/mfawwaaz/"><b>LinkedIn</b></a> &nbsp; / &nbsp;
  <a href="#on-the-record">Projects</a> &nbsp; / &nbsp;
  <a href="#bonus-track">Play a puzzle</a> &nbsp; / &nbsp;
  <a href="https://github.com/itsmfz?tab=repositories">Repos</a>
</p>

I'm a computer engineer based in Los Angeles. I build real-time applications, predictive models and embedded systems. My work ranges from tracking live scores on Android TV to turning laser scans into measurable cross sections.

<picture><source media="(max-width: 720px)" srcset="https://raw.githubusercontent.com/itsmfz/itsmfz/main/docs/assets/mix-phone.svg"><img src="docs/assets/mix.svg" alt="Source mix across 8 projects. JavaScript 63, Java 37, Python 21, TypeScript 20, Swift 18, HTML 3, CSS 3." width="100%"></picture>

<details>
<summary>How I counted the 165 files</summary>

Each mark represents one file. This is a snapshot of 8 projects on December 14, 2026. TypeScript includes TSX and JavaScript includes JSX. I counted the seven language groups shown, including tests and excluding bundled libraries, forks and this profile. Each file has the same weight, regardless of length.

[Fantasy Scorebug](https://github.com/itsmfz/fantasy-scorebug) · [FPL Analytics](https://github.com/itsmfz/fpl-analytics) · [OpenTicker](https://github.com/itsmfz/openticker) · [Chess Openings](https://github.com/itsmfz/chess-openings-macos) · [World Cup 2026](https://github.com/itsmfz/worldcup2026) · [UltraSense](https://github.com/itsmfz/UltraSense) · [Point Cloud](https://github.com/itsmfz/PointCloud) · [LiDAR](https://github.com/itsmfz/LiDAR)

</details>

## On the record

<a href="https://github.com/itsmfz/fantasy-scorebug"><picture><source media="(max-width: 720px)" srcset="https://raw.githubusercontent.com/itsmfz/itsmfz/main/docs/assets/scorebug-phone.svg"><img src="docs/assets/scorebug.svg" width="100%" alt="Fantasy Scorebug · Android TV and Fire TV. 42 tests across 7 classes. Providers 16, play feed 13, scoring 5, UI and model 8."></picture></a>

**What happens if you turn on the TV at halftime?** The overlay takes the first score as its starting point. You see the current matchup immediately, and only new plays trigger alerts.

[Download the APK](https://github.com/itsmfz/fantasy-scorebug/releases/latest) · [Architecture](https://github.com/itsmfz/fantasy-scorebug/blob/main/docs/ARCHITECTURE.md) · [Browse the tests](https://github.com/itsmfz/fantasy-scorebug/tree/main/app/src/test/java/com/fantasyoverlay/tv)

<details>
<summary>See the overlay in demo mode</summary>

<img src="https://raw.githubusercontent.com/itsmfz/fantasy-scorebug/main/docs/assets/scorebug-live.png" alt="Fantasy matchup, starters and a scoring alert over a football broadcast in demo mode" width="100%">

Enter <code>demo</code> as the username to try it without a league. The [play monitor](https://github.com/itsmfz/fantasy-scorebug/blob/main/app/src/main/java/com/fantasyoverlay/tv/plays/PlayMonitor.java) skips ambiguous player matches so the wrong starter doesn't get the credit.

</details>

<br>

<a href="https://github.com/itsmfz/fpl-analytics"><picture><source media="(max-width: 720px)" srcset="https://raw.githubusercontent.com/itsmfz/itsmfz/main/docs/assets/fpl-phone.svg"><img src="docs/assets/fpl.svg" width="100%" alt="FPL Analytics · Top XGBoost feature importances in the saved model. Recent minutes 13.8%, value 7.1%, form 7.0%."></picture></a>

**Who makes the cut with £100m to spend?** XGBoost estimates points. A separate optimizer picks 15 players, fills every position and limits the squad to three players per club.

[Explore the project](https://github.com/itsmfz/fpl-analytics) · [Model inputs](https://github.com/itsmfz/fpl-analytics/blob/main/backend/models/feature_importance.json) · [Squad optimizer](https://github.com/itsmfz/fpl-analytics/blob/main/backend/models/optimizer.py)

<details>
<summary>Why do minutes rank above form?</summary>

In this fitted model, a player's average minutes over the previous three gameweeks had the largest feature importance. A regular starter gets more opportunities to earn points, but this chart alone can't establish why the model favored that input. The percentages measure how the model uses its inputs. They don't measure prediction accuracy.

</details>

<br>

<a href="https://github.com/itsmfz/openticker"><picture><source media="(max-width: 720px)" srcset="https://raw.githubusercontent.com/itsmfz/itsmfz/main/docs/assets/ticker-phone.svg"><img src="docs/assets/ticker.svg" width="100%" alt="OpenTicker · The simulated AAPL P/E ratio of 34.8 appears as Price Score in Simple mode."></picture></a>

**How much jargon does one number need?** In Pro mode, type `AAPL EQ`. Switch to Simple mode and the same sample data comes with an explanation of what the price means relative to earnings.

[Run OpenTicker](https://github.com/itsmfz/openticker#quick-start) · [User manual](https://github.com/itsmfz/openticker/blob/main/MANUAL.md) · [Renderer](https://github.com/itsmfz/openticker/blob/main/terminal.html)

### Chess Openings Trainer

[![Chess Openings Trainer for macOS](docs/chess.svg)](https://github.com/itsmfz/chess-openings-macos)

Study the Italian Game, Queen’s Gambit and English Opening in SwiftUI. Replay each line from memory and revisit missed moves with [spaced repetition](https://github.com/itsmfz/chess-openings-macos/blob/main/ChessOpeningsTrainer/Models/SpacedRepetition.swift).

### Simulation and sensor systems

[![World Cup 2026 tournament simulator](docs/world.svg)](https://github.com/itsmfz/worldcup2026)

Change a squad, run a [Monte Carlo simulation](https://github.com/itsmfz/worldcup2026/blob/master/server/engine/monte-carlo.js) and follow the results from 72 group matches through a 32-team knockout bracket.

| Project | Engineering focus | Explore |
| --- | --- | --- |
| [UltraSense](https://github.com/itsmfz/UltraSense) | Detect changes in water level between one-second samples using a Raspberry Pi and an ultrasonic sensor. | [Capture loop](https://github.com/itsmfz/UltraSense/blob/main/algo.py) |
| [LiDAR Capture](https://github.com/itsmfz/LiDAR) | Record a laser sweep alongside motion readings. | [Sample data](https://github.com/itsmfz/LiDAR/tree/main/Data) |
| [Point Cloud](https://github.com/itsmfz/PointCloud) | Interpolate scan readings and construct a polygon from cross sections. | [Processing stages](https://github.com/itsmfz/PointCloud/tree/main/Code) |

<details>
<summary>View the polygon generated from a laser scan</summary>

![Point Cloud output](https://raw.githubusercontent.com/itsmfz/PointCloud/main/polygon_plot.png)

</details>

## Bonus track

**Which route gets you to the finish?** The numbers are heights. You can climb **3 units per move**. Descending stores up to **4 units of momentum**. Stored momentum raises your climbing limit. Each unit you climb spends one unit of momentum until it runs out. Start with none.

<picture><source media="(max-width: 720px)" srcset="https://raw.githubusercontent.com/itsmfz/itsmfz/main/docs/assets/puzzle-phone.svg"><img src="docs/assets/puzzle.svg" alt="Route A goes from 8 to 10 to 14. Route B goes from 8 to 5 to 11 to 14." width="100%"></picture>

<details>
<summary><b>A</b> &nbsp; The two-move route</summary>

The climb from 8 to 10 is legal, but earns no momentum. The last climb costs 4 and you only have 3. Try the lower route.

</details>

<details>
<summary><b>B</b> &nbsp; The route with a descent</summary>

**You made it.** Dropping from 8 to 5 banks 3 units. That's exactly enough to climb 6 units to 11 with your usual allowance of 3. The final climb to 14 takes just the regular allowance.

This is why a graph search tracks momentum as well as location. Two paths to the same place can leave you with different moves available.

</details>

---

<p align="center"><b>Mohammed Fawwaaz</b> &nbsp; / &nbsp; Los Angeles &nbsp; / &nbsp; <a href="https://www.linkedin.com/in/mfawwaaz/">LinkedIn</a> &nbsp; / &nbsp; <a href="https://twitter.com/Itsmfawwaaz">X</a></p>
