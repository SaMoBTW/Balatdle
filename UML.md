# Balatdle UML diagrams (final)

These are the final diagrams for Balatdle, drawn from the finished code rather than from the first design. All ten user stories in [Requirements.md](Requirements.md) are built, and the diagrams show the modules, functions, components and tables that exist in the repository. The PlantUML source for each diagram sits next to its images in `uml-diagrams/`, and they all share one style file, `uml-diagrams/style.iuml`.

## How to run the application

The full steps, with every command, are in the "Running locally" section of [readme.md](readme.md). In short:

1. Install PostgreSQL 17, Python 3.9 or newer, and Node.js 20.19 or newer. Download the project zip from GitHub, unzip it, and open a terminal in the project folder.
2. Create the database and its tables with `createdb balatdle` and `psql -d balatdle -f schema.sql`.
3. In `backend/`, make a virtual environment with `python3 -m venv .venv`, install the packages with `.venv/bin/pip install -r requirements.txt`, then load the jokers with `.venv/bin/python seed.py` and pick a year of answers with `.venv/bin/python schedule.py`.
4. Start the API with `.venv/bin/flask --app app run --port 5001` and leave that terminal open.
5. In a second terminal, go to `frontend/` and run `npm install` and then `npm run dev`.
6. Open http://localhost:5173 in a browser and play.

The tests run from `backend/` after `createdb balatdle_test`, with `.venv/bin/python test_seed.py`, `test_app.py` and `test_evaluate.py`.

## Where each user story lives

| Story | What it does | Main code | Checked by |
|---|---|---|---|
| US-1 | Load the joker roster | `seed.py`, `jokers.json` | `test_seed.py` |
| US-2 | Serve today's puzzle | `today()`, `puzzle()` in `app.py`, `schedule.py` | `test_app.py` |
| US-3 | Submit a guess by name | `guess()`, `roster()`, `JokerPicker` | `test_app.py` |
| US-4 | Feedback on every attribute | `evaluate.py`, `GuessCard` | `test_evaluate.py`, `test_app.py` |
| US-5 | End the round on a win | `result()`, the result card in `App` | `test_app.py` |
| US-6 | Pick up where I left off | `progress()`, `playerToken()` | `test_app.py` |
| US-7 | Streak and statistics | `record_round()`, `stats()`, `Stats` panel | `test_app.py` |
| US-8 | Share without spoiling | `shareText()`, `Share` | checked in the browser |
| US-9 | Archive of past puzzles | `archive()`, `puzzle_day()`, Archive panel | `test_app.py` |
| US-10 | How to play | `Rules` panel | checked in the browser |
| NFR-3 | Rate limit on guesses | `too_fast()` | `test_app.py` |

## 1. Use-case diagram

The system boundary is the rectangle labeled Balatdle, and everything inside it is behavior the software provides. The three actors sit outside the boundary because they are not part of the system.

### Actors

Player is anyone playing the game. There is no account, so every player is anonymous and is recognized only by a token stored in their browser.

Administrator is me in practice. This actor loads the joker roster and decides which joker is the answer on which date, and a player can reach neither of those.

Clock is a time actor. UML allows an actor that is not a person when something outside the system triggers behavior, and the daily rollover at 00:00 UTC is set off by the time of day. In the code there is no timer. `today()` reads the clock on every request, so the new puzzle is live the moment the date changes.

### Use cases

Play Daily Puzzle is the main use case, where the player opens the game and works on today's joker. A round ends on a win or after 8 guesses. It has two extension points, "round over" and "any time", which are where the two extending use cases attach.

Play Archived Puzzle runs the same loop against a date that has already passed, so a player can catch up on a day they missed, and the result does not change their stats or streak.

Submit Guess is one attempt, where the player names a joker and the system records it and returns feedback.

Validate Joker Name is the check the server runs against the roster before anything else. A name that is not a real joker is rejected without counting as an attempt.

Evaluate Guess compares the guessed joker to the answer across all six attributes and builds the feedback. This happens on the server, so the answer never reaches the browser before the round is over.

Identify Returning Player looks up the token from the browser and finds the matching player record, or creates one on a first visit. That is what lets streaks and progress survive without an account.

View Statistics shows the player their games played, games won, win percentage, current streak and longest streak.

Share Result copies a spoiler-free grid of the player's round so they can paste it somewhere else.

View Rules opens the panel explaining the six attributes and what each feedback color means.

Seed Joker Roster is the administrator loading the joker data from `jokers.json` into the database, and nothing else works until this has been done once.

Schedule Daily Puzzle is the administrator assigning jokers to future dates, so the answer for a given day is decided in advance rather than picked at midnight.

Advance to Next Puzzle closes the current puzzle at 00:00 UTC and makes the next date active.

### Relationships

An `<<include>>` means the base use case always performs the included one, with no condition attached.

- Play Daily Puzzle includes Submit Guess, since guessing is the whole of a round.
- Play Archived Puzzle includes Submit Guess, because both ways of playing run the same guessing code, and factoring it out is the reason to use an include here instead of drawing the same steps twice.
- Submit Guess includes Validate Joker Name, so every guess is checked against the roster with no path that skips it.
- Submit Guess includes Evaluate Guess, since the feedback is the point of making a guess.
- Play Daily Puzzle, Play Archived Puzzle and View Statistics each include Identify Returning Player, because all three read or write records that belong to one player, and the system has to know whose records they are first.

An `<<extend>>` means the extending use case adds behavior to the base only under some condition, and the base is complete without it.

