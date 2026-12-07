# Pick'em 50 Design

## 1. Overview

Pick'em 50 is a Flask web app that allows users to predict the winners of NFL games. The app is organized around a Flask backend, a PostgreSQL database, an ESPN API integration, and HTML templates.

### Main files

**`app.py`**

`app.py` contains the main app logic and Flask routes. It handles user registration, login, logout, email verification, password resets, game displays, pick submissions, community picks, and the leaderboard.

It also handles database connections through `get_db_connection()`, which connects to PostgreSQL using `psycopg` and `dict_row`. Database queries are executed directly through the connection.

**`helpers.py`**

`helpers.py` contains functions that support the main app, particularly the ESPN API integration and game timing.

- `current_nfl_season()` determines the relevant NFL season based on the current date.
- `get_scoreboard()` retrieves NFL scoreboard information from ESPN.
- `get_current_nfl_week()` determines the current NFL week.
- `is_game_locked()` checks whether a game has started by comparing its kickoff time with the current UTC time.

Separating these functions from `app.py` keeps ESPN requests and game-related logic from being repeated throughout the app.

**`templates/`**

The `templates` directory contains the HTML files rendered by Flask using Jinja. These templates provide the pages for registration, login, games, community picks, the leaderboard, and account management.

**`static/`**

The `static` directory contains the app's CSS and other static frontend assets. Bootstrap and custom styling are used to create the app's interface.

**`requirements.txt`**

This file lists the third-party Python packages required to run the app.

### Database structure

The app uses two PostgreSQL tables.

**`users`**

The `users` table stores account information:

- `id`: Primary key identifying each user.
- `username`: Unique username.
- `email`: Unique email address.
- `password_hash`: Hashed password.
- `verified`: Boolean indicating whether the user's email has been verified.

**`picks`**

The `picks` table stores predictions:

- `id`: Primary key identifying each pick.
- `game_id`: ESPN identifier for the game.
- `user_id`: Foreign key referencing `users.id`.
- `picked_team`: ESPN identifier for the selected team.
- `correct`: Boolean indicating whether the pick was correct.

The unique constraint on `(user_id, game_id)` prevents a user from having multiple picks for the same game. Instead of creating a separate record every time a user changes a prediction, the app updates the existing record.

Game schedules and results are retrieved from ESPN rather than stored in a separate games table.

### app flow

1. A user registers through the registration route in `app.py`.
2. The app stores the user's account information in PostgreSQL and sends a verification email through Resend.
3. The user clicks the verification link, which is validated using `itsdangerous`.
4. After verification, the app establishes the user's session and redirects them to the games page.
5. The games page retrieves NFL matchups from ESPN and displays the user's existing picks.
6. When a user submits a prediction, the app checks whether the game has started before inserting or updating the pick.
7. The leaderboard retrieves completed game results from ESPN and compares them with the predictions stored in PostgreSQL.

## 2. Key Design Decisions

### Decision 1: Using PostgreSQL instead of a local SQLite database

I chose PostgreSQL, hosted through Supabase, to store user accounts and predictions.

An alternative was SQLite, which would have been simpler to configure and sufficient for a small local app. However, a hosted PostgreSQL database allows the deployed app to access persistent data independently of the app server's local filesystem.

The tradeoff is additional configuration. PostgreSQL requires a database connection string and a separately hosted database, whereas SQLite can be stored directly in the project directory.

I use `psycopg` to connect to PostgreSQL and `dict_row` so that database query results can be accessed using column names.

### Decision 2: Retrieving NFL information from ESPN instead of maintaining a games table

I chose to retrieve schedules, matchups, scores, and results directly from ESPN's public scoreboard API.

An alternative would have been to maintain a local games table and periodically synchronize it with an external source. That would provide more control over the stored data, but it would also require additional logic to keep schedules and results updated.

By retrieving game information from ESPN, the app avoids maintaining a separate database of NFL matchups. The tradeoff is that pages requiring game information depend on ESPN's API being available and returning usable data.

