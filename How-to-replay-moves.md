Whenever a player plays a move, we want the user to be able to go back to the previous position. So if in a game both players have collectively played _n_ moves, then there will be _n+1_ positions (since the starting position is included). Thus, there should be _n+1_ positions stored in the browser that the client should be able to go back to. When the game is finished, the user should be able to revisit the game (say, by visiting the same game url) and **replay** the entire game from start to finish. This requires storing the moves (or the positions) in a database.

Neither `chess.js` nor `chessboard.jsx` supply a way to do this, so in this article we write notes while we figure out a way to do this.

***

## fen()
In `chess.js`, the `game` object has a `fen()` method that returns the current position (e.g., the standard starting position is `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1`) as a FEN string. It may be a good idea to store the sequence of positions as an array of FEN strings on the client side. However it wouldn't be an economical way to allow users to replay games from the server.

## pgn() and history()
Right now we have modified `pgn()` so that it displays no header information and only displays the sequence of moves played in the game, using algebraic notation. An example PGN is `1. e4 e5 2. d4 d5`.

`history()` returns an array of moves. So if the PGN is `1. e4 e5 2. d4 d5` then `history()` will return `[ "e4", "e5", "d4", "d5" ]`.

Either of these formats is sufficient to be able to recreate the game, given that we know the initial starting FEN. The array of moves is better if we're going to utilize each move in order to replay the game. Using the PGN string would require us to parse the PGN string first.

## move()

`make_move()` takes a move object (it has a `type`, a `color` and some `flags`) and "makes a move" (it updates the game object). But `move()` is the function that we want to use since it allows us to make a move like `e4` by calling `move('e4')`. We don't have to construct a move object.

...