<div align="center">

# 🃏 Blackjack: Multiplayer Console Game

**Take on the dealer with friends: betting, balances, a computer dealer and a running leaderboard, all in your terminal.**

### [▶ Play it in your browser (GitHub Codespaces)](https://codespaces.new/Faaiz-Ali-Ahmad/Project-Blackjack-Game?quickstart=1)

<sub>Opens a ready-to-play Java environment: no install needed. Sign in to GitHub, wait for it to load, then run the command shown in the terminal.</sub>

[![CodeQL](https://github.com/Faaiz-Ali-Ahmad/Project-Blackjack-Game/actions/workflows/codeql.yml/badge.svg)](https://github.com/Faaiz-Ali-Ahmad/Project-Blackjack-Game/actions/workflows/codeql.yml)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/Design-Object--Oriented-7c3aed)

</div>

## ✨ Features
- **Multiple players** in one game, each starting with a balance of 100
- **Betting** with input validation (you can't bet more than you have)
- **Hit or stand** turns, with automatic **bust** detection
- **Computer dealer** that draws until it reaches 17, following standard casino rules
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

## 🚀 Run locally
Open the project in **NetBeans** and press Run, or use the command line (Java 17+):
```bash
git clone https://github.com/Faaiz-Ali-Ahmad/Project-Blackjack-Game
cd Project-Blackjack-Game
javac -d out src/ca/sheridancollege/project/*.java
java -cp out ca.sheridancollege.project.Main
```

## 👥 Team
Built as a team project at Sheridan College by **Faaiz Ali Ahmad**, Sambhav Arora, Akshat Sharma and Maximilian Dabski.

---

<div align="center">

Made by **[Faaiz Ali Ahmad](https://github.com/Faaiz-Ali-Ahmad)** · [Portfolio](https://faaiz-ali-ahmad-portfolio.vercel.app) · [Pixel room](https://faaiz-ali-ahmad.github.io/) · [LinkedIn](https://www.linkedin.com/in/faaiz-ali-ahmad/) · [Let's collaborate](https://faaiz-ali-ahmad.github.io/Faaiz-Ali-Ahmad/)

</div>
