# Variant ideas, resources, and projects

## Some Other chess variant projects to draw inspiration from:

[Real Time Chess](https://github.com/PetterS/realtimechess): not turn-based, but real time

[Hexagonal Chess](https://github.com/Red-mar/CrossChess): not rectangular, but hexagonal

["Nuclear" Chess](https://github.com/karlb/nuclearchess)
* Full Blast: When a capture is made, both pieces and all pieces on adjacent squares are removed from play.
* Keep Pawns: When a capture is made, both pieces and all non-pawn pieces on adjacent squares are removed from play.
* Dead Square: When a capture is made, both pieces and all non-pawn pieces on adjacent squares are removed from play.

[Chess with Special Piece Powers](https://github.com/codyatschool/kingfortress)

[Chessparnado](https://github.com/DaniloNovakovic/Chesspernado)
* Original game inspired by Chess, Tetris, and Plants vs Zombies

Alice Chess
* https://en.wikipedia.org/wiki/Alice_Chess
* https://www.chessvariants.com/other.dir/alice.html
* Uses two chess boards (or one 8x16 board ?)
* Maybe too ambitious, but certainly would be one of the most interesting variants if we implemented it correctly

<hr/>
Additions from 9 November 2019:

+ Extinction chess (tagline: **win by capturing every piece of the same type**) https://en.wikipedia.org/wiki/Extinction_chess
+ Antichess/Losing chess (tagline: **win by losing all your pieces**)
+ Rifle chess (http://www.pion.ch/echecs/variante.php?rubrique=regles#regles&hauteur_ecran=1056&largeur_ecran=1855)
+ Grid chess (https://en.wikipedia.org/wiki/Grid_chess)

Extinction chess only involves changing the conditions for winning, so it seems doable.

Antichess also seems doable: disable check and checkmate, add the winning condition whereby you win if you lose all your pieces, and force each player to only make capturing moves of at least one capturing move is available.

In rifle chess, there are two ways to capture a piece: the normal way (where the capturing piece moves to the captured piece's square) or the "rifle" way (the capturing piece does not move to the captured piece's square). There are two versions: one in which captures are not compulsory and one in which they are. Making captures compulsory mitigates the dominance of having a dominant queen (for example) in the center of the board: if the queen must capture a piece if one is available to be captured (as in losing chess), then it it is effectively paralyzed.

Additions from 10 November 2019:


Variants with rules that can be easily transferred to other variants:
+ Pocket knight chess: each player has a single knight that he/she can add to any empty square on the board once (instead of making a move).
+ Progressive chess: each player makes one more move than the the other player recently made (White makes 1 move, then Black makes 2 moves, then White makes 3 moves, etc.); if you check the king on any move, you give up your turn (and if your king is in check, your first move must stop the check).
+ Another idea is to implement unorthodox chess pieces (aka "fairy" pieces). One example of such a piece is a pawn that moves diagonally and captures forwardly (as opposed to moving forwardly and capturing diagonally). "Berolina" chess is just like standard chess but all the pawns are like that. Any variant could then be created by putting any number/combination of these unorthodox pieces on the board.
+ Extinction chess: this only requires the addition a winning rule (that's unlikely to clash with any other variant rule)

# General links/resources:
* https://www.chessvariants.com: no live multiplayer games, only "correspondence" (asynchronous) games and playing against yourself, but a lot of documentation and resources
* http://www.pathguy.com/chess/ChessVar.html (only works for Internet Explorer and Safari)
* https://www.greenchess.net/en/
