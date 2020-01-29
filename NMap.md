### Overview
Discovers open ports, live machines, etc.

### Examples
`nmap 192.168.1.1`  
Scan a single IP  

`nmap 192.168.1.1 192.168.2.1`  
Scan specific IPs

`nmap 192.168.1.1-254`  
Scan a range  


### Important Flags
-iL: Scan targets from a file  

-t#: speed of scan #1-5  

-sn: don't scan ports, only hosts  

-Pn: don't scan hosts, only ports   

-sL: don't scan, only list targets  

-F: only scan top 100 ports (faster)  

-p: scan for specific port or range  

-p-: scan all ports  

-sV: detect version of service running on each port (--version-intensity 0-9 for slower, but more correct)  

-O: detect OS (--max-os-tries 1 to go faster)  

-sC: run script (--script <script>)


  
### Tips
[https://www.stationx.net/nmap-cheat-sheet/](https://www.stationx.net/nmap-cheat-sheet/) is a great resource!  
The vuln, discovery, broadcast scripts seem to not work
  
### Scripting
[https://nmap.org/book/nse-usage.html](https://nmap.org/book/nse-usage.html)  
[https://nmap.org/book/nse.html](https://nmap.org/book/nse.html)  

The -sC command is a good starting place in vulnerability scanning:
![image](https://user-images.githubusercontent.com/60407690/73371446-b56a1a00-4283-11ea-99d4-0a41ea0dfeea.png)  

The default, exploit, brute, vuln, auth scripts are good for vulnerability scanning
  
### Screenshots
![image](https://user-images.githubusercontent.com/60407690/73307893-201c4680-41ed-11ea-89d5-d7f733da909d.png)
![image](https://user-images.githubusercontent.com/60407690/73307929-29a5ae80-41ed-11ea-9cfa-93a0c1a7a953.png)

Using the -Pn flag allowed for netsec2 to be detected. Why does disabling host discovery allow you to discover all the hosts?

![image](https://user-images.githubusercontent.com/60407690/73307948-36c29d80-41ed-11ea-993e-d63f049d88db.png)
![image](https://user-images.githubusercontent.com/60407690/73307980-4346f600-41ed-11ea-9cde-43daf794da83.png)
![image](https://user-images.githubusercontent.com/60407690/73307993-4b069a80-41ed-11ea-89d8-21ff2b886770.png)