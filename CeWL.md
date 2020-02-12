
### Overview
Spiders a site and makes a list of words to be used in password cracking.

### Examples
`cewl -d 2 -m 5 -w docswords.txt https://example.com`  
Scan to a depth of 2 (-d 2) and use a minimum word length of 5 (-m 5), save the words to a file (-w docswords.txt), targeting the given URL (https://example.com)

### Important Flags
-k, --keep: Keep the downloaded file.  
-d <x>,--depth <x>: Depth to spider to, default 2.  
-m, --min_word_length: Minimum word length, default 3.  
-w, --write: Write the output to the file.  
--with-numbers: Accept words with numbers in as well as just letters.  
  
### Tips
Use RSMangler to convert these words into varied passwords.
  
### Screenshots
![]()