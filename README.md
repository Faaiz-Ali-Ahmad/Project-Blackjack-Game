# 🃏 Blackjack: Multiplayer Console Game (Java)

[![CodeQL](https://github.com/Faaiz-Ali-Ahmad/Project-Blackjack-Game/actions/workflows/codeql.yml/badge.svg)](https://github.com/Faaiz-Ali-Ahmad/Project-Blackjack-Game/actions/workflows/codeql.yml)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

A multiplayer **Blackjack** game for the terminal, built in Java with an object-oriented design. Several players take on the dealer with betting, balances and a running leaderboard.

## ✨ Features
- **Multiple players** in one game, each starting with a balance of 100
- **Betting** with input validation (you can't bet more than you have)
- **Hit or stand** turns, with automatic **bust** detection
- **Dealer AI** that draws until it reaches 17, following standard casino rules
- **Ace handling:** aces count as 11 or 1 automatically
- **Payouts:** wins pay 2×, ties return the bet
- **Leaderboard** sorted by wins after every round

## 🧱 Design
| Class | Responsibility |
|---|---|
| `Card` | Rank and suit |
| `Deck` | Builds and shuffles 52 cards, then deals |
| `Hand` | Cards held by a player or the dealer |
| `Player` | Name, hand, balance, bet and wins |
| `Game` | Game loop: bets → deal → turns → dealer → results |
| `Main` | Entry point that collects player names |

## 🚀 Run
Open the project in **NetBeans** and press Run, or use the command line:
```bash
git clone https://github.com/Faaiz-Ali-Ahmad/Project-Blackjack-Game
cd Project-Blackjack-Game
javac -d out src/ca/sheridancollege/project/*.java
java -cp out ca.sheridancollege.project.Main
```

## 👥 Team
Built as a team project at Sheridan College by **Faaiz Ali Ahmad**, Sambhav Arora, Akshat Sharma and Maximilian Dabski.
