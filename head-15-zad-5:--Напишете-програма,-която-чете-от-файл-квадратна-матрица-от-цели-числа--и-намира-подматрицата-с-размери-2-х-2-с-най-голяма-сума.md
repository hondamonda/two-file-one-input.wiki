5.    Напишете програма, която чете от файл квадратна матрица от цели числа
 и намира подматрицата с размери 2 х 2 с най-голяма сума и записва тази сума в отделен текстов файл. 
Първият ред на входния файл съдържа големината на записаната матрица (N). 
Следващите N реда съдържат по N числа, разделени с интервал.
Примерен входен файл:

4
2 3 3 4
0 2 3 4
3 7 1 2
4 3 3 2
-------------------------------------------------
import java.io.File;
import java.io.FileNotFoundException;
import java.io.PrintStream;
import java.util.ArrayList;
import java.util.Scanner;

public class exam {

	public static void main(String[] args){
		
		String file = "C:\\Users\\viki\\Desktop\\buky\\test.txt";
		PrintStream ps = null;
		Scanner scan = null;
		
		try {
			scan = new Scanner(new File(file));
		} catch (FileNotFoundException e) {
			System.out.println("File" + file + "not found!");
		}
		ArrayList<String> al = new ArrayList<String>();
		while (scan.hasNext()) {
			al.add(scan.next());
		}
		int a = Integer.parseInt(al.get(0));
		al.remove(0);
		
		int[][] matrix = new int[a][a];
		for (int row = 0; row < a; row++) {
			for(int col = 0; col < a; col++) {
				matrix[row][col] = Integer.parseInt(al.get(0));
				al.remove(0);
			}
		}
		
		int bestSum = 0;
		int bestRow = 0;
		int bestCol = 0;
		for (int row = 0; row < a -1; row++) {
			for(int col = 0; col < a - 1; col++) {
				int sum = matrix[row][col] + matrix[row][col+1] +
						matrix[row+1][col] + matrix[row+1][col+1];
				if (sum > bestSum) {
					bestSum = sum;
					bestRow = row;
					bestCol = col;
				}
			}
		}
		try {
			ps = new PrintStream("C:\\Users\\viki\\Desktop\\buky\\zad3.txt");
		} catch (FileNotFoundException e) {
			System.out.println("File2 not found");
		}
		ps.println("Best platform is:");
		ps.printf("%d%d%n%d%d%n",matrix[bestRow][bestCol], matrix[bestRow][bestCol+1],
				   matrix[bestRow+1][bestCol],matrix[bestRow+1][bestCol+1]);
		ps.printf("Sum is = %d", matrix[bestRow][bestCol] + matrix[bestRow][bestCol+1] +
				   matrix[bestRow+1][bestCol] + matrix[bestRow+1][bestCol+1]);
		
	}
}	
