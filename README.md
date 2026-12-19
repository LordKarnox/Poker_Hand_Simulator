# Poker Hand Simulator

**Video demo:** [Watch on YouTube](https://youtu.be/akf2YBbjO2s) · [Download the video](media/demo_video.mp4)

**Slide deck:** [View the slides (PDF)](media/slides.pdf)

A text-based Python program that deals 5-card poker hands from a shuffled
52-card deck, identifies each hand's rank, tracks chips and statistics across
rounds, and keeps running until you choose to quit.

## How to Run

You need Python 3.8 or newer. No extra packages are required.

```bash
python poker_hand_simulator.py
```

## Features

- **Deal a hand:** bet chips (you start with 100), see your 5 cards, and win
  or lose chips based on the payout table. If you run out of chips you can
  play again with a fresh 100.
- **View stats:** chips, rounds played, win percentage, how many times each
  hand has come up, and your last 5 hands.
- **Simulation mode:** deal any number of hands at once to see how often
  each hand appears, or keep dealing until a chosen hand (like a Flush)
  shows up.
- **Input checking:** menu choices, bets and hand names are checked before
  they are used.

## Payout Table

| Hand            | Payout per chip bet |
|-----------------|---------------------|
| Straight Flush  | 50 |
| Four of a Kind  | 25 |
| Full House      | 9 |
| Flush           | 6 |
| Straight        | 4 |
| Three of a Kind | 3 |
| Two Pair        | 2 |
| Pair            | 1 |
| High Card       | lose the bet |

## How Hands Are Ranked

The program counts how many times each rank and suit appears in the hand
using dictionaries, then checks for a flush and a straight. An
`if / elif / else` chain runs from the best hand down to High Card, so each
hand gets the highest rank it qualifies for. The ace counts high
(10-J-Q-K-A) and also low, so A-2-3-4-5 is a straight.

## Course Concepts Used (Python Crash Course, Chapters 1-7)

| Concept | Where it appears |
|---------|------------------|
| Strings | Card names like `'K♠'`, the player's name, `.title()`, `.lower()`, f-strings |
| Numbers | Chips, bets, round counter, win percentage |
| Lists | The deck, each hand, the results history, slicing `deck[:5]` |
| Tuples | `SUITS`, `RANKS`, `HAND_RANKS` |
| Dictionaries | `RANK_VALUES`, `HAND_PAYOUTS`, rank and suit counts, hand stats |
| if / elif / else | Ranking hands from best to worst, menu choices |
| for loops | Building the deck, counting ranks and suits, printing the hand and stats |
| while loops | Main menu, bet checking, simulation dealing loop |
| User input and state | `input()` for the name, menu, bet and play again; the `active` flag |
