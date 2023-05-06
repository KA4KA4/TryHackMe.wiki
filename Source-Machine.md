start with nmap and write (nmap -sV ip )

![1](https://user-images.githubusercontent.com/101402676/236613768-10929b6c-4f03-4a3e-99f6-83fb69272ee9.png)



there are two ports open on this machine, open browser and write ip and add port number beside ip (https://ip:10000)


![2](https://user-images.githubusercontent.com/101402676/236613107-4383fd85-744b-4b85-9aa2-d803ad85646e.png)


![3](https://user-images.githubusercontent.com/101402676/236613563-e47a1a40-2c92-4a5d-ba43-b444c585166f.png)






and open webmin page ...

webmin is opensource and web-based management system. This works on ubuntu operating system it can control anything on the system such as users,disks ,services,change ip address, configure WAF,manage database and configuration files. the vulenrability here is weak configurations leds to rce vulenrabiliy.

there is module exist on Metasploit flamework e will get shell from this..


on your terminal write 
msfconole 


![4](https://user-images.githubusercontent.com/101402676/236614352-a2e7c48d-9b73-4c19-8be5-daaa4c609d07.png)



search on webmin and chose the last one (use exploit/linux/http/webmin_backdoor)



![5](https://user-images.githubusercontent.com/101402676/236614446-08108675-0d24-49b7-a89e-150544af3207.png)


press info to know requirment 


![6](https://user-images.githubusercontent.com/101402676/236614538-146e7481-8a70-4c4b-938c-b199281679f9.png)



there are 4 requirments to configure and tart shell 
RHOSTS  >>> ip victim machine 
LHOSTS  >>> your ip machine 
set SSL >>> enable ssl certificate



![7](https://user-images.githubusercontent.com/101402676/236614828-9aeff951-2e91-4fc8-aae0-dce85459ff2e.png)





and run 



![8](https://user-images.githubusercontent.com/101402676/236614903-88079631-f095-4bc5-8d28-60c55f095ecf.png)








and now we are on victim machine, write shell to get shell session and whoami 




![9](https://user-images.githubusercontent.com/101402676/236615068-63ce2357-cbe2-45e9-93e0-16a244b68cb6.png)





![10](https://user-images.githubusercontent.com/101402676/236615132-0e46caec-f1a7-434e-bc52-d25c840d5524.png)





now we want to get the first flag so enter home and dark user and open user.txt file 





![11](https://user-images.githubusercontent.com/101402676/236615241-f7dbc419-ea74-443b-b8a9-9d1b2f2eb9a0.png)





this is the first flag 👍 





Since we are a root user we don't need prvilage scalations so enter root and open root.txt file and will get root flag 




![12](https://user-images.githubusercontent.com/101402676/236615468-3d965c12-8f5a-4b6d-9421-3dfa7bf2ed7a.png)





now we get root flag 🥇 



see you later thankyou. 



 
 