I placed the ESPN-related functions in `helpers.py` so that the API integration and game timing logic could be reused throughout `app.py`.

### Decision 3: Storing picks separately from users

I chose to create a separate `picks` table rather than storing predictions directly in the `users` table.

A user can make predictions for many different games, so storing picks in the user record would make the database difficult to maintain. The separate table allows each prediction to have its own record associated with a user and an ESPN game ID.

The foreign key `user_id` connects each pick to its owner. The unique constraint on `(user_id, game_id)` ensures that each user has only one prediction per game.

This design makes it possible to update a prediction before kickoff without creating duplicate records. It also makes it easier to compare predictions with ESPN's game results when calculating leaderboard scores.

### Decision 4: Locking picks based on kickoff time

I chose to determine whether a pick is locked by comparing the current UTC time with the game's kickoff time.

An alternative would have been to use a manually maintained status in the database (like a cron job). However, that would require another process to update game statuses and could allow users to change predictions after kickoff if the status were not updated on time.

The `is_game_locked()` function in `helpers.py` handles this comparison. The app checks the result before accepting a pick submission.

The tradeoff is that the app depends on ESPN providing an accurate kickoff time. Using UTC also avoids relying on the user's local timezone.

### Decision 5: Using Resend for email delivery

I chose Resend to handle account verification and password reset emails.

I initially considered sending email through traditional SMTP. However, sending email through SMTP created deployment difficulties on Render. Resend provides an HTTP API that the app can access using the `requests` library.

The `send_email()` function in `app.py` sends messages through Resend. The app uses `itsdangerous` to generate signed tokens for verification and password reset links.

The tradeoff is that email functionality depends on an external service and a verified sending domain. The deployed app therefore requires the appropriate Resend configuration.

## 3. A Challenge I Overcame

One challenge was implementing reliable email delivery after deploying the app.

My initial approach used SMTP to send verification and password reset emails. Although this was a easy approach, the deployed app wouldn't allow me to send emails since I am on the render free plan.

I investigated the issue and moved email delivery to Resend's HTTP API. Instead of opening an SMTP connection, the app sends an HTTP POST request using `requests`. The request includes the recipient, subject, message body, and Resend API authorization key.

This required changing the email-sending implementation while keeping the registration and password reset workflows largely the same.

I also had to configure DNS records to verify the sending domain with Resend. The deployed app can now submit verification and password reset emails through Resend. Some receiving providers, including iCloud, have still rejected messages under their own delivery policies, so email deliverability is an area that could be improved further.

## 4. Looking Back

If I started the project over, I would spend more time designing and documenting the database schema before implementing the app routes. This would make database initialization and deployment easier to reproduce.

With more time, I would consider adding:

- Private leagues so groups of friends could compete separately.
- More detailed leaderboard statistics, including weekly scores and prediction accuracy.
- Historical performance pages showing how users perform over the course of a season.
- More robust error handling for ESPN API outages and email delivery failures.
- Automated tests for authentication, pick locking, prediction updates, and leaderboard calculations.

## 5. AI Disclosure

I used ChatGPT to code more ambitious parts of the project I did not know how to do (such as the colors changing and html changing when picking a team or the email token verification or the leaderboard grading). I also used it for the CSS in styles.css lines 69-203

`Styles.css` was generated substantially by ChatGPT. In app.py, the following functions were substantially generated by AI: 
- `send_email`
- `generate_token`
- `verify_token`
- `leaderboard_results`

The JS in `games.html` was generated by AI as well. 

### Example 1: Email verification and password resets

I asked ChatGPT for help implementing email verification and password reset functionality.

It provided suggestions for using Resend to send emails and `itsdangerous` to generate signed, time-limited tokens. I used the code it generated as-is in the registration, verification, forgot-password, and reset-password routes.

### Example 2: Javascript in `games.html`

ChatGPT generated the functions used to convert to a user's local timezone from UTC (which the ESPN API operates in). It also generated the function for changing the html and colors of a button when it is clicked in each matchup. I used the code as is as both of them worked as intended. 