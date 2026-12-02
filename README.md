# HOT SHOT — Multiplayer starter

A browser-based multiplayer party game using:
- GitHub Pages for hosting
- Firebase Authentication (anonymous sign-in)
- Firebase Realtime Database for shared rooms and live state

## Before you begin

This starter is designed for a small private group. The host is trusted to run the round controls. Do not treat the current rules as production-grade anti-cheat protection: the host's browser coordinates tallying and scoring.

## 1. Create a Firebase project

1. Open https://console.firebase.google.com/ and create a project named `hot-shot-game` (or another name).
2. In Project settings, add a Web App and copy its Firebase configuration.
3. In **Build → Authentication → Sign-in method**, enable **Anonymous**.
4. In **Build → Realtime Database**, create a database. Choose a region near your players.
5. Copy the database URL shown in the console.

## 2. Add Firebase configuration

Open `index.html`. Find `const firebaseConfig = { ... }` near the top of the script and replace the five `PASTE_...` values with the values from your Firebase web app. Use the exact `databaseURL` shown by Firebase.

## 3. Add database rules

In Realtime Database → Rules, replace the starter rules with the contents of `database.rules.json`, then publish.

These rules allow authenticated players to create/join and update their own player record and private selection. Private selections are stored separately from public game data, so ordinary players cannot read one another's selections. The host can read them to resolve the round. Public game state is readable by participants. The host controls round transitions and scoring.

**Important:** This is a starter implementation for a trusted group, not a hardened competitive game. The host is trusted, and a determined participant may still exploit client-side logic. For a public competitive release, move round validation and scoring to a trusted server (for example, Cloud Functions or another backend) and strengthen room membership/authorization.

## 4. Test locally

You can open `index.html` from a simple local web server (recommended) or deploy it to GitHub Pages. Because it uses JavaScript modules and Firebase, use a local server rather than opening the file directly.

A simple option with Python installed:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

For a real multiplayer test, open the deployed page in multiple browser profiles/devices.

## 5. Publish with GitHub Pages

1. Create a GitHub repository, e.g. `hot-shot`.
2. Upload `index.html` and `database.rules.json`.
3. Open repository **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Current gameplay included

- Create a room with a five-character code.
- Join with a code, nickname, and arcade avatar.
- Four-player minimum; ten-player maximum.
- Host starts the game; round leader rotates in join order.
- Round leader is excluded from Hot Shot selection.
- Players privately choose another player or “I am the Hot Shot.”
- Multiple self-claims trigger a conflict phase; claimants must change to another player.
- If nobody claims, the game waits for a self-claim.
- Host checks submissions and reveals the initial tally.
- Players can revise and finalize their selections.
- Host reveals the Hot Shot and applies the scoring rules.
- First player to reach 10 after scoring wins; tiebreakers are Hot Shot count, then earliest Hot Shot round.

## Notes / next improvements

This is the first playable foundation. Before using it for a full game, test:
- a normal round
- two or more self-claims and conflict resolution
- a round with no self-claim
- a player changing a guess
- a player reaching 10 points
- host refresh / reconnect behavior

Possible next upgrades: reconnect handling, host transfer, a round timer, animated reveal, sound effects, persistent game history, and a server-side rules engine.
