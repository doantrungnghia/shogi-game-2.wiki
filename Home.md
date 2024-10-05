A simple React app to play Shogi (Japanese chess). This project implements a digital version of the traditional board game, offering an interactive and engaging experience for players.

## Features

- Interactive Shogi board displayed in the center of the browser
- Initial setup of pieces for both players
- Alternating turns between two players
- Piece movement functionality
  - Highlights available moves for a piece
  - Allows for double-clicking on a tile to move the piece
  - Piece capture functionality
- Current player display
- Piece promotion within the promotion zone

## Game Rules

- Players take turns moving pieces on the board
- Pieces can capture opposing pieces when moving to an occupied tile
- Promotion is available when a piece moves into, within, or out of the promotion zone
- Black graphics represent normal pieces, while red graphics indicate promoted pieces

## How to Play

To play the game, simply click on the piece you want to move. The available tiles of this piece will be highlighted. Then, double-click on the desired tile to move the piece. If the piece can capture an opposing piece, the captured piece will be removed from the board.

https://github.com/user-attachments/assets/460b1f9f-c477-4d56-8ad8-d5ac368819c7

## Promotion

To promote a piece, move it into, within, or out of the promotion zone. The promotion modal will appear, allowing you to promote the piece to a different piece type or ignore the promotion.

# Future Enhancements

- Implement drag and drop for piece movement.
- Implement game end conditions (checkmate, stalemate).
- Implement a move history feature.