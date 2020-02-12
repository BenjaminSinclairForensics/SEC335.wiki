
### Overview
Login cracker, super robust.

### Examples
``  

### Important Flags

  -R        restore a previous aborted/crashed session  
  -S        perform an SSL connect  
  -s PORT   if the service is on a different default port, define it here  
  -l LOGIN or -L FILE  login with LOGIN name, or load several logins from FILE  
  -p PASS  or -P FILE  try password PASS, or load several passwords from FILE  
  -x MIN:MAX:CHARSET  password bruteforce generation, type "-x -h" to get help  
  -e nsr    try "n" null password, "s" login as pass and/or "r" reversed login  
  -u        loop around users, not passwords (effective! implied with -x)  
  -C FILE   colon separated "login:pass" format, instead of -L/-P options  
  -M FILE   list of servers to be attacked in parallel, one entry per line  
  -o FILE   write found login/password pairs to FILE instead of stdout  
  -f / -F   exit when a login/pass pair is found (-M: -f per host, -F global)  
  -t TASKS  run TASKS number of connects in parallel (per host, default: 16)  
  -w / -W TIME  waittime for responses (32s) / between connects per thread  
  -4 / -6   prefer IPv4 (default) or IPv6 addresses  
  -v / -V / -d  verbose mode / show login+pass for each attempt / debug mode  
  -U        service module usage details  
  server    the target server (use either this OR the -M option)  
  service   the service to crack (see below for supported protocols)  
  OPT       some service modules support additional input (-U for module help)  
  
### Tips

  
### Screenshots
![]()