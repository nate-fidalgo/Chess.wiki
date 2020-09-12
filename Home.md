This wiki is about showing developers and interested people how to uses this java chess project functions

In your main class do the below
<br>
<pre>
<code> 
//Create the chess game , chess gui and show it 
ReplayChess r = new ReplayChess() ;
//From there one can uses all the ReplayChess functions to either play a game or analysis a position
//To analysis a position one could set
r.clearBoard(); //clears the board 
r.setBoardByFEN( "8/8/k7/8/8/8/6K1/8" ) ; //set the chess board to a given fen string configuration
r.allPossibleMoves​(1); // this will show all possible moves for player 1 under this board configuration/state  
r.move​("Ka6b5", 1); // moves the king from a6 square to b5 square for player 1
r.isValidMove​("Kg2b5, 2); //clearly this is invalid move so you would get a return of false
r.isInCheck​(2) ; // test if player 2 is in check returns a false or true based on the result
r.hasNoMoveLeft​(2) ; // this might be used to test if your in a stalemate condition if your isInCheck(..) is false and you have no moves :)

String savethegame = r.getBoardFEN() ; //perhaps you want to save the game to start playing from this point again you can do this
r.setBoardByFEN( savethegame ) ; //Now you can play the game where you left off :)

String pieces[] = r.getPieces​(1) ; // to get all the piece other then king of player1 on the board use this function
String wherethekingis = r.getKing​(1) ; //this gets the king piece where its location is for player 1
</code>
</pre>
<br>

Screenshot of chess program
<br>
![ReplayChess picture!](https://github.com/nate-fidalgo/chess/blob/master/docs/ChessProgramPic.png)

Hope this simple description helps more to come eventually...