#include <stdio.h>

int game[9][9]={
    {4,0,0,0,2,0,0,7,0},
    {8,0,0,5,0,0,0,2,3},
    {0,1,6,3,7,0,0,0,8},
    {2,0,0,4,0,0,0,0,1},
    {5,0,0,0,3,1,4,0,0},
    {0,8,9,0,0,0,0,0,0},
    {0,0,0,0,6,0,1,3,0},
    {0,0,0,0,0,5,2,8,4},
    {0,7,0,2,1,8,0,0,6}
};

void print_game(int game[9][9]);
int validate_game(int game[9][9], int row, int col, int num);
int solver_game(int game[9][9], int row, int col);
void read_game(int game[9][9]);
void fill_empty_places(int game[9][9]);
int fixed[9][9];

int main() {
    
 
    printf("\n\tWelcome to Sudoku Solver\n"); 
     printf("\nInitial Sudoku Board:\n");
    print_game(game); 

    printf("Before reading sudoku board\n"); 
    read_game(game);
    printf("After reading sudoku board\n");
    print_game(game);
    if (solver_game(game, 0, 0)) {
        printf("\nSudoku is solved !!!\n");
        print_game(game);
    } else {
        printf("\nThis Sudoku is not solvable !!!\n");
    }
    ;
    return 0;
}
void fill_empty_places(int game[9][9]) {
    int row , col , num;
    for(;;){
        print_game(game);
        
        printf("enter row (0-8), enter col (0-8), no.(1-9) enter -1 to pause.\n");
        printf("value :");
        scanf("%d",&row);
        
        if (row == -1) {
            printf("Envalid placement.\n");
            break;
    }
    scanf("%d %d", &col, &num);
    if (row >= 0 && row < 9 && col >= 0 && col < 9 && num >= 1 && num <= 9) {
            if (fixed[row][col] == 1) {
    printf("this no. cant be changed\n");
} else {
    game[row][col] = num;
}

        } else {
            printf("Invalid placement.Please try again.\n");
        }
    }
     
    printf("enter -1 to pause.\n");
}

int solver_game(int game[9][9], int row, int col) {
    if (col == 9) {
        if (row == 8) {
            return 1; 
        }
        row++;
        col = 0;
    }
    if (game[row][col] > 0){
        return solver_game(game, row, col + 1);
    }
    for (int i = 1; i <= 9; i++) {
        if (validate_game(game, row, col, i)) {
            game[row][col] = i;
            if (solver_game(game, row, col + 1)) {
                return 1;
            }
            game[row][col] = 0; 
        }
    }
    return 0;
}

int validate_game(int game[9][9], int row, int col, int num){
    for(int i = 0; i < 9; i++) {
        if (game[row][i] == num || game[i][col] == num) {
            return 0; 
        }
    }
    int R = row - row % 3;
    int C = col - col % 3;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (game[i + R][j + C] == num) {
                return 0; 
            }
        }
    }
    return 1; 
}
void read_game(int game[9][9]) {
    printf("Enter the desired number (use 0 for empty cells):\n");
    for (int row = 0; row < 9; row++) {
        for (int col = 0; col < 9; col++) {
            printf("Enter numbers [%d][%d]: ", row + 1, col + 1);
            scanf("%d", &game[row][col]);

            
            if (game[row][col] < 0 || game[row][col] > 9) {
                printf("Invalid answer! Please enter a number between 0 and 9.\n");
                col--;
            }
        }
    }
}

 void print_game(int game[9][9])
{
    printf("\n\n++********++********++********++\n");
    for (int row = 0; row < 9; row++) {
        if (row % 3 == 0 && row != 0) {
            printf("++*********++*********++*********++\n");
        }
        for (int col = 0; col < 9; col++) {
            if (col % 3 == 0) {
                printf("|");
            }
            if (game[row][col] == 0) {
                printf(" # ");
            } else {
                printf(" %d ", game[row][col]);
            }
        }
        printf("|\n");
    }
    printf("++*********++*********++*********++\n");
}
