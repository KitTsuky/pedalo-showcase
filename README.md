# Pedalo

**A 3D endless runner set in Chișinău, with real-time 1v1 races.** You are a food courier riding through the city: dodge traffic, jump onto bus roofs, keep the food warm and race other players.

Built with Godot 4.8 for iOS and Android, with a multiplayer backend on Nakama and PostgreSQL.

<p align="center">
  <img src="media/robot.gif" width="30%" alt="Hero ability: a power cut that disables traffic" />
  <img src="media/vlad.gif" width="30%" alt="Hero ability: flying over traffic as bats" />
  <img src="media/mirror.gif" width="30%" alt="Hero ability: mirrored riders in all three lanes" />
</p>

> The source code is private. This repository presents the project: features, architecture and engineering decisions. A demo is available on request.

## Highlights

- **Endless city.** Roads, traffic, ramps and scenery are generated ahead of the player, with districts based on Chișinău and landmarks from the real city.
- **Real-time duels.** Two players race on the same track, collect the same objects and use pranks against each other.
- **Heroes with distinct abilities**, such as flying over traffic, rewinding time or cutting the power to every car nearby.
- **Full game loop.** Garage, skins, prank deck, puzzles, achievements, daily rewards, friends and rankings.
- **Three languages:** Romanian, Russian and English.

## Screenshots

| Home | Gameplay | Duel | Heroes |
|:---:|:---:|:---:|:---:|
| <img src="media/menu.png" width="200" /> | <img src="media/gameplay.png" width="200" /> | <img src="media/menu_duel.png" width="200" /> | <img src="media/character.png" width="200" /> |
| **Garage** | **Prank deck** | **District map** | **Rewards** |
| <img src="media/garage.png" width="200" /> | <img src="media/deck.png" width="200" /> | <img src="media/map.png" width="200" /> | <img src="media/achievements.png" width="200" /> |

## Tech stack

| Area | Technologies |
|---|---|
| Game client | Godot 4.8 (mobile renderer), GDScript, custom shaders |
| Multiplayer server | Nakama 3.43, JavaScript runtime module, WebSocket matches |
| Database | PostgreSQL 16 |
| Content pipeline | Blender, Python, Godot command-line tools |
| Map data | OpenStreetMap |
| Infrastructure | Docker Compose, with separate local and test environments |
| Platforms | iOS, Android |

## Architecture

```mermaid
flowchart LR
  subgraph Client["Game client (Godot)"]
    UI[Menus and HUD] --> Session[Race session]
    Session --> Track[Track and traffic]
    Session --> Actor[Riders and abilities]
    Profile[Local profile] --> Session
    Net[Network client]
    Session <--> Net
  end
  subgraph Server["Nakama"]
    RPC[RPC: runs, rankings, friends, search]
    Match[Match loop, 20 ticks per second]
    Rules[Validation and rewards]
    RPC --> Rules
    Match --> Rules
  end
  Net -->|HTTP| RPC
  Net <-->|WebSocket| Match
  Rules --> DB[(PostgreSQL)]
```

### How a duel works

```mermaid
sequenceDiagram
  participant A as Player A
  participant S as Server
  participant B as Player B
  A->>S: Search for an opponent
  B->>S: Search for an opponent
  S-->>A: Match found
  S-->>B: Match found
  S-->>A: Countdown and shared start
  S-->>B: Countdown and shared start
  loop 20 times per second
    A->>S: Position and actions
    B->>S: Position and actions
    S-->>A: Rival state and confirmed events
    S-->>B: Rival state and confirmed events
  end
  S->>S: Decide the result and settle rewards once
```

## Engineering challenges

**Both players must see the same race.** Traffic in a duel follows race time, not the player's own distance, and both phones load the same prepared route. Riders at different speeds therefore meet the same vehicles in the same places.

**Two players reach the same item.** The phones only send a claim. The server waits a short moment, compares the claims and gives the item to one player.

**Mobile connections drop.** A disconnected player keeps the seat for 10 seconds and can resume the race. Rewards use one-time receipts, so a retry never pays twice.

**An empty queue should still be playable.** The accepted trophy range widens while a player waits. After 15 seconds a bot becomes available, and the server makes sure only one outcome wins: a human, a bot or a cancelled search.

**Results sent by a phone cannot be trusted blindly.** The server checks progress, elapsed time, speed limits and message order before it accepts a distance or a duel state.

## Quality

- Automated test suites for the track, economy, heroes, duels, networking and server validation.
- Tests that run two game instances against a local server to check a full match.
- Bots and economy simulators used to balance difficulty and rewards.
- An on-device journal of runs, errors and frame rate, used to investigate problems found during play.

## My role

I designed and built the game: gameplay, UI, client architecture, multiplayer backend, content pipeline, tests and mobile builds.

## Status

In active development. It runs on iPhone and Android devices; duels are being tested before a public release.

## License

© 2026 Nikita Scotigor. All rights reserved.
This repository is for portfolio purposes only. The source code is private.

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
