Here's what I understand so far about chess.js (6 November 2019):

The board consists of squares which are represented in the following way:

![image](https://user-images.githubusercontent.com/43935729/68338124-d3264980-00af-11ea-927c-a33f7d7a4082.png)

(The squares in the first row from the top are between 0000 0000 and 0000 0111, the squares in the second row are between 0001 0000 and 0000 0111, ..., the squares in the last row are between 0111 000 and 0111 0111.)

![image](https://user-images.githubusercontent.com/43935729/68431678-ce7d9600-0180-11ea-9e76-22e0b168b2ef.png)

![image](https://user-images.githubusercontent.com/43935729/68431661-c58cc480-0180-11ea-931e-e58196836151.png)


The PAWN_OFFSETS and PIECE_OFFSETS arrays specify the offset when a piece moves from one square to another. For some reason, for the rook, queen and bishop we only consider unit movements (moving by one square at a time). For example, the offsets for the rook are -16,  1,  16, and -1.

The ATTACKS array is a bit mask that specifies whether a piece in a given square can attack a piece located in the center of the array:

![image](https://user-images.githubusercontent.com/43935729/68431404-19e37480-0180-11ea-9f4a-a1003dee3fba.png)

For example, the diagonals are 20 = 010100 because only the queen and the bishop can move diagonally. Notice that along the diagonals the squares closest to the center have value 53 because it includes bishops, queens, pawns and kings, but not knights or rooks (110101)

The bit position of each piece is given in the SHIFTS array:
![image](https://user-images.githubusercontent.com/43935729/68431433-2a93ea80-0180-11ea-8f82-ad5fa3dc0e55.png)