- Share Result extends Play Daily Puzzle at the "round over" extension point. The share grid only exists once the round has ended in a win or a loss, which is why this cannot be an include.
- View Rules extends Play Daily Puzzle at the "any time" extension point, since a player can open the rules whenever they want, or never, and the round still works.

The two extending use cases have no line of their own to the Player actor, because the player reaches them through Play Daily Puzzle, the use case they extend.

![Balatdle use-case diagram](uml-diagrams/use-case/use-case.svg)

## 2. Sequence diagram

This diagram covers Submit Guess, the use case that the rest of the application is built around. It follows the real calls in `frontend/src/App.jsx` and `backend/app.py`.

### Participants

The Player is the actor. JokerPicker and App are React components running in the browser. `app.py` is the Flask API, `evaluate.py` holds the comparison rules, and PostgreSQL is the database, drawn with the database symbol. There is no separate repository class in the final code, so `app.py` sends its SQL to the database directly through `db.connect()`.

### Message types

Solid arrows with filled heads are calls where the caller waits for an answer, and dashed arrows are the answers coming back. An arrow from a participant back to itself is a self-call. JokerPicker uses one to filter the roster in memory for the suggestions, `app.py` uses them for its helper functions, and `evaluate.py` uses one per attribute. The vertical bars are activation bars, showing when each participant is doing work.

### Interaction fragments

The outer `alt` has three branches. The first is the rate limit from NFR-3: a token that has made 5 attempts in the last 10 seconds gets a 429 and nothing else happens. The second is a name that is not a joker, which gets a 400. The roster is cached in memory, so that check never touches the database. The third branch is a real joker.

In that branch the API reads the day's answer, finds or creates the player from the browser token (the Identify Returning Player use case), and then runs three checks against the guesses table. An inner `alt` returns a 409 if the round is already over, the 8 guesses are used up, or the joker was already guessed. Otherwise the guess is saved and `compare()` runs, with a `loop` that rates each of the six attributes.

An `opt` fragment then updates the player's record, but only when the round has just ended and the date is today. That is how an archive round leaves the streak alone. The note on the reply marks that the answer's name only goes back to the browser once the round is over, which is NFR-1.

The last `alt`, back in the browser, either adds the new guess card or shows the error message.

![Balatdle sequence diagram](uml-diagrams/sequence/sequence.svg)

## 3. Class diagram: backend

The backend is plain Python modules rather than classes, so each module is drawn as a class with the `<<module>>` stereotype. Its constants are the attributes and its functions are the operations. The five Flask endpoints are listed under their own heading inside `app`.

### Modules

`app` is the API. Besides the endpoints it holds the helpers they share: `today()` for the UTC date, `puzzle_day()` to accept an archive date and refuse future ones, `too_fast()` for the rate limit, `roster()` which loads the jokers once and caches them, `player_id()` to find or create a player, `result()` to build the reply for one guess, and `stats()` and `record_round()` for US-7.

`evaluate` holds the feedback rules and nothing else. It never touches the database, which is what lets `test_evaluate.py` check every partial-match rule on its own.

`db` has one function, `connect()`, so the database address is set in one place. `seed`, `schedule` and `fetch_sprites` are the administrator's scripts. They run by hand from a terminal and are not part of the running API.

### Data sent to the browser

The `<<dataType>>` classes are the JSON shapes the API returns. A GuessResult is made of exactly 6 AttributeFeedback parts, one per attribute, drawn as composition because a part means nothing outside its result. `answer` and `stats` are marked `[0..1]` because they are only sent when the round is over. MatchLevel and CostDirection are enumerations. MatchLevel has exactly three values, which is what makes green, yellow and gray the complete set of outcomes for an attribute.

### Tables

The four `<<table>>` classes match `schema.sql`. The lines between them are the foreign keys, with their cardinality.

| Relationship | Cardinality | Meaning |
|---|---|---|
| daily_puzzles to jokers (answer) | 0..* to 1 | One joker can be the answer on many dates, and a date has exactly one answer. |
| guesses to users (made by) | 0..* to 1 | A new player has no guesses yet, which is why the lower bound is zero. |
| guesses to daily_puzzles (for) | 0..* to 1 | Every guess belongs to exactly one puzzle date. |
| guesses to jokers (guessed) | 0..* to 1 | A joker can be guessed any number of times, including never. |
| GuessResult to AttributeFeedback | 1 to 6 | Composition, one part per compared attribute. |
| GuessResult to Stats | 1 to 0..1 | Stats ride along only on the guess that ends the round. |

The dashed arrows are dependencies, where one module calls another or reads or writes a table without holding on to it.

![Balatdle backend class diagram](uml-diagrams/class-backend/class-backend.svg)

## 4. Class diagram: frontend

The frontend is one React app in `frontend/src/App.jsx`. Each function component is drawn as a class with the `<<component>>` stereotype. Its props are public attributes (`+`), its state is private (`-`), and its event handlers are its operations.

App owns everything on the page, so the lines from App are composition: one Swirl background, one JokerPicker, up to 8 GuessCards, the three pop-up Panels (How to play, Stats and Archive) and a Share block once the round is over. A Panel is the native `<dialog>` element wrapped once and reused, and it holds the Rules, the Stats, or the list of past puzzles. That is drawn as aggregation, because the content is passed in as children instead of being created by the panel.

The `<<utility>>` box gathers the plain functions the components share, such as `playerToken()` for the anonymous token, `getJson()` for API calls and `shareText()` for the share grid. The `<<boundary>>` box is the Flask API from the backend diagram, which App reaches over HTTP.

![Balatdle frontend class diagram](uml-diagrams/class-frontend/class-frontend.svg)
