/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
package sudoku;

import java.util.Random;

/**
 *
 * @author ajarteta
 */
public class Sudoku {

    /**
     * @param args the command line arguments
     */
    
    public static void main(String[] args) {
       Crear c=new Crear();
       c.crear();
    }
}

/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
package sudoku;

import java.util.Random;

/**
 *
 * @author ajarteta
 */
public class Crear {

    int sudoku[][] = new int[9][9];
    int limite = 0;
    Random r = new Random();
    Verificar ver = new Verificar();

    public void crear() {


        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                sudoku[i][j] = 1 + r.nextInt(limite + 8);

                while (ver.verificar(sudoku, i, j) == false) {
                    sudoku[i][j] = 1 + r.nextInt(limite + 8);
                                    System.out.println(1 + r.nextInt(limite + 8));
                }
                System.out.println(sudoku[i][j]);


            }

        }
    }
}

/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
package sudoku;

/**
 *
 * @author ajarteta
 */
public class Verificar {

    public boolean verificar(int M[][], int fil, int col) {
        for (int j = 0; j < 9; j++) {
            if (M[fil][j] == M[fil][col]) {
                System.out.println("no");
                return false;
                
            }

        }
        for (int i = 0; i < 9; i++) {
            if (M[i][col] == M[fil][col]) {
                System.out.println("no");
                return false;
            }

        }
        
        for (int i = 3*(fil/3); i < 3+3*(fil/3); i++) {
            for (int j = 3*(col/3); j < 3+3*(col/3); j++) {
                if (M[i][j] == M[fil][col]) {
                System.out.println("no");
                return false;
                }
            }
  
        }
        return true;

    }
}
