
3.    Напишете програма, която прочита съдържанието на текстов файл
 и вмъква номерата на редовете в началото на всеки ред и след това записва обратно съдържанието на файла.



	  public static void main(String[] args) throws IOException {
		
		FileInputStream fis = new FileInputStream("C:\\Users\\viki\\Desktop\\buky\\test.txt");
		BufferedReader br = new BufferedReader(new InputStreamReader(fis));
		int count = 1;
		String lineText = null;
		String text = count +" " + br.readLine();
		while ((lineText = br.readLine()) != null) {
			count++;
			text = text + "\n" + count + " " + lineText;
		}
		br.close();

		String lines[] = text.split("\\r?\\n");
                 //reverse array
		for (int i = 0; i < lines.length/2; i++) {
			String temp = lines[i];
			lines[i] = lines[lines.length - 1 - i];
			lines[lines.length - 1 - i] = temp;
		}
		
		PrintStream ps = new PrintStream("C:\\Users\\viki\\Desktop\\buky\\zad3.txt");
		for (String line : lines) {
			ps.println(line);
		}
		ps.close();
	}
   
}