# Blazing Sun Multiplayer Game

A small real-time multiplayer dice-roll game built with Node.js, Express and Socket.IO. Players join with a nickname and roll a random number from 1 to 1000; once every player has rolled, the highest roll wins the round and a new round starts. Built as a learning project for real-time state shared between browsers.

## Features

- Join with a nickname and get a generated player ID
- Roll button sends a roll to the server; the server picks the value (`lodash.random(1, 1000)`) so clients cannot choose their own result
- Live player list for everyone connected, showing each roll or `waiting`, with the current leader highlighted in green
- Round tracking: when all players have rolled, the winner is announced, rolls reset and the round counter increments
- Players are removed from the list on disconnect
- Experimental game lobbies: `/game/:gameid` redirects to `game.html?gameId=...`, the first player becomes the lobby admin and a lobby holds up to 4 players

## Tech stack

- Node.js, Express 4
- Socket.IO 2
- lodash
- Vanilla JavaScript and HTML on the client

## Getting started

```bash
npm install
node game.js
```

The server listens on port `8080`. Open http://localhost:8080/game.html (or http://localhost:8080/game/<any-id> for a lobby) in two or more browser windows, enter a nickname, click **Join**, then **Roll**.

Note: the `dev` script in `package.json` points to `server.js`, which does not exist; run `node game.js` (or `npx nodemon game.js`) instead.

## Project structure

```
blazingsun-multiplayer-game/
├── game.js           # Express + Socket.IO server and game logic
└── public/
    └── game.html     # client UI and Socket.IO client code
```

## Notes

All game state is held in memory, so it resets when the server restarts. The UI text is partly in Serbian.

## License

PolyForm Noncommercial 1.0.0 — see [LICENSE](LICENSE).
