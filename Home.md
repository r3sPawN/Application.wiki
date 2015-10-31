`#include <iostream>`
`#include <string>`

`using namespace std;`

`const int maxRow = 50;`
`const int maxCol = 50;`

`char matrix[maxRow][maxCol];`

`bool FindWord( int dirRow, int dirCol, int incI, int incJ, string word, int row, int col )`
`{`
    `int i = 0;`

    `while ( dirRow >= 0 && dirRow < row && dirCol >= 0 && dirCol < col )`
    `{`
        `if ( matrix[dirRow][dirCol] == word[i] )`
        `{`
            `i++;`
            `if ( i == word.length() )`
                `return true;`
        `}`
        `else`
        `{`
            `return false;`
        `}`

        `dirCol += incI;`
        `dirCol += incJ;`
    `}`
    `return false;`
`}`

`int Words( int row, int col, string input )`
`{`
    `int wordnumb = 0;`
    `int dir[8][2] = { {1,1}, {1,-1}, {-1,1}, {0,1}, {0,-1}, {1,0}, {-1,0}, {-1,-1} };`
    `for (int i = 0; i < row; i++)`
    `{`
        `for (int j = 0; j < col; j++)`
        `{`
            `cin >> matrix[i][j];`
        `}`
    `}`
    `for (int i = 0; i < row; i++)`
    `{`
        `for (int j = 0; j < col; j++)`
        `{`
            `if ( matrix[i][j] == input[0] )`
            `{`
                `for ( int k = 0; k < 8; k++ )`
                `{`
                    `if( FindWord(i,j,dir[k][0],dir[k][1],input,row,col) )`
                        `wordnumb ++;`
                `}`
            `}`
        `}`
    `}`
    `cout<<"There are  "<<wordnumb<< "maches!"<< endl;`
`}`


`int main()`
`{`
    `int a = 4;`
    `int b = 3;`
    `Words(a,b,"dog");`
    `return 0;`
`}`
