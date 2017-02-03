import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStreamReader;

public class exam {

	public static void main(String[] args) throws IOException {
		
		String fileOne = "C:\\Users\\viki\\Desktop\\buky\\test.txt";
		String fileTwo = "C:\\Users\\viki\\Desktop\\buky\\zad3.txt";
		
		FileInputStream fisOne = new FileInputStream(fileOne);
		FileInputStream fisTwo = new FileInputStream(fileTwo);
		BufferedReader brOne = new BufferedReader(new InputStreamReader(fisOne));
		BufferedReader brTwo = new BufferedReader(new InputStreamReader(fisTwo));
		int countEquals = 0;
		int countDifferent = 0;
		String lineOne = null;
		String lineTwo = null;
		while ((lineOne = brOne.readLine()) != null) {
			lineTwo = brTwo.readLine();
			if (lineOne.equals(lineTwo)) {
				countEquals++;
			} else {
				countDifferent++;
			}
		}
		System.out.println("Equals are " + countEquals + "\n" +
				"Different are " + countDifferent);
		brOne.close();
		brTwo.close();
	}
}	
