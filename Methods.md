## main

## update
## gameOver
## window
## initializeBoard
## drawPiece
## paint
## resetPlay
## swapPlayer
## makeMove
## makeKing
## removePiece
## getAvailablePlays
## getUp
## getDown
## checkTeamPiece
## canJump
## getJumpCol
## getJumpRow	
	public int getJumpRow(int row, int col, int row2, int col2){
		if(col > col2 && row > row2 && gameData[row-2][col-2] == 0){
			return row-2;
		}
		else if(col > col2 && row < row2 && gameData[row+2][col-2] == 0){
			return row+2;
		}
		else if(col < col2 && row > row2 && gameData[row-2][col+2] == 0){
			return row-2;
		}
		else
			return row+2;
	}
Parameters: 2 row,col locations  
If a piece exists at row,col and an opponent piece is located at row2,col2, this method returns the row of the jump.