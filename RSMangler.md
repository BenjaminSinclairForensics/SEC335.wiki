
### Overview
Takes a wordlist and outputs a list of varied ("mangled") words to be used as passwords.

### Examples
`rsmangler -f ~/infile.txt -x 12 -m 5 -o output.txt`  
`cat ~/infile.txt | rsmangler -f  -x 12 -m 5 -o > output.txt`  
mangles words in infile.exe with a max length of 12 and min length of 5 and output to outfile.txt

### Important Flags
--file, -f: the input file, use - for STDIN  
--output, -o: the output file, use - for STDOUT  
--max, -x: maximum word length  
--min, -m: minimum word length  
--perms, -p: permutate all the words  
--double, -d: double each word  
--reverse, -r: reverser the word  
--leet, -t: l33t speak the word  
--full-leet, -T: all posibilities l33t  
--capital, -c: capitalise the word  
--upper, -u: uppercase the word  
--lower, -l: lowercase the word  
--swap, -s: swap the case of the word  
--ed, -e: add ed to the end of the word  
--ing, -i: add ing to the end of the word  
--punctuation: add common punctuation to the end of the word  
--years, -y: add all years from 1990 to current year to start and end  
--acronym, -a: create an acronym based on all the words entered in order and add to word list  
--common, -C: add the following words to start and end: admin, sys, pw, pwd  
--pna: add 01 - 09 to the end of the word  
--pnb: add 01 - 09 to the beginning of the word  
--na: add 1 - 123 to the end of the word  
--nb: add 1 - 123 to the beginning of the word  
--force: don't check output size  
--space: add spaces between words  
  
### Tips
SWITCHES TURN THAT OPTION OFF, not on as usual.  
Might have to use ">" to output
  
### Screenshots
![]()