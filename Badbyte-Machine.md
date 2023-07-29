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



- Q- What username do we find during the enumeration process?



after i found ftp port in previous scan, login with non-standard port to access ftp. run command ftp 10.10.162.213 30024. with default credintial (username anonymous - password annonymous) then use ls 





![3](https://github.com/KA4KA4/TryHackMe/assets/101402676/0309a36d-0268-4a47-a34b-582f9e66c175)



indicate that there are two files inside ftp get that file in my terminal machine , run command get note.txt , then get id_rsa




now we have two file in our machine , open note.txt



![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/d889b1e2-17e0-45ac-874b-fcf3b0dd80f7)



owner leave message to me the he forget his password. Just let me store an ssh key here, and this is username errorcauser




Answer >>> errorcauser



****



- Q- What is the passphrase for the RSA private key?



we need to convert private key to hash, then use john to crack the hash.


To crack ssh private key first use ssh2john for converting , run command /opt/john/ssh2john.py id_rsa > hash



![5](https://github.com/KA4KA4/TryHackMe/assets/101402676/5dc81f51-6754-41fb-a984-50231944b67e)


now it transmitt to file called hash, open hash file :


![6](https://github.com/KA4KA4/TryHackMe/assets/101402676/9abd6d38-b6db-412c-9a60-9cc1a1d1e5fb)


now it's time to crack the hash by using john tool. run command john hash -w=/usr/share/wordlists/rockyou.txt




![7](https://github.com/KA4KA4/TryHackMe/assets/101402676/a39a4814-e575-4108-b306-ba150d18e7ee)


now we get password cupcake


Answer >>> cupcake



****



Login with ssh:



 first we need to change permission of id_rsa file , run command chmod 600 id_rsa



![8](https://github.com/KA4KA4/TryHackMe/assets/101402676/9c718b36-2dfe-44ea-8249-b5f3f40e8477)






now login with ssh protocol , run command 
ssh errorcauser@10.10.139.255 -i id_rsa




![9](https://github.com/KA4KA4/TryHackMe/assets/101402676/8a1733d4-304e-4533-8a01-69f47d0c0a0d)






****




Task 4) Port Forwarding


Port forwarding is a networking technique that allows inbound network traffic to be redirected from one IP address and port to another IP address and port . It is commonly used to enable remote access to devices or services on a private network from the internet.



after login with ssh write ls command for display directories then open note.txt



![10](https://github.com/KA4KA4/TryHackMe/assets/101402676/e1dc16e1-8d2c-4d65-91c6-22fdd1a6dea8)




message says (Hi Error!
I've set up a webserver locally so no one outside could access it.
It is for testing purposes only.  There are still a few things I need to do like setting up a custom theme.
You can check it out, you already know what to do.
-Cth)


this mean we need login to ssh with dynamic port forwarding.


