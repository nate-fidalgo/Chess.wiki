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

<br>

Board configuration for the most moves a player has currently known to be 216
<br>
Below is the GUI board picture of that configuration that obtains 216 along with the` r.allPossibleMoves​(...) ;` list of all the different 
moves for it
<br>
<img src="https://github.com/nate-fidalgo/chess/blob/master/docs/MostPossibleMoveChessGame.png" >
<br>
<br>
The List
<br> Bb1a2  Bb1c2  Bb1d3  Bb1e4  Bb1f5  Nc1a2  Nc1b3  Nc1d3  Nc1e2  Nd1b2  Nd1c3  Nd1e3  Nd1f2  Bg1c5  Bg1d4  Bg1e3  Bg1f2  Bg1h2  Qd2a5  Qd2b2  Qd2b4  Qd2c2  Qd2c3  Qd2d3  Qd2d4  Qd2d5  Qd2d6  Qd2e2  Qd2e3  Qd2f2  Qd2f4  Qd2g2  Qd2g5  Qd2h2  Qd2h6  Qa3a2  Qa3a4  Qa3a5  Qa3a6  Qa3a7  Qa3b2  Qa3b3  Qa3b4  Qa3c3  Qa3c5  Qa3d3  Qa3d6  Qa3e3  Qa3e7  Qa3f8  Qf3b3  Qf3b7  Qf3c3  Qf3c6  Qf3d3  Qf3d5  Qf3e2  Qf3e3  Qf3e4  Qf3f1  Qf3f2  Qf3f4  Qf3f5  Qf3f6  Qf3f7  Qf3f8  Qf3g2  Qf3g3  Qf3g4  Qf3h1  Qf3h3  Qf3h5  Qc4a2  Qc4a4  Qc4a6  Qc4b3  Qc4b4  Qc4b5  Qc4c2  Qc4c3  Qc4c5  Qc4c6  Qc4c7  Qc4c8  Qc4d3  Qc4d4  Qc4d5  Qc4e2  Qc4e4  Qc4e6  Qc4f1  Qc4f4  Qc4f7  Qc4g4  Qc4g8  Qh4d4  Qh4d8  Qh4e4  Qh4e7  Qh4f2  Qh4f4  Qh4f6  Qh4g3  Qh4g4  Qh4g5  Qh4h1  Qh4h2  Qh4h3  Qh4h5  Qh4h6  Qh4h7  Qe5a5  Qe5b2  Qe5b5  Qe5b8  Qe5c3  Qe5c5  Qe5c7  Qe5d4  Qe5d5  Qe5d6  Qe5e2  Qe5e3  Qe5e4  Qe5e6  Qe5e7  Qe5e8  Qe5f4  Qe5f5  Qe5f6  Qe5g3  Qe5g5  Qe5g7  Qe5h2  Qe5h5  Qb6a5  Qb6a6  Qb6a7  Qb6b2  Qb6b3  Qb6b4  Qb6b5  Qb6b7  Qb6b8  Qb6c5  Qb6c6  Qb6c7  Qb6d4  Qb6d6  Qb6d8  Qb6e3  Qb6e6  Qb6f2  Qb6f6  Qg6c2  Qg6c6  Qg6d3  Qg6d6  Qg6e4  Qg6e6  Qg6e8  Qg6f5  Qg6f6  Qg6f7  Qg6g2  Qg6g3  Qg6g4  Qg6g5  Qg6g7  Qg6g8  Qg6h5  Qg6h6  Qg6h7  Qd7a4  Qd7a7  Qd7b5  Qd7b7  Qd7c6  Qd7c7  Qd7c8  Qd7d3  Qd7d4  Qd7d5  Qd7d6  Qd7d8  Qd7e6  Qd7e7  Qd7e8  Qd7f5  Qd7f7  Qd7g4  Qd7g7  Qd7h3  Qd7h7  Ra8a4  Ra8a5  Ra8a6  Ra8a7  Ra8b8  Ra8c8  Ra8d8  Ra8e8  Ra8f8  Ra8g8  Rh8b8  Rh8c8  Rh8d8  Rh8e8  Rh8f8  Rh8g8  Rh8h5  Rh8h6  Rh8h7  Ke1e2  Ke1f1  Ke1f2  total amount of possible moves is 216
<br>
<br>
### On a different note
<br>
For AI/machine learning engines like stockfish they uses these depth settings to set the computer difficulty
<br>
<ul>
<li>AI level 1: skill 3/20, depth 1, 50ms</li>
<li>AI level 2: skill 6/20, depth 2, 100ms</li>
<li>AI level 3: skill 9/20, depth 3, 150ms</li>
<li>AI level 4: skill 11/20, depth 4, 200ms</li>
<li>AI level 5: skill 14/20, depth 6, 250ms</li>
<li>AI level 6: skill 17/20, depth 8, 300ms</li>
<li>AI level 7: skill 20/20, depth 10, 350ms</li>
<li>AI level 8: skill 20/20, depth 12, 400ms</li>
</ul>

<br>
Hope this simple description helps more to come eventually...