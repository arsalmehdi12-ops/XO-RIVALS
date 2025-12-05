# XO-RIVALS
Play XO Rivals in C++! Includes sound effects for victory and draws for an interactive experience.





#include <iostream>
#include <windows.h>
#include <mmsystem.h>
#include <limits>

using namespace std;

// Board and players
char board[3][3];
string player1, player2;

// ANSI color codes
const string RED = "\033[1;31m";
const string BLUE = "\033[1;34m";
const string RESET = "\033[0m";

// board initialize kia ha 
void initializeBoard() {
    char num = '1';
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            board[i][j] = num++;
}

// board display kia ha
void displayBoard() {
    cout << "\n";
    for (int i = 0; i < 3; i++) {
        cout << " ";
        for (int j = 0; j < 3; j++) {
            if (board[i][j] == 'X') cout << RED << board[i][j] << RESET;
            else if (board[i][j] == 'O') cout << BLUE << board[i][j] << RESET;
            else cout << board[i][j];

            if (j < 2) cout << " | ";
        }
        cout << "\n";
        if (i < 2) cout << "-----------\n";
    }
    cout << "\n";
}

// Check kro if a player won
bool checkWinFor(char player) {
    for (int i = 0; i < 3; i++) {
        if ((board[i][0] == player && board[i][1] == player && board[i][2] == player) || 
            (board[0][i] == player && board[1][i] == player && board[2][i] == player))
            return true;
    }

    if ((board[0][0] == player && board[1][1] == player && board[2][2] == player) ||
        (board[0][2] == player && board[1][1] == player && board[2][0] == player))
        return true;

    return false;
}

// Draw check kro
bool checkDraw() {
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            if (board[i][j] != 'X' && board[i][j] != 'O')
                return false;
    return true; // full board = draw
}

// Player ki moves
void makeMove(char currentPlayer, const string& currentName) {
    int choice;
    while (true) {
        cout << currentName << "'s turn (" << currentPlayer << "). Enter cell (1-9): ";
        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input! Enter a number 1-9.\n";
            continue;
        }
        if (choice < 1 || choice > 9) {
            cout << "Invalid! Enter 1-9.\n";
            continue;
        }

        int row = (choice - 1) / 3;
        int col = (choice - 1) % 3;

        if (board[row][col] == 'X' || board[row][col] == 'O') {
            cout << "Cell taken! Try another!\n";
        } else {
            board[row][col] = currentPlayer;
            break;
        }
    }
}

// Winning  sound — fixed
void playWinningMusic() {
    PlaySound(NULL, 0, 0);  
    PlaySound(TEXT("D:\\Coding\\project\\champions-victory-winner-background-music-414706.wav"),
              NULL, SND_FILENAME | SND_ASYNC);
}

// draw sound — fixed
void playDrawMusic() {
    PlaySound(NULL, 0, 0);  
    PlaySound(TEXT("D:\\Coding\\project\\round-draw.wav"),
              NULL, SND_FILENAME | SND_ASYNC);
}

int main() {
    cout << "Enter Player 1 name: ";
    cin >> player1; cin.ignore(numeric_limits<streamsize>::max(), '\n');

    cout << "Enter Player 2 name: ";
    cin >> player2; cin.ignore(numeric_limits<streamsize>::max(), '\n');

    initializeBoard();
    char currentPlayer = 'X';
    string currentName;

    
    cout << "\033[1;36m";
    cout << "=====================================================\n";
    cout << " XO RIVALS" << endl;
    cout << player1 << " = " << RED << "X" << RESET << ", " 
         << player2 << " = " << BLUE << "O" << RESET << "\n";

    while (true) {
        currentName = (currentPlayer == 'X') ? player1 : player2;

        displayBoard();
        makeMove(currentPlayer, currentName);

        // Check WIN first
        if (checkWinFor(currentPlayer)) {
            displayBoard();
            cout << "\nCongrats " << currentName << "! You WIN!\n";
            playWinningMusic();

            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cin.get();
            break;
        }

        // Then check DRAW
        if (checkDraw()) {
            displayBoard();
            cout << "\nGame Draw!\n";
            playDrawMusic();

            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cin.get();
            break;
        }

        // Switch turn
        currentPlayer = (currentPlayer == 'X') ? 'O' : 'X';
    }

    // Stop all sounds
    PlaySound(NULL, 0, 0);

    return 0;
}
