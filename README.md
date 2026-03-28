import java.util.Scanner;

public class series {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);

        System.out.print("Enter rows for Matrix A: ");
        int r1 = in.nextInt();

        System.out.print("Enter column for Matrix A: ");
        int c1 = in.nextInt();

        System.out.print("Enter rows for Matrix B: ");
        int r2 = in.nextInt();

        System.out.print("Enter column for Matrix B: ");
        int c2 = in.nextInt();

        int[][] A = new int[r1][c1];
        int[][] B = new int[r2][c2];
        int[][] Product = new int[r1][c2];

        System.out.println("Enter values of Matrix A:");
        for (int i = 0; i < r1; i++) 
        {
            for (int j = 0; j < c1; j++) 
            {
                A[i][j] = in.nextInt();
            }
        }

        System.out.println("Enter values of Matrix B:");
        for (int i = 0; i < r2; i++) 
        {
            for (int j = 0; j < c2; j++) 
            {
                B[i][j] = in.nextInt();
            }
        }

        for (int i = 0; i < r1; i++) {
            for (int j = 0; j < c2; j++) 
            {
                for (int k = 0; k < c1; k++) 
                {
                    Product[i][j] += A[i][k] * B[k][j];
                }
            }
        }

        

        System.out.println("Resultant Matrix:");
        for (int[] row : Product) 
        {
            for (int element : row) 
            {
                System.out.print(element + " ");
            }
            System.out.println();
        }
        
        in.close();
    }
}
