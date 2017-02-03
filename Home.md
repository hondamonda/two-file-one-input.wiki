Welcome to the two-file-one-input wiki!

2.    Напишете програма, която съединява два текстови файла и записва резултата в трети файл.


import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintStream;
import java.util.ArrayList;

public class exam {

	public static void main(String[] args) throws IOException {
		
		String fileOne = "C:\\Users\\viki\\Desktop\\buky\\test.txt";
		String fileTwo = "C:\\Users\\viki\\Desktop\\buky\\razhod.txt";
		
		StringBuilder sb = new StringBuilder();
		String allFiles = readFile(fileOne) + sb.append("\n") + readFile(fileTwo);
		
		PrintStream ps = new PrintStream("C:\\Users\\viki\\Desktop\\buky\\allFiles.txt");
                // Split Java String by New Line 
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
			StringBuilder sb = new StringBuilder();
			text = text + sb.append("\n") + lineText;
		}
		br.close();
		return text;
	}
}