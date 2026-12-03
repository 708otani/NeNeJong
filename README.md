# NeNeJong

NeNeJong is a mahjong-inspired game based on the multiplication table.

Players use numbers from an \(N \times N\) multiplication table. The goal is to complete a hand whose tiles all belong to at least one common multiplication row.

## How to Play

1. Choose the multiplication table size \(N\).
2. Set the number of tiles in each player's hand.
3. Take turns drawing a tile and discarding a tile.
4. Win by declaring **Tsumo** (self-draw) or **Ron** (winning on another player's discard).

The game is played by 4 players: you and 3 CPU opponents.

The default table size is **12 × 12**. The default hand size is **5 tiles**; both the table size and hand size can be changed in the game settings.

There are no calls or melds.

## Winning Condition

A hand is winning if there is at least one integer \(k\), where \(1 \le k \le N\), such that every tile value \(v\) in the hand satisfies:

- \(v\) is divisible by \(k\)
- \(1 \le v/k \le N\)

In other words, every tile in the hand must belong to the same multiplication row.

Some numbers belong to multiple multiplication rows, so a winning hand may have more than one valid row.

## Tiles

The tile set is based on the distinct products in the selected multiplication table:

\[
D_N = \{ab \mid 1 \le a,b \le N\}
\]

Each distinct product appears only once in the tile set.

Tiles are color-coded with diagonal bands to indicate the multiplication rows they belong to.

## Scoring

- Winner: +2 points
- Discarder: −1 point

The default game consists of 10 rounds.

## Running the Game

NeNeJong is a standalone HTML game.

1. Download `index.html` from this repository.
2. Open the file in a modern web browser.

No installation or server is required.

## Versioning

The current version is **v6.4.0**.

### v6.4.0

- Moved the player's hand and controls onto the green table.
- Added manual hand reordering by dragging on desktop and long-pressing then sliding on touch devices.
- Kept the drawn tile visually separated and excluded it from automatic sorting.
- Corrected river placement and viewing order for the side and opposite players.
- Added discard flip animations and a visual distinction between tsumogiri and tedashi.
- Randomized the initial dealer and rotated the dealer and seat winds each round.

The main game file is always named `index.html`. Version history is maintained through Git commits and version tags, rather than version numbers in filenames.

## Project Status

NeNeJong is a personal project maintained in a public GitHub repository.
