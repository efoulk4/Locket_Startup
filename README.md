# Actordle

This Application is a web game patterned after the many games fashioned after the famous "Wordle." Users will be able to test their knowledge of cinema by naming as many movies a given actor/actress was featured in within a 1:30 time period. Results will be able to be shared, but will also be pushed to a live leaderboard, where scores from other users will be displayed.

### Elevator pitch

We've all met that one person who knows way too much about movies -- but how much do they really know? Actordle stretches your knowledge of cinema to the very limit by challenging users to name as many movies a given actor/actress was featured in. Climb the leaderboard and share your results to see who *actually* knows the classics best out of your friends and family.

### Design

```mermaid
sequenceDiagram
    actor Friend
    actor You
    participant Website
    participant Timer
    participant Service
    participant Database

    You->>Website: Create Account/Login
    Website->>Database: Valid Login?
    Database-->>Website: Login Validation
    You->>Website: Start Game
    Website->>Timer: Initialize
    Timer-->>You: Display Time Remaining
    loop While time remains
        Website-->>You: Actor/Actress Provided
        You-->>Website: Guess Movie
        Website->>Service: Check Guess
        Service-->>Website: Guess result
        Website-->>You: Update Displayed Score
    end
    Website->>Database: Update Leaderboard
    Database-->>You: Display Updated Standings
    Database-->>Friend: Display Updated Standings
```

### Key features

- Login for authentication and persistence of user data
- New actor/actress every day
- Option to share score after the game
- Auto-complete movie guesses to avoid spelling errors
- Local personal bests stored to compare with previous high scores
- Live leaderboard showing all players’ scores in real time

### Technologies

- **HTML** - One primary HTML page which will serve as an entry point to the application. React will then manage the login, game, and leaderboard views.
- **CSS** - UI that is fitted to both PC and mobile, allowing for users to quickly play wherever they are, sufficient and appealing contrast as well as basic visual assets.
- **React** - Start/Stop timer, relays guesses to service, track previous guesses, and track frontend displayed score, displays leaderboard, handles switches between login, game, and leaderboard.
- **Service** - Provides endpoints for the following:
    - Login
    - Registration
    - Fetching details on actors/actresses and the movies they featured in (external: TMDB)
    - Choosing an actor/actress of the day
    - Validating guesses
    - Tracking and updating scores
    - Retrieving the global leaderboard from the database.
- **DB/Login** - Stores global leaderboard, usernames, user data i.e. high scores, password hashes for login.
- **WebSocket** - As a user finishes a game their score is pushed to a live global leaderboard accessible to all other users.

