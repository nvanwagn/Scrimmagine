# Scrimmagine
*Built in 8 hours at the Indy Init Hackathon (Nov 2026) by Jai Barath and Nick Van Wagner*

<img width="650" alt="scrimmagine" src="https://github.com/user-attachments/assets/d361c521-0829-43a5-8fbf-07366fd7411d" />

Call the plays at the biggest moments of real NFL games. Each day brings 6 scenarios: the final one-possession drive of a close 2024 or 2025 game. You pick run, short pass, deep pass, punt or field goal on every snap. Each call is simulated by sampling a real NFL play from the same situation, and you're scored against the real coach's drive using win probability added (WPA). An AI broadcast booth (Claude) reacts to every call, with offline template lines when no API key is set.

## How we built it

We used AI-assisted development with Claude Code for the backend and Claude Design for the UI. Before writing any code, we planned the system with UML (overview, class and sequence diagrams) and a design doc, so the AI tools were implementing a defined architecture. That gave the code clear boundaries between data loading, the win probability model, the play simulator, scenario selection and the API layer, with a pytest suite covering the simulator, turning-point finder and commentary fallback. After that, we kept iterating through system and acceptance testing, playing full drives end to end and refining the game based on what we found.

Our win probability model, trained on nflverse play-by-play, lands within 0.043 of nflverse's own WP on average across 113 held-out games.

## Tech stack

- **Backend:** Python 3.13, FastAPI, Uvicorn, Pydantic
- **Data and modeling:** pandas, PyArrow, scikit-learn, joblib, nflverse play-by-play (via nflreadpy)
- **AI:** Anthropic Claude API for live broadcast commentary and scenario intros
- **Frontend:** vanilla HTML, CSS and JavaScript with pixel-art sprites and sound effects
- **Testing and deployment:** pytest, Docker

**Try it:** run it locally with Docker in two commands, see [Run with Docker](#run-with-docker-from-the-repo-root).

## Repo layout

| Path | What it is |
|---|---|
| `backend/` | FastAPI server: play simulator, win probability model, turning-point finder, Claude commentary |
| `backend/scripts/` | One-off data scripts: download play-by-play, train the WP model, build the day's scenarios |
| `backend/data/` | Generated data (git-ignored): `pbp.parquet`, `wp_model.joblib` (and `scenarios.json` if you preview a day) |
| `backend/tests/` | pytest suite |
| `frontend/` | Plain HTML/CSS/JS game client, served by the backend at `/` |
| `sprites/`, `sound-effects/` | Pixel-art sprites and sounds, served at `/sprites` and `/sound-effects` |
| `scrimmagine-mockups/` | UI mockups |
| `Dockerfile` | One image with the backend, the frontend and pre-built data |
| `Scrimmagine Design Doc.pdf` | Design document |

There is no database: the server loads the play-by-play parquet and the WP model into memory once at startup. Each day's 6 scenarios are picked from that data automatically (see below).

## Requirements

- Python 3.13 (the version it was built and tested on)
- Internet access for the first data download (nflverse). Afterwards the game runs fully offline.
- Optional: an Anthropic API key for AI commentary and scenario intros

## Setup (Windows PowerShell)

All commands from here on run from the `backend/` folder, inside its virtual environment.

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env      # optional: add ANTHROPIC_API_KEY and CLAUDE_MODEL
```

macOS/Linux: `source .venv/bin/activate` and `cp .env.example .env`.

Without a key the game still works fully, because commentary and intros fall back to template lines.
`backend/.env` is read at startup; real environment variables take precedence over it.

## Build the data (from `backend/`, run in this order)

```powershell
python -m scripts.download_data     # 1. fetch 2024+2025 pbp, trim columns -> data/pbp.parquet (~1 min)
python -m scripts.train_wp          # 2. train + sanity-check + save data/wp_model.joblib (~30 s)
python -m scripts.build_scenarios   # optional: preview today's 6 -> data/scenarios.json
python -m pytest                    # optional: run the tests
```

Steps 1 and 2 only need to run once. You don't need to rebuild scenarios: the server picks a new set of 6 every day by itself, at midnight US Eastern (EST/EDT), so everyone gets the same 6 on the same day. `build_scenarios` just previews a day's set (`--date YYYY-MM-DD`) without starting the server.

Last sanity check: our WP vs nflverse `wp` on 113 held-out games, mean absolute difference **0.043**.

## Play it on localhost

The FastAPI server also serves the game itself (`frontend/` at `/`, plus `/sprites` and `/sound-effects`), so one command runs everything.

1. Do the setup and build the data above once. `backend/data/` should contain `pbp.parquet` and `wp_model.joblib`.
2. From `backend/`, start the server with the venv's Python:

   ```powershell
   python -m uvicorn app.main:app --port 8000
   ```

   Wait for `Application startup complete.` (loading the data takes a few seconds). Add `--reload` while you are editing backend code.
3. Open **http://localhost:8000** in a browser and pick one of today's scenarios, or try endless mode.
4. Stop the server with `Ctrl+C`.

Troubleshooting:

- **numpy `RuntimeWarning`s on startup** (`invalid value encountered in exp2`): the server is running on your system Python, not the venv. Activate `.venv` and use `python -m uvicorn`, or run `.venv\Scripts\python.exe -m uvicorn app.main:app --port 8000`.
- **"Couldn't load today's scenarios"**: the server isn't running, or it couldn't start because `backend/data/pbp.parquet` is missing. Run the data steps above, then restart the server.
- **Port 8000 already in use**: run `python -m uvicorn app.main:app --port 8001` and open http://localhost:8001.
- **Open the game through the server, not a static file server** like VS Code Live Server. The frontend calls `/api/...` on the origin it was loaded from.
- **No AI commentary**: without `ANTHROPIC_API_KEY` and `CLAUDE_MODEL` in `backend/.env`, the booth uses template lines. That's expected.
- **No player names on the field or in the booth**: `backend/data/pbp.parquet` predates the name columns. Rerun `python -m scripts.download_data` and restart the server.

## Run with Docker (from the repo root)

The image builds the data during the build, so the container needs no setup:

```powershell
docker build -t scrimmagine --build-arg DATA_DATE=2026-11-07 .
docker run --rm -p 8000:8000 scrimmagine
```

Then open http://localhost:8000. The daily set changes on its own; `DATA_DATE` only forces a fresh data download when you rebuild. Scenario intros built inside the image use templates because no API key is available at build time. To get live commentary, add `-e ANTHROPIC_API_KEY=... -e CLAUDE_MODEL=...` to `docker run`.

## Endpoints

| Method | Path | Body / params | Returns |
|---|---|---|---|
| GET | `/api/scenarios` | none | today's 6 `Scenario`s (same for everyone; new at midnight ET) |
| GET | `/api/games` | `season`, `team` (optional) | `Game` list (teams, week, final score) |
| GET | `/api/games/{game_id}/turning-points` | `limit` (default 5) | `Scenario` list for that game |
| GET | `/api/endless/next` | none | a random `Scenario` for endless mode |
| POST | `/api/call-odds` | `state` | `OddsResponse`: `wp_before` and, per call, success / TD / turnover chance, avg yards, expected WP and WPA |
| POST | `/api/simulate` | `state`, `call`, `scenario_id` (optional: daily games, predetermined outcome) | `SimulateResponse` |
| POST | `/api/commentary` | `state_before`, `call`, `result`, `wp_before`, `wp_after`, `players` (optional) | `Commentary` |

Interactive docs: http://localhost:8000/docs. Sprites: http://localhost:8000/sprites/crimson_ready.png

All WP values in `SimulateResponse` are from the **original offense's** point of view, even after possession flips.

## curl examples (Git Bash / macOS / Linux; in PowerShell use `curl.exe` and put the JSON in a file with `--data @file.json`)

```bash
curl http://localhost:8000/api/scenarios

curl "http://localhost:8000/api/games?season=2025&team=KC"

curl "http://localhost:8000/api/games/2025_12_PHI_DAL/turning-points?limit=5"

curl -X POST http://localhost:8000/api/simulate -H "Content-Type: application/json" -d '{
  "state": {"offense":"DAL","defense":"PHI","offense_score":21,"defense_score":21,"quarter":4,
            "seconds_left_in_game":325,"down":4,"distance":13,"yardline_100":60,
            "offense_timeouts":3,"defense_timeouts":3},
  "call": "punt"}'

