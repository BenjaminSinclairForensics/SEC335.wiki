
### Overview
Login cracker, super robust.

### Examples
`hydra -l agoldstein -P amangle.txt http-get://192.168.4.246:80/index.php`  
Logs in to the user agoldstein on http://192.168.4.246:80/index.php and attempts all passwords in amangle.txt  
`hydra -l agoldstein -P amangle.txt -t 4 ssh://192.168.1.123`  
Same as above, but limits to 4 connections at once, and logs in via ssh

### Important Flags

  -R        restore a previous aborted/crashed session  
  -S        perform an SSL connect  
  -s PORT   if the service is on a different default port, define it here  
  -l LOGIN or -L FILE  login with LOGIN name, or load several logins from FILE  
  -p PASS  or -P FILE  try password PASS, or load several passwords from FILE  
  -u        loop around users, not passwords (effective! implied with -x)  
  -o FILE   write found login/password pairs to FILE instead of stdout  
  -f / -F   exit when a login/pass pair is found (-M: -f per host, -F global)  
  -t TASKS  run TASKS number of connects in parallel (per host, default: 16)  
  -w / -W TIME  waittime for responses (32s) / between connects per thread  
  -U        service module usage details  
  server    the target server (use either this OR the -M option)  
  
### Tips

  
### Screenshots
![]()