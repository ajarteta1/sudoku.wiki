/*

To change this template, choose Tools | Templates
and open the template in the editor. */ package sudoku;

import java.util.Random;

/**
 * *
 *
 * @author ajarteta
 */
public class Sudoku {

    /**
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Crear c = new Crear();
        c.crear();
    }
}


/*

To change this template, choose Tools | Templates
and open the template in the editor. */ package sudoku;

import java.util.Random;

/**
 * *
 *
 * @author ajarteta
 */
public class Crear {

    int sudoku[][] = new int[9][9];
    int  c, v, p;
    Random r = new Random();
    Verificar ver = new Verificar();

    public void crear() {
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {

                sudoku[i][j] = 0;
            }

        }
        for (int k = 0; k < 3; k++) {
            for (int i = 0; i < 3; i++) {
                for (int j = 0; j < 3; j++) {
                    p = 1 + r.nextInt(9);
                    c = i* 3 + r.nextInt(3);
                    v = j* 3 + r.nextInt(3);
                    if (sudoku[c][v] == 0) {
                        sudoku[c][v] = p;
                    } else {
                        while (sudoku[c][v] != 0) {
                            c = i * 3 + r.nextInt(2);
                            v = j * 3 + r.nextInt(2);
                        }
                        sudoku[c][v] = p;
                    }
                    while (ver.verificar(sudoku, c, v) == false) {
                        p = 1 + r.nextInt(9);
                        sudoku[c][v] = p;

                    }
                }
            }
        }
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                System.out.println(sudoku[i][j]);
            }
            System.out.println("-----------------------");
        }

    }

}




/*

To change this template, choose Tools | Templates
and open the template in the editor. */ package sudoku;

/**
 * *
 *
 * @author ajarteta
 */
public class Verificar {

    public boolean verificar(int M[][], int fil, int col) {
        for (int j = 0; j < 9; j++) {
            if (j != col) {
                if (M[fil][j] == M[fil][col]) {
                    return false;

                }
            }
        }
        for (int i = 0; i < 9; i++) {
            if (i != fil) {
                if (M[i][col] == M[fil][col]) {
                    return false;
                }
            }
        }

        for (int i = 3 * (fil / 3); i < 3 + 3 * (fil / 3); i++) {
            for (int j = 3 * (col / 3); j < 3 + 3 * (col / 3); j++) {
                if (i != fil && j != col) {
                    if (M[i][j] == M[fil][col]) {
                        return false;
                    }
                }
            }
        }
        return true;
    }
}


