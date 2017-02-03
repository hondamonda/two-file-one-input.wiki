Welcome to the two-file-one-input wiki!

2.    Напишете програма, която съединява два текстови файла и записва резултата в трети файл.


 
   import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintStream;

public class exam {

	public static void main(String[] args) throws IOException {
		
		String fileOne = "C:\\Users\\viki\\Desktop\\buky\\test.txt";
		String fileTwo = "C:\\Users\\viki\\Desktop\\buky\\razhod.txt";
		
		String allFiles = readFile(fileOne) + "\n" + readFile(fileTwo);
		
		PrintStream ps = new PrintStream("C:\\Users\\viki\\Desktop\\buky\\allFiles.txt");

		String lines[] = allFiles.split("\\r?\\n");
		for (String line : lines) {
		ps.println(line);
		}
		ps.close();
		
	}
	
	
		public static String readFile(String file) throws IOException {
			
		FileInputStream fis = new FileInputStream(file);
		BufferedReader br = new BufferedReader(new InputStreamReader(fis));
		String lineText = null;
		String text = br.readLine();
		while((lineText = br.readLine()) != null) {
			text = text + "\n" + lineText;
		}
		br.close();
		return text;
	}
}	
