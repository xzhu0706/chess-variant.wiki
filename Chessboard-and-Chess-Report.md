## Chessboard.js
* Provides a chessboard that can easily embedded in a web page.
* Exposes an API for moving the pieces around the board.
* The initial setup of the board can be customized using FEN strings. That is, pieces could be placed anywhere on the board at the start of a game.
### What it doesn’t do:
This library doesn’t know anything about the rules of chess. Thus it cannot be used to validate moves or checkmates. Fortunately chess.js provides everything that’s missing from this library and they work pretty well together.

## Chess.js: 
* Considered the best chess engine in the world.
* Used by popular websites such as chess.com and lichess.org
* Can be used to validate moves and detect check/checkmate/stalemate.

## What we get out of the box from these libraries
* A fully functional and customizable chessboard. 
* Any variant that doesn’t redefine the rules of regular chess such as defining its own custom moves and check/checkmate/stalemate conditions. Thus, variants such as all-knight chess could be easily implemented with these libraries.

## We will have to extend them if:
* We intend to have variants with redefined movements.
* We intend to have variants with custom check/checkmate/stalemate conditions.
* We intend to have variants with custom board shapes.
* We intend to have variants with rules that don’t apply to regular chess.

