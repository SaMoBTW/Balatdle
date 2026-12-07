# Balatdle

Balatdle is a web-based daily puzzle game where players guess a hidden “joker” from the deck-building video game Balatro. It follows the format of Wordle and similar games like LoLdle and Valdle.

Each day, there is one mystery joker for everyone to solve, and the puzzle resets at a set time.

## How it works

To play, a user types the name of a joker. The game compares that guess to the hidden answer and provides color-coded feedback on several attributes, including:

- rarity
- purchase cost
- effect type
- activation timing
- whether the effect scales
- how the joker is unlocked

A matching attribute turns green, while a partial match turns yellow. For numeric attributes such as cost, an up or down arrow indicates whether the real value is higher or lower.

Players use these clues to narrow down the answer, which usually takes between four and six guesses.

The game also tracks each player’s win streak, generates a spoiler-free result grid that can be shared, and keeps an archive of past puzzles. Since everyone receives the same puzzle each day, players can compare their results with friends.

## Users

The main audience is players of Balatro, along with fans of quick daily guessing games in the Wordle style.

This game works for both:

- dedicated players who can identify obscure jokers from small clues
- newer players who learn the roster as they play

It requires no account and no installation. A user simply opens the page in a browser on a phone or computer and starts playing.

A second group to design for is the returning player, whose streak and statistics are saved between visits without requiring an account.

## Technology and justification

Balatdle is a full-stack web project with three main components: a user interface, a backend service, and a database.

### Frontend

The user interface will be built with React. This lets me build each piece as a reusable component with its own state, which keeps the code organized as the interface grows. React is also common, well documented, and something I already have experience using.

### Backend

The backend will be a REST API written in Python with Flask. Python is easy to use, and this project only needs a few endpoints:

- `GET /api/puzzle` gets the current day’s puzzle, or a past one with `?date=`
- `GET /api/archive` lists the past puzzles
- `GET /api/jokers` lists every joker’s name for the suggestions
- `POST /api/guess` checks a submitted guess on the server
- `POST /api/progress` returns a player’s guesses so far and their statistics

### Database

The database will be PostgreSQL, accessed from Python through the psycopg driver. A relational database fits because the data is structured and connected.

There will be four tables:

- jokers: stores each joker and its attributes
- daily_puzzles: links each date to that day’s answer
- users: stores anonymous player records
- guesses: records each attempt

PostgreSQL works well here because it enforces the relationships between those tables for me. Foreign keys, unique constraints, and value checks are written once in the schema instead of being repeated in application code. It also has real date and boolean types, which the puzzle date and the scaling flag both need.

## Running locally

You need PostgreSQL 17, Python 3.9 or newer, and Node.js 20.19 or newer (for Vite). Get the code by cloning the repository or by downloading the zip from GitHub and unzipping it, then open a terminal in the project folder. Every new terminal below starts in that folder too.

On a Mac with Homebrew, set up the database first:

```bash
brew install postgresql@17
brew services start postgresql@17
createdb balatdle
psql -d balatdle -f schema.sql
```

Then set up the Python side and load the joker roster:

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python seed.py
```

The seed script can be run again at any time. It updates existing jokers instead of adding duplicates, so a balance patch is an edit to `backend/jokers.json` followed by another run. If the patch adds jokers, `.venv/bin/python fetch_sprites.py` downloads their pictures from the Balatro Wiki into `frontend/public/jokers/`.

Next, assign answers to the coming year and start the API. The schedule never changes a date that already has an answer, and no joker repeats within 100 days.

```bash
.venv/bin/python schedule.py
.venv/bin/flask --app app run --port 5001
```

The API runs on port 5001 because macOS uses 5000 for AirPlay. In a second terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

The game is then at http://localhost:5173, and the frontend forwards its `/api` requests to the backend. Both terminals have to stay open while you play.

On a fresh install the archive is empty, since the schedule starts today. Each day that passes adds one puzzle to it.

A database made before streaks were added (US-7) is missing one column. This adds it, and does nothing if it is already there:

```bash
psql -d balatdle -c "ALTER TABLE users ADD COLUMN IF NOT EXISTS last_win_date DATE"
```

To run the tests, which use a separate database, open a new terminal:

```bash
createdb balatdle_test
cd backend
.venv/bin/python test_seed.py
.venv/bin/python test_app.py
.venv/bin/python test_evaluate.py
```

`test_evaluate.py` checks the feedback rules on their own and does not need a database.
