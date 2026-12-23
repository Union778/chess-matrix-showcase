# Chess Matrix Pro

A full-stack chess platform for multiplayer games and interactive learning.

**Stack:** Node.js · Express · Socket.IO · chess.js · JavaScript · HTML/CSS · Stockfish

## Live demo

**[Open Chess Matrix Pro](https://chess-matrix.13.237.251.112.sslip.io)**

Use the **Player 1 / Player 2 quick-demo buttons** to sign in without typing. Multiplayer requires two different accounts in separate browser sessions:

| Username | Password |
| --- | --- |
| `DemoPlayer` | `ChessDemo!2026` |
| `DemoOpponent` | `ChessDemo!2026` |

Hosted on Amazon EC2 using Docker and Caddy with HTTPS. Automated CI exercises the live HTTPS deployment, Socket.IO room creation, ready state and legal moves. A browser regression suite covers desktop and mobile sign-in, learning-board interaction, practice, and room lifecycle. Please use only fictional information; administrative features and biometric sign-in are disabled in this demo.

## Product overview

- Real-time game rooms, ready checks, server-side move validation and clocks.
- Player accounts, Elo ratings, leaderboard and game history.
- 25 guided lessons, 57 tactical challenges, and engine-based practice; all 121 legal exercise positions and their expected solutions are validated.
- Mobile tap-to-move and desktop pointer controls; setup lessons include reusable spare-piece palettes.
- Registered players can resume an interrupted active game for up to 20 seconds.
- PGN replay and analysis interfaces.

## Architecture

The browser communicates with Express over REST for accounts and learning content, and with Socket.IO for live game state. The room manager validates moves using chess.js and distributes board updates to connected players. The current prototype persists user and session records locally as JSON.

## Screenshots

Captured from the running application with a test account.

### Game lobby

<img width="1920" height="897" alt="clipboard" src="https://github.com/user-attachments/assets/6f0a2123-acf1-485f-b3fc-454dc8d968fe" />


### Interactive chess academy

<img width="1920" height="897" alt="clipboard" src="https://github.com/user-attachments/assets/17b4de6a-6b9b-4694-a347-afa53a7b01d8" />


### Stockfish training

<img width="1920" height="897" alt="clipboard" src="https://github.com/user-attachments/assets/aa592487-6f92-4168-bc80-70918c36c095" />


## Engineering notes

The source is kept private. This public repository contains documentation and screenshots only. The application is a publicly hosted portfolio demonstration, not a production service. Database migration, comprehensive security testing, and exhaustive cross-device test coverage remain future work.