curl -X POST http://localhost:8000/api/commentary -H "Content-Type: application/json" -d '{
  "state_before": {"offense":"DAL","defense":"PHI","offense_score":21,"defense_score":21,"quarter":4,
                   "seconds_left_in_game":325,"down":4,"distance":13,"yardline_100":60,
                   "offense_timeouts":3,"defense_timeouts":3},
  "call": "punt",
  "result": {"call":"punt","yards":50,"outcome":"punt",
             "description":"Punt, net 50 yards. PHI takes over at their own 10.","sampled_play_id":3323},
  "wp_before": 0.5257, "wp_after": 0.4053}'
```

## Design decisions and simplifications

- **Clock:** 30 s for a run, completion or sack (15 s in the last 2 minutes of a half); 6 s for an incompletion, interception or kick, at any time.
- **Scoring:** touchdowns are worth 7 (extra point assumed). After any score, the receiving team starts at its own 30.
- **Safety:** the API has no `safety` outcome, so it is reported as `turnover` with "SAFETY!" in the description. The defense gets 2 points and receives at its own 40.
- **Punts:** net yards come from where the receiving team's next real snap started (nflverse `yards_gained` is 0 on punts).
- **Passes:** sacks have no pass length, so they are mixed into both the short and deep pools at their real rate in the bucket.
- **Field goals:** the attempt distance is yardline_100 + 17. A real kick is sampled from within 3 yards of that distance (or from the 30 nearest kicks if there are too few). A miss gives the ball back at the spot of the kick, or the 20, whichever is better for the defense.
- **Thin buckets:** when a bucket has fewer than 30 plays, drop the field zone, then merge neighbouring distance buckets, then fall back to all plays on that down, then the whole pool. `/api/simulate` always returns a result.
- **Claude calls:** 3 s timeout, no retries, capped at 30 a minute. On any failure we use template text. Commentary is cached for repeated situations.
- **Endless mode:** a touchdown, or a field goal that ties the game or takes the lead, keeps the run going.
- **Daily game:** like a daily puzzle, everyone plays the same 6 under the same conditions. A call's outcome is predetermined by the scenario, the exact situation and the call (a seeded draw from the same real-play pool), so two players who make the same call in the same spot get the same play. Each scenario gets one attempt: every call is saved in the browser the moment it's made, leaving mid-drive resumes there, and a finished drive can't be replayed. Your daily score is the sum of the six 0-100 scores. Endless mode stays random.
- **Odds:** for each call, every real play it could draw (the same groups and sack rate the simulator samples from, up to 250 per group) is applied to the current state and scored by the WP model. Success is a first down or touchdown (a made kick for field goals). The call buttons show the chances; expected WPA stays hidden until after the snap.
- **Grade:** 60% decisions + 40% result. Each call earns full decision credit if its expected WP matches the best legal call's, falling to zero at 5 points below it. The result is your drive's actual WPA: 50 for no change, 100 at +20 points or a locked-up win, 0 at -20. The real coach's WPA is shown for comparison but doesn't set the grade.
