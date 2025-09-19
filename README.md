# tictactoe
[tic_tac_toe.py](https://github.com/user-attachments/files/22418918/tic_tac_toe.py)
# tic_tac_toe.py
board = [" " for _ in range(9)]
def print_board():
    print(f"{board[0]}|{board[1]}|{board[2]}")
    print("-+-+-")
    print(f"{board[3]}|{board[4]}|{board[5]}")
    print("-+-+-")
    print(f"{board[6]}|{board[7]}|{board[8]}")

def check_win(player):
    combos = [
        (0,1,2),(3,4,5),(6,7,8),
        (0,3,6),(1,4,7),(2,5,8),
        (0,4,8),(2,4,6)
    ]
    return any(board[a]==board[b]==board[c]==player for a,b,c in combos)

current = "X"
for _ in range(9):
    print_board()
    move = int(input(f"{current} o'yinchi [0-8]: "))
    if board[move] == " ":
        board[move] = current
        if check_win(current):
            print_board()
            print(f"{current} yutdi!")
            break
        current = "O" if current=="X" else "X"
    else:
        print("Bu joy band!")
else:
    print_board()
    print("Durrang!")
