Game logic
1. Piece displacement
* Starting from square _A_, what are the possible squares _B_ to which a piece can move?
* What happens to the moving piece on _A_ when a piece is moved from _A_ to _B_? (e.g., the piece is simply transferred from _A_ to _B_)
* What happens to an enemy piece on _B_ when a piece is moved from _A_ to _B_? (e.g., the enemy's piece is removed)
* What happens to pieces in the path from _A_ to _B_? (What about pieces surrounding _A_ or _B_?)
1. Move validation
* Can a piece jump over any pieces on the way from _A_ to _B_?
* Is the move valid if there is an enemy piece on _B_? (For example, in regular chess, a pawn cannot move forward and capture at the same time.)
1. Game-end detection: checkmate, stalemate?
* Does the game end on checkmate, stalemate or insufficient material?
* What are other ways the game can end? (e.g., in king of the hill, you win on checkmate **or** you move your king to the center; in three check, you win on checkmate **or** you check the opponent's king three times total; but in horde, White has only pawns and no king, so White can only lose when he/she runs out of pieces)