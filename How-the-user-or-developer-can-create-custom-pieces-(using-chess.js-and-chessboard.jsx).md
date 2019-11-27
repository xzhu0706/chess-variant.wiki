Programmatically, there are a few things that define pieces in `chess.js`. The developer can change these things themselves and "hard code" new pieces into the game; or the developer can provide an interface so that the user can define a new piece, save the piece data and later load it into the running app.

In `chess.js`, these are the only things that need to be changed for the new piece to be established:

* The `SYMBOLS` variable.
    * By default this is `'pnbrqkPNBRQK'` (for example, `p` is the black pawn and `K` is the white king).
    * It is used by `validate_fen()` to validate the FEN input to the game constructor.
    * To add a new piece, we must add a new letter (both lowercase and uppercase) to `SYMBOLS`. For example, if we want the new piece to be denoted by the letter `m`, then we write something like `const SYMBOLS = 'pnbrqkPNBRQK' + 'mM'`.
* The `OFFSETS` variables (`PAWN_OFFSETS` and `PIECE_OFFSETS`).
    * In `chess.js`, the offsets are not distinguished by whether they are "repetitive" or "not repetitive". For example, the offsets for the rook are only the "unit" offsets `(-1, 1, -16 and 16)` (which can be used to generate all possible offsets/moves) but on the other hand the knight's offsets are the exact offsets you would need to represent all of its possible moves (`[-18, -33, -31, -14,  18, 33, 31,  14]`).
    * `generate_moves()` is the only function that uses these offsets.
    * To make it easier, we have refactored these arrays into separate arrays (a piece can have offsets in both arrays, but the PIECE_OFFSETS_REPEATING are processed with a loop in `generate_moves()`):
```javascript
  const PIECE_OFFSETS_REPEATING = {
    n: [],
    b: [-17, -15,  17,  15],
    r: [-16,   1,  16,  -1],
    q: [-17, -16, -15,   1,  17, 16, 15,  -1],
    k: []
  };
  const PIECE_OFFSETS = {
    n: [-18, -33, -31, -14,  18, 33, 31,  14],
    b: [],
    r: [],
    q: [],
    k: [-17, -16, -15,   1,  17, 16, 15,  -1]
  };
``` 
    * m
