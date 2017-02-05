7.    Напишете програма, която заменя всяко срещане на подниза "start" с "finish" 
в текстов файл. Можете ли да пренапишете програмата така, 
че да заменя само цели думи? Работи ли програмата за големи фай­лове (примерно 800 MB)?


\\bstart\\b - get only word



----------------------------------------------------------------------------

import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintStream;
import java.util.ArrayList;

public class exam {
	
	public static void main(String[] args) throws IOException {
		
		String oldWord = "\\bstart\\b";
		String word = "finish";
		String file = "C:\\Users\\viki\\Desktop\\buky\\test.txt";
		String newFile = "C:\\Users\\viki\\Desktop\\buky\\zad3.txt";
		FileInputStream fis = null;
		BufferedReader br = null;
		PrintStream ps = null;
		
		try {
			fis = new FileInputStream(file);
		} catch (FileNotFoundException e1) {
			System.out.println("Input file " + file +" not found");
		}
		br = new BufferedReader(new InputStreamReader(fis));
		String line = null;
		ArrayList<String> al = new ArrayList<String>();
		while((line = br.readLine()) != null) {
			al.add(line.replaceAll(oldWord, word));
		}
        try {
			ps = new PrintStream(newFile);
		} catch (FileNotFoundException e) {
			System.out.println("Outputfile " + newFile +" not found");
		}
        for (String i : al) {
        	ps.println(i);	
        }
			
		
	}
}