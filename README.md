# Rock Paper Scissors Game 🎮

A simple Rock Paper Scissors game built using Python. Play against the computer, track your score, and try to maintain your winning streak!

## 📋 Table of Contents

- Overview
- Features
- Game Rules
- Tech Stack
- Installation & Setup
- How to Play
- Project Structure
- Future Improvements
- License

---

## 📖 Overview

This is a simple terminal-based Rock Paper Scissors game where the player competes against the computer.

The computer randomly selects Rock, Paper, or Scissors. The game compares both choices, determines the winner, and updates the scoreboard after every round.

The game continues until the player decides to quit.

## ✨ Features

- **Player vs. Computer:** Play against the computer using random choices.
- **Score Tracking:** Keeps track of player wins, computer wins, and draws.
- **Winning Streak:** Tracks consecutive rounds won by the player.
- **Input Validation:** Handles invalid inputs without terminating the game.
- **Replay Option:** Continue playing or exit after each round.
- **Final Score:** Displays the final scoreboard when the player exits.

## 🎯 Game Rules

| Player Choice | Computer Choice | Result |
|---|---|---|
| Rock | Scissors | Player Wins |
| Paper | Rock | Player Wins |
| Scissors | Paper | Player Wins |
| Same Choice | Same Choice | Draw |

**Input Options:**

- `r` – Rock
- `p` – Paper
- `s` – Scissors
- `q` – Quit Game

## 🛠️ Tech Stack

- **Language:** Python
- **Module:** Random (Built-in Python Module)
- **Tools:** VS Code, Git, GitHub

## 🚀 Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/rrrsahil/rock-paper-scissors-game.git
```

**2. Navigate to the project directory**

```bash
cd rock-paper-scissors-game
```

**3. Run the Python file**

```bash
python rock_paper_scissors.py
```

No external libraries are required.

## 🕹️ How to Play

1. Run the Python file in your terminal.
2. Enter your choice:
   - `r` for Rock
   - `p` for Paper
   - `s` for Scissors
3. The computer randomly selects its choice.
4. The game displays both choices and the round result.
5. Check the updated scoreboard and winning streak.
6. Enter `y` to continue playing or `n` to finish the game.
7. Enter `q` when prompted for your choice to quit.

## 📁 Project Structure

```text
rock-paper-scissors-game/
│
├── README.md
└── rock_paper_scissors.py
```

## 🔮 Future Improvements

- Add Best of 3 and Best of 5 game modes.
- Add a difficulty selection option.
- Save scores and game history.
- Create a graphical user interface (GUI).

## 📄 License
This project is licensed under the **MIT License** — feel free to use and modify it.

## 👤 Author
Created by **[Alok Pandit]** — [GitHub Profile](https://github.com/rrrsahil)