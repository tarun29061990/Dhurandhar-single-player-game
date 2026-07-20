# Find Dhurandhar

A browser-based detective game. Step into the dusty streets of Sector 7, uncover clues, question civilians, and identify the elusive Dhurandhar before time runs out.

## Play

- **[game3d.html](game3d.html)** — 3D edition. Open the file in a browser, or serve the directory and visit it locally:

  ```bash
  python3 -m http.server 8000
  # then open http://localhost:8000/game3d.html
  ```

- **[index.html](index.html)** — original 2D prototype (v2).

No build step or dependencies are required — both are static, self-contained HTML files.

## How to play

- **Movement**: WASD or Arrow keys. On mobile, use the on-screen virtual joystick.
- **Search**: examine crates for clues about Dhurandhar's traits.
- **Interrogate**: question NPCs for leads.
- **Observe**: watch NPC behavior for insight.
- **Confirm**: accuse a suspect once you're certain — wrong accusations carry a penalty.

Match the clues you gather to identify Dhurandhar among the civilians before the timer runs out. Scoring: 1000 base points + 5 pts/second remaining + 50 pts/clue, minus penalties for mistakes.

## Assignments

| Assignment | Suspects | Time | Difficulty |
|---|---|---|---|
| Recruit — Day Patrol | 5 | 45s | Easy |
| Officer — Market Sweep | 8 | 60s | Medium |
| Elite — Night Operations | 12 | 75s | Hard |

## Builds

- `FindDhurandhar.apk` — Android build
- `FindDhurandhar.ipa` — iOS build
- `FindDhurandhar.xcarchive` — Xcode archive used to produce the iOS build
