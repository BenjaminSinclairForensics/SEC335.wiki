
### Overview
A webservice-based vulnerability scanner

### Examples
`openvas-start`  
starts openVAS service  

'netstat -nltp'  
should show your that the openvasd, openvasmd, and gsad services are running - make note of the gsad port (probably 9392)
  
### Tips
Log in on webserver to 127.0.0.1:<gsadPort>  
Create target via Configuration>Targets, click the star button  
Name and assign IP (hosts manual)  
Create a new scan via Scan management>Tasks, click on star button  
Name, select target, select full and fast scan config  
Start scan  
Click on date to view report
  
### Screenshots
![]()