# Balatdle database design

Four tables in PostgreSQL. All subject to change as I work through the application.

## Entity relationship diagram

```mermaid
erDiagram
    JOKERS ||--o{ DAILY_PUZZLES : "is the answer for"
    JOKERS ||--o{ GUESSES : "is guessed as"
    DAILY_PUZZLES ||--o{ GUESSES : "receives"
    USERS ||--o{ GUESSES : "makes"

    JOKERS {
        INTEGER id PK
        TEXT    name UK
        TEXT    rarity
        INTEGER cost
        TEXT    effect_type
        TEXT    activation
        BOOLEAN scales
        TEXT    unlock_method
        TEXT    effect
    }
    DAILY_PUZZLES {
        DATE    puzzle_date PK
        INTEGER joker_id FK
    }
    USERS {
        INTEGER     id PK
        TEXT        token UK
        TIMESTAMPTZ created_at
        INTEGER     current_streak
        INTEGER     max_streak
        INTEGER     games_played
        INTEGER     games_won
        DATE        last_win_date
    }
    GUESSES {
        INTEGER     id PK
        INTEGER     user_id FK
        DATE        puzzle_date FK
        INTEGER     joker_id FK
        INTEGER     guess_number
        BOOLEAN     is_correct
        TIMESTAMPTZ created_at
    }
```

## Notes on the design

**jokers** holds one row per joker, with the six attributes the game compares and the card's effect text, which is only shown in the guess suggestions. `rarity`, `effect_type`, and `activation` are limited by CHECK constraints to the category names used in the Balatro Wiki's joker table, so a typo in the seed file fails at insert time instead of showing up as a broken clue during a game.

**daily_puzzles** uses the date itself as the primary key, so there can only ever be one puzzle per day. The answer is a foreign key to `jokers`, and it is never sent to the browser. The backend reads it when checking a guess.

**users** identifies a player by a random token that the browser keeps in local storage. There is no account and no password. Streak and win counts are stored on the row so the stats endpoint is a single read instead of a scan over every past guess. `last_win_date` is the last day the player solved, so the server can tell whether the streak carries on from yesterday or has to start over.

**guesses** records one row per attempt. The unique constraint on (user_id, puzzle_date, guess_number) stops the same attempt from being written twice, and the index on (user_id, puzzle_date) covers the query that loads a player's progress for today.
