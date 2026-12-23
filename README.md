# Chess Matrix Pro

A full-stack chess platform for multiplayer games and interactive learning.

**Stack:** Node.js · Express · Socket.IO · chess.js · JavaScript · HTML/CSS · Stockfish

## Live demo

**[Open Chess Matrix Pro](https://chess-matrix.13.237.251.112.sslip.io)**

Two shared demonstration accounts are available for exploring the platform, including multiplayer from two separate browser sessions:

| Username | Password |
| --- | --- |
| `DemoPlayer` | `ChessDemo!2026` |
| `DemoOpponent` | `ChessDemo!2026` |

Hosted on Amazon EC2 using Docker and Caddy with HTTPS. An external smoke test verifies the public homepage, health endpoint and Socket.IO handshake. Please use only fictional information; administrative features and biometric sign-in are disabled in this demo.

## Product overview

- Real-time game rooms, ready checks, server-side move validation and clocks.
- Player accounts, Elo ratings, leaderboard and game history.
- Chess academy with guided lessons, tactics and engine-based practice.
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

The source is kept private. This public repository contains documentation and screenshots only. The application is a publicly hosted portfolio demonstration, not a production service. Database migration, comprehensive security testing and end-to-end multiplayer test coverage remain future work.
