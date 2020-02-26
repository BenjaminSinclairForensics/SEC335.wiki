
### Overview
Incorrectly save bash functions as global variables, and append malicious code to the end of those functions. When the list of variables is read, such as when entering a shell, the malicious code is executed.  

### Examples
`varName='() { echo dummyCommand;}; echo "maliciousCommand"'`  
Creates a variable that acts as a function, consisting of a dummy command, with appended malicious code.  
`export varName`  
Sets varName as a global variable.  
  

### Important Flags

  
### Tips
`echo SHLVL`  
Prints the level of shells that you are currently in.  
  
### Screenshots
![]()