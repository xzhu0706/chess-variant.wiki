# Defining custom pieces and custom variants
This article is about how we as developers are using the chess libraries `chess.js` and `chessboard.jsx`, which only implement the standard chess game, in order to create (and allow the user to create) customized pieces and variants of chess (through modification).

Ideally, we would create our own libraries for game-customization, but our approach for this project was to modify these standard chess libraries.

## `chess.js`

Programmatically, there are a few things that define pieces in `chess.js`. The developer can change these things themselves and "hard code" new pieces into the game; or the developer can provide an interface so that the user can define a new piece, save the piece data and later load it into the running app.

In `chess.js`, these are the only things that need to be changed for the new piece to be established:

* The `SYMBOLS` variable.
    * By default this is `'pnbrqkPNBRQK'` (for example, `p` is the black pawn and `K` is the white king).
    * It is used by `validate_fen()` to validate the FEN input to the game constructor.
    * To add a new piece, we must add a new letter (both lowercase and uppercase) to `SYMBOLS`. For example, if we want the new piece to be denoted by the letter `m`, then we write something like `const SYMBOLS = 'pnbrqkPNBRQK' + 'mM'`.
* The `OFFSETS` objects (`PAWN_OFFSETS` and `PIECE_OFFSETS`).
    * In `chess.js`, the offsets are not distinguished by whether they are "unit" offsets or not. For example, the offsets for the rook are only unit offsets `(-1, 1, -16 and 16)` but on the other hand the knight's offsets are the exact offsets you would need to represent all of its possible moves (`[-18, -33, -31, -14,  18, 33, 31,  14]`).
    * `generate_moves()` uses these offsets to generate all possible moves for a piece.
    * To make it easier, we have refactored these objects into separate objects (a piece can have offsets in both objects, but the `PIECE_OFFSETS_REPEATING` are processed within a loop in `generate_moves()`) and re-written `generate_moves()`:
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

```javascript

```

* The `ATTACKS` array.
    * The `OFFSETS` are important for move generation, but we also need to be able to detect when the current player's king is under attack (i.e., "check") or when a square between a king and a rook is being attacked (which means that castling should not be possible).
    * The `ATTACKS` array is used only by the function `attacked()`; it carries information about which pieces are attacking a particular piece taken to be at the center of the board.
    * In terms of its binary representation, each value in the array encodes attacks in each bit. For example, the diagonals are 20 = 010100 because only two pieces can attack a piece located at the center of the array: the bishop and the queen. The mapping between bit positions and pieces is given in the `SHIFTS` object: `const SHIFTS = { p: 0, n: 1, b: 2, r: 3, q: 4, k: 5 };`
    * Therefore, we only need to add a key-value pair to `SHIFTS` for each new piece, where the key is the piece's letter and the value is the next available number (which is the size of the `SHIFTS`, which can be computed with `Object.keys(SHIFTS).length`), and then update the `ATTACKS` array by toggling the appropriate bit.

```javascript
 const ATTACKS = [
    20, 0, 0, 0, 0, 0, 0, 24,  0, 0, 0, 0, 0, 0,20, 0,
     0,20, 0, 0, 0, 0, 0, 24,  0, 0, 0, 0, 0,20, 0, 0,
     0, 0,20, 0, 0, 0, 0, 24,  0, 0, 0, 0,20, 0, 0, 0,
     0, 0, 0,20, 0, 0, 0, 24,  0, 0, 0,20, 0, 0, 0, 0,
     0, 0, 0, 0,20, 0, 0, 24,  0, 0,20, 0, 0, 0, 0, 0,
     0, 0, 0, 0, 0,20, 2, 24,  2,20, 0, 0, 0, 0, 0, 0,
     0, 0, 0, 0, 0, 2,53, 56, 53, 2, 0, 0, 0, 0, 0, 0,
    24,24,24,24,24,24,56,  0, 56,24,24,24,24,24,24, 0,
     0, 0, 0, 0, 0, 2,53, 56, 53, 2, 0, 0, 0, 0, 0, 0,
     0, 0, 0, 0, 0,20, 2, 24,  2,20, 0, 0, 0, 0, 0, 0,
     0, 0, 0, 0,20, 0, 0, 24,  0, 0,20, 0, 0, 0, 0, 0,
     0, 0, 0,20, 0, 0, 0, 24,  0, 0, 0,20, 0, 0, 0, 0,
     0, 0,20, 0, 0, 0, 0, 24,  0, 0, 0, 0,20, 0, 0, 0,
     0,20, 0, 0, 0, 0, 0, 24,  0, 0, 0, 0, 0,20, 0, 0,
    20, 0, 0, 0, 0, 0, 0, 24,  0, 0, 0, 0, 0, 0,20
  ];
```

* The `RAYS` array.
    * The `ATTACKS` array is used to determine whether a square is under attack, but it is possible that an attack (by an enemy rook, bishop or queen) is being blocked by a piece on an intermediate square.
    * The `RAYS` array gives offsets ..
    * 
```javascript
  const RAYS = [
     17,  0,  0,  0,  0,  0,  0, 16,  0,  0,  0,  0,  0,  0, 15, 0,
      0, 17,  0,  0,  0,  0,  0, 16,  0,  0,  0,  0,  0, 15,  0, 0,
      0,  0, 17,  0,  0,  0,  0, 16,  0,  0,  0,  0, 15,  0,  0, 0,
      0,  0,  0, 17,  0,  0,  0, 16,  0,  0,  0, 15,  0,  0,  0, 0,
      0,  0,  0,  0, 17,  0,  0, 16,  0,  0, 15,  0,  0,  0,  0, 0,
      0,  0,  0,  0,  0, 17,  0, 16,  0, 15,  0,  0,  0,  0,  0, 0,
      0,  0,  0,  0,  0,  0, 17, 16, 15,  0,  0,  0,  0,  0,  0, 0,
      1,  1,  1,  1,  1,  1,  1,  0, -1, -1,  -1,-1, -1, -1, -1, 0,
      0,  0,  0,  0,  0,  0,-15,-16,-17,  0,  0,  0,  0,  0,  0, 0,
      0,  0,  0,  0,  0,-15,  0,-16,  0,-17,  0,  0,  0,  0,  0, 0,
      0,  0,  0,  0,-15,  0,  0,-16,  0,  0,-17,  0,  0,  0,  0, 0,
      0,  0,  0,-15,  0,  0,  0,-16,  0,  0,  0,-17,  0,  0,  0, 0,
      0,  0,-15,  0,  0,  0,  0,-16,  0,  0,  0,  0,-17,  0,  0, 0,
      0,-15,  0,  0,  0,  0,  0,-16,  0,  0,  0,  0,  0,-17,  0, 0,
    -15,  0,  0,  0,  0,  0,  0,-16,  0,  0,  0,  0,  0,  0,-17
  ];
```

The downside with this approach is that there are only 26 piece possibilities since we are using FEN strings.


***

## `chessboard.jsx`