
10. Напишете програма, която извлича от XML файл всичкия текст без таговете. Примерен входен файл:

<?xml version="1.0"><student><name>Pesho</name> 
<age>21</age><interests count="3"><interest> Games</instrest><interest>C#</instrest>
<interest> Java</instrest></interests></student>
Примерен резултат:

Pesho
21
Games
C#
Java

import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintStream;
import java.util.Arrays;

public class Darik {

public static void main(String[] args) throws IOException {
		
	String file = "C:\\Users\\viki\\Desktop\\buky\\test.txt";
	String newFile = "C:\\Users\\viki\\Desktop\\buky\\zad3.txt";
	FileInputStream fis = null;
	BufferedReader br = null;
	PrintStream ps = null;
	
	fis = new FileInputStream(file);
	br = new BufferedReader(new InputStreamReader(fis));
	String line = br.readLine();
	String text = line;
	
	while ((line = br.readLine()) != null) {
		text = text + line + "\n";
	}
	//remove all characters between "< and >"
	text = text.replaceAll("<.*?>"," ");
	//remove duplicate spaces and put one
	text = text.replaceAll("\\s+"," ");
	String[] words = text.split(" ");
	System.out.println(Arrays.toString(words));
	ps = new PrintStream(newFile);
	for (String word : words) {
	ps.println(word);
	}
	br.close();
	ps.close();
	}
}