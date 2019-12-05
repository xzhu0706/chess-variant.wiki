Game logic
1. Piece displacement
* Starting from square _A_, what are the possible squares _B_ to which a piece can move?
* What happens to the moving piece on _A_ when a piece is moved from _A_ to _B_? (e.g., the piece is simply transferred from _A_ to _B_)
* What happens to an enemy piece on _B_ when a piece is moved from _A_ to _B_? (e.g., the enemy's piece is removed)
* What happens to pieces in the path from _A_ to _B_? (What about pieces surrounding _A_ or _B_?)
2. Move validation
* Can a piece jump over any pieces on the way from _A_ to _B_?
* Is the move valid if there is an enemy piece on _B_? (For example, in regular chess, a pawn cannot move forward and capture at the same time.)
3. Game-end detection: checkmate, stalemate?
* Does the game end on checkmate, stalemate, insufficient material?
* What are other ways the game can end? (e.g., in king of the hill, you win on checkmate **or** if you move your king to the center; in three check, you win on checkmate **or** if you check the opponent's king three times total; but in horde, White has only pawns and no king, so White can't be checkmated; White loses only when he/she runs out of pieces)

Board interface
* The user interface can be implemented separately from the game logic (i.e., game rules). One thing to consider is whether we want to encode each position (for each variant) as a unique string so that a game position can be loaded just by inputting the string. This would potentially be complex for certain variants, as the usefulness of the typical FEN notation would break for weirder variants.
+ ChessboardJX is a library in pure JavaScript, whereas ChessboardJSX is a library using ReactJS.

For game logic, we might consider implementing a very small chess variant that demonstrates the different aspects of designing a game. I am considering a game with a tiny board (4x4?) in which we have only rooks or bishops and when a piece moves from _A_ to _B_, all pieces in the path from _A_ to _B_ are removed. Per turn, a player would be able to "erase" one row/column/diagonal on the board. Something similar to standard chess but not the same—it tweaks one of the logic rules—and small enough to quickly implement.