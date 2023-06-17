# 八個皇后問題(DFS)
```
def eight_queens(board):
  # Check if the board is valid.
  if not is_valid(board):
    return False
  # Recursively place the remaining queens.
  for i in range(8):
    for j in range(8):
      if is_valid(board, i, j):
        board[i][j] = 1
        if eight_queens(board):
          return True
        board[i][j] = 0
  # The puzzle was not solved.
  return False
def is_valid(board, row, col):
  """
  Checks if the given row and column are valid for placing a queen.
  Returns:
    A boolean value indicating whether or not the position is valid.
  """
  # Check if the queen is attacking any other queens.
  for i in range(row):
    if board[i][col] == 1:
      return False
    if col - i >= 0 and board[i][col - i] == 1:
      return False
    if col + i < 8 and board[i][col + i] == 1:
      return False
  # The position is valid.
  return True
```