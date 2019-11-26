# Information about Chess.js

The chess.js library implements chess. We are implementing chess variants by modifying the code in the `chess.js` file, so we must understand it first. This is what this page is for.

NOTE: we put the modified `chess.js` in our repo because we wanted all our source code to be in the same repo. The postinstall script in `package.json` copies `chess.js` to the `node_modules/chess.js/` directory after install using the `cp` command. You may need to copy it manually if the script doesn't work (first try `npm run postinstall`).

## The Chess Board
The board consists of squares which are represented in the following way:

![squares](https://user-images.githubusercontent.com/43935729/68338124-d3264980-00af-11ea-927c-a33f7d7a4082.png)

(The squares in the first row from the top are between `0000 0000` and `0000 0111`, the squares in the second row are between `0001 0000` and `0000 0111`, ..., the squares in the last row are between `0111 000` and `0111 0111`. In general, a square has the form `0rrr 0fff`, where `rrr` is the rank and `fff` is the file.)

In some cases the algebraic notation (e.g., `'a8'`) is used, but the integer value is generally needed in the end (e.g., `0`), so the `SQUARES` array gives us the mapping.

## Defining the Movement of Pieces

![pawn offsets](https://user-images.githubusercontent.com/43935729/68431678-ce7d9600-0180-11ea-9e76-22e0b168b2ef.png)

![piece offsets](https://user-images.githubusercontent.com/43935729/68431661-c58cc480-0180-11ea-931e-e58196836151.png)


`PAWN_OFFSETS` and `PIECE_OFFSETS` specify the difference between the squares when a piece moves from one square to another. Notice that for the rook, queen and bishop, we should only specify the "unit" movements (moving by one square at a time). For example, the offsets for the rook are `-16`,  `1`,  `16`, and `-1` (moving left/right/up/down by one square).

![attacks](https://user-images.githubusercontent.com/43935729/68431404-19e37480-0180-11ea-9f4a-a1003dee3fba.png)

`ATTACKS` is a bit mask that controls whether each type of piece at a certain distance from the center can attack the center. Each array value is based on a 6-bit string in which each bit corresponds to a particular type of piece as specified in `SHIFTS`: 

![shifts](https://user-images.githubusercontent.com/43935729/68431433-2a93ea80-0180-11ea-8f82-ad5fa3dc0e55.png)

For example, the value of `20` = `010100` is stored in most indexes along the diagonals because only the queen and the bishop can attack diagonally. The exception is that the pawn and the king can attack diagonally by one square, which is why the values on each diagonal closest to the center are `53` = `110101`. The pawn cannot attack by moving forward so the value right above or right below the center is `56` = `111000` (the king, queen and rook), as opposed to `57` = `111001`.

![rays](https://i.imgur.com/yEPLlf8.png)

`RAYS` stores the offsets to apply to the 128-square board to move a piece in a particular direction.

## Global Variables

![global variables](https://i.imgur.com/BG5EamT.png)

The `board` will be an array of 128 squares, which will be objects of a given `type` and `color`. 
`ep_square` is the en passant target square: whenever a pawn has just moved 2 squares, this is the square right behind its current position (circled in the image below). 

![en passant](https://i.imgur.com/l6QfZ1r.png)

This allows us to detect whether the white pawn in the above picture can make a capture (it can). If a pawn has not moved 2 squares then `ep_square` is always `EMPTY` (`-1`).

`half_moves` is the number of half moves since the last capture or pawn advance. A half move is just a single move played. A full move in chess is two moves. If White plays d4 and then Black has d5 (leading to the position `1. d4 d5`), that counts as one full move (two half moves). 

`move_number` is the number of full moves.

## Loading FEN Strings
![load function](https://i.imgur.com/Gac7aiN.png)

`load()` loads a position by parsing the given FEN string and putting pieces on the board by calling `put()` on each piece:

![load calls put](https://i.imgur.com/5Xqulw2.png)

## Putting Pieces on the Board

![put function](https://i.imgur.com/jf82mJu.png)

`put()` takes a `piece` (which is an object that has a `type` and a `color`; e.g., a white rook is represented as `{ type: r, color: w }`) and places it in the `board` at the index given by `SQUARES[square]` (e.g., `SQUARES["a8"]` = `0`).

The `kings` array keeps track of whether a king exists on the board (see [Global Variables](#global-variables)) and is used here to prevent the user from inputting a position with more than one king.

Finally `update_setup(generate_fen())` is called.

Note: There is also a `remove()` function in the chess.js API that basically does the opposite of `put()`, in case we want to grant the user who is setting up the board the ability to remove a piece.

## Generating FEN from the board position

![generate fen function](https://i.imgur.com/jxB2fZl.png)

Each time `put()` (or `remove()`) is called, `update_setup(generate_fen())` is called.
`generate_fen()` returns the FEN string based on the current `board`. If you have `generate_fen()` print its output to the console, you will get something like this when you load the page:

![generate fen function's console output](https://i.imgur.com/xpuxyUp.png)

This is because when the initial position (specified by a FEN string) is loaded, `put()` is called in order to place each piece on the board that appears in the FEN string. 

![update setup function](https://i.imgur.com/jFooqDJ.png)

`update_setup` takes a FEN string and ...

## Generating moves

![build move function](https://i.imgur.com/ruexlrR.png)

`build_move()` returns a move object

Example move object (white pawn moves from 99 to 83, i.e., from d2 to d3):

![example move](https://i.imgur.com/CSaZu4y.png)

![generate moves function 1](https://i.imgur.com/i3IWBmw.png)

`generate_moves()` returns a list of move objects. It returns a list of all available moves, either in general or for one particular square.

The internal function `add_move` adds a move to the list of available moves. The special case is that if a pawn is moving to rank 1 or to rank 8, then we add multiple moves, each one corresponding to one of the possible promoting moves.

Initially, `first_sq` is initialized to the top-left square `SQUARES.a8` and `last_sq` is initialized to the bottom-right square `SQUARES.h1`, and `single_square` is set to false. But if we are generating moves for a single square (i.e., `square` is given in the options), then we set `first_sq` and `last_sq` to the given square (`options.square`), and `single_square` is set to true.

If we make `generate_moves()` print its `options` argument to console, load the page and only click the `f1` square, the following is output:

![generate moves console output 1](https://i.imgur.com/yMkZTMx.png)
![generate moves console output 2](https://i.imgur.com/YxTzJpU.png)

So for some reason, `generate_moves()` is called 6 times, 1 time to generate moves for the `f1` square and 5 more times not to generate moves for any particular square. We will see why later.

![generate moves function 2](https://i.imgur.com/wPDIiH0.png)

In the for loop we iterate from `first_sq` to `last_sq`. Because the board is represented in 0x88 format, half the squares are invalid (we can verify a square by ANDing it with `0x88`), so we make sure to skip any invalid squares.

For each square on the board between `first_sq` and `last_sq`, we obtain the `piece` on the square and operate on that piece. If there is no piece (`piece == null`) or if the piece doesn't belong to the current player, then we `continue`.

![generate moves function 3](https://i.imgur.com/oH4wXub.png)

First we generate the pawn moves. If the piece is a pawn, then we add a single-square forward (non-capturing) move only if the destination square (`var square = i + PAWN_OFFSETS[us][0]`)  is empty (`board[square] == null`). We add a double-square forward (non-capturing) move only if the pawn is on the second rank of the current player's side (`second_rank[us] === rank(i)`) and the destination square is empty.

Next we generate pawn diagonal capturing moves. There are two cases in which we add a move: when the destination square (`square`) contains an opponent piece, and when the destination square is empty but is equal to `ep_square` (the en passant target square, which indicates that a capture can be made on that square).

![generate moves function 4](https://i.imgur.com/ixqiF0M.png)

Next, we add valid moves by the non-pawn pieces, whose 'offsets' are stored in `PIECE_OFFSETS`. Of course, we iterate only through the offsets of the current piece, given by `piece.type`. For each of the offsets (e.g., `-1`, `1`, `-16`, `16` for the rook), we add all the valid moves that correspond to the offset. This could be multiple moves if we're dealing with the rook, bishop or queen. This is why we have a while loop with an always true condition; we break whenever we fall off the edge of the board (when `square & 0x88` becomes true). Notice that at the end of the first iteration, control will just break out of the loop if we're dealing with a knight or a king; we only use the offset once for those pieces.

The first thing we do in the loop is we compute the destination square, `square += offset`. If this square is valid (`square & 0x88` is true), then we continue. If the destination square is empty then we simply consider the move to that square a valid move.  If it is not empty and contains an enemy piece, then we add the move and recognize it as a capture (using `BITS.CAPTURE` as the `flags` argument), and then break, because we no longer need to consider 'further' moves. If we don't break, then we would be allowing the rook (for example) to jump over a piece.

![generate moves function 5](https://i.imgur.com/xNMrYo4.png)

Next we deal with castling. This involves checking whether the king or the interceding squares between the king and the rook involved in the castling are under attack. If they are not and the current player has not yet castled (`castling[us] & BITS.KSIDE_CASTLE` or `castling[us] & BITS.QSIDE_CASTLE`), then the move is legal and therefore added to the list of moves that will be returned.

![generate moves function 6](https://i.imgur.com/VBw9itv.png)

The last step is to filter out the moves that would put the player's own king in check (unless `legal` is set to false).