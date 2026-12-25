# Gambling Simulator

**See what gambling feels like, without paying for it**

## What it is

A number-guessing betting game, written in C++, that uses pretend money.

## The problem it solves

Gambling is easy to start and hard to judge from the inside. A game with no real money lets someone feel how quickly a balance moves, before it costs them anything.

## How it works

1. The player enters a name and a starting balance.
2. Each round, the player places a bet and guesses a number from 1 to 10.
3. The computer draws a random number.
4. A correct guess adds ten times the bet. A wrong guess loses the bet.
5. The game shows the new balance and stops when the money runs out.

## What you need

- **Language:** C++
- **Compiler:** Visual Studio on Windows, or g++ on a Mac or Linux
- **Files:** `Week6_2.cpp` for the game, and `player.cpp` and `player.h` for the player

## Build it yourself

1. Clone the repository.
2. On Windows, open the project in Visual Studio and press Run.
3. On a Mac or Linux, run `g++ Week6_2.cpp player.cpp -o simulator` and then `./simulator`.
4. The screen-clearing command is made for Windows. On other systems, change `cls` to `clear` in both files.

## What I would change

The game is too kind. With one chance in ten and a win worth ten bets, the average player slowly gains money. Real games pay less than the true odds. My Betting Odds Simulation shows what happens then.

---

More of my work: [ebenezermensah.com](https://ebenezermensah.com/projects/)
