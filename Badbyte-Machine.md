Hello today we will solve the machine called Badbyte ok let's start. 


Task 1)


run machine to get ip address.



****


Task 2) Reconnaissance



- Q- How many ports are open?



by using nmap tool it takes long time for detect port but i use rustscan tool its the same of nmap tool 


run command rustscan -a 10.10.162.213


![1](https://github.com/KA4KA4/TryHackMe/assets/101402676/fabfca41-4b9c-4821-96d2-a60eeb19a36c)




there are two ports open on this machine 

Answer >>> 2 ports



**** 


- Q- What service is running on the lowest open port?

this case indicate that port 22 is ssh 


Anser >>> ssh 




****



- Q- What non-standard port is open?

A non-standard port refers to a port number that is different from the default port number associated with a particular service or protocol When a service or application is configured to use a non-standard port, it means that it is using a port number other than the well-known default port for that service. This can be done for various reasons, such as avoiding conflicts with other services running on the default port, enhancing security by making it harder for attackers to find the service, or complying with specific networking requirements.




after use rustscan port is 30024



****



- Q- What service is running on the non-standard port?

run command nmap -sV -p 30024 10.10.162.213




![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/0c34540e-a997-4944-8f67-f72f7dc47008)


it indicates that port number is running on ftp protocol.



Answer is >>> ftp





****





Task 2) Foothold

 this task is using john the ripper tool, John the Ripper is an Open-Source password security auditing and password recovery tool available for many operating systems.



- Q-

