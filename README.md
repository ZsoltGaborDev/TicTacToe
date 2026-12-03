# TicTacToe

A native iOS implementation of the classic Tic-Tac-Toe game, built with Swift and UIKit. Play against a simple computer opponent or challenge another player on the same device, with scores tracked across rounds.

This educational project explores separating game rules from the interface and testing those rules with XCTest.

## Features

- **Single-player mode:** play against a computer opponent that randomly selects an available square.
- **Local two-player mode:** take turns playing X and O on the same device.
- **Game outcome detection:** recognize winning rows, columns, diagonals, and draws.
- **Visual feedback:** display the next player and highlight winning squares.
- **Multiple rounds:** start a new game and track player scores during the current session.
- **Streak-based scoring:** consecutive wins earn increasing points; a draw breaks the winning streak, and every third draw resets both scores.

The computer opponent uses random moves, not a strategic algorithm. Multiplayer is local only; there is no online matchmaking.

## Technology

- Swift
- UIKit and Interface Builder storyboards
- Foundation
- XCTest

The project has no third-party package dependencies.

## Architecture

The code is organized into a UIKit controller and dedicated game models:

| Component | Responsibility |
| --- | --- |
| `ViewController` | Board interaction, mode selection, computer moves, alerts, and score display |
| `Board` | Board state and winning combinations |
| `Game` | Turn progression, winner detection, and game completion |
| `Tournament` | Scores across rounds, winning streaks, and draw-based resets |
| `Player` / `Card` | Player identities and board symbols |

Game and tournament rules are tested independently of the view controller. Computer-opponent behavior currently lives in the controller.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/ZsoltGaborDev/TicTacToe.git
   cd TicTacToe
   ```

2. Open `TicTacToe.xcodeproj` in Xcode.
3. Select the `TicTacToe` scheme and an iOS Simulator compatible with the app target's deployment setting.
4. Build and run with **Command + R**.

For a physical device, configure your development team under **Signing & Capabilities**.

## Tests

Run the test suite in Xcode with **Command + U**.

The existing tests cover:

- Initial turn behavior and player switching.
- Wins across rows, columns, and both diagonals.
- Draw detection.
- Increasing scores for consecutive wins.
- Winning-streak interruption after a draw.
- Score resets after three draws.

The presence of these tests does not imply that they have been verified against every recent Xcode release.

## Project Structure

```text
TicTacToe/
├── Controller/
│   └── ViewController.swift
├── Model/
│   ├── Board.swift
│   ├── Card.swift
│   ├── Game.swift
│   ├── Player.swift
│   └── Tournament.swift
└── Supporting files/

TicTacToeTests/
├── GameTestCase.swift
└── TurnamentTestCase.swift
```

## Project Status

Originally developed in 2019, TicTacToe is maintained as an educational portfolio project. It demonstrates UIKit development, game-state modeling, and unit testing rather than a production-ready game platform.

Potential improvements include extracting computer-move logic from the controller, preventing input during delayed computer moves, adding a strategic opponent, improving accessibility, and expanding automated tests.

## Attribution

Source files include original copyright notices crediting **Olga Volkova OC**. These notices are retained to acknowledge the project's educational origins and original material.

## Author

**Zsolt Gábor** — iOS Developer

[GitHub](https://github.com/ZsoltGaborDev) · [LinkedIn](https://www.linkedin.com/in/zsolt-gabor/)
