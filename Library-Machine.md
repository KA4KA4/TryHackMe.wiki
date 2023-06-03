Hello again 



first i start use nmap 


![1](https://github.com/KA4KA4/TryHackMe/assets/101402676/c8b2f72e-1ef5-4c56-b257-46a77a800ef0)



there are alot of ports open on on this machine , i tryto narrow my search to get information , i use sv arguments to know service that running on this machine 


![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/34e89098-c5b6-4a81-9282-919d6b270cec)



there are 2 ports running on this machine, lets open this brawser and write the ip address 




![3](https://github.com/KA4KA4/TryHackMe/assets/101402676/f66a533c-18f6-43a5-819c-ff29e60c3394)






![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/90503373-91d3-48d6-87c1-b45607eae3c5)




note that there is user posted on this site  called (meliodas), we can brute force this user by using hydra tool.


![5](https://github.com/KA4KA4/TryHackMe/assets/101402676/1223f04a-a083-4bbd-8c34-60a7abf8bd00)



 


we get password of this user , lets access via ssh 





![6](https://github.com/KA4KA4/TryHackMe/assets/101402676/b0f9e174-8195-44b1-ba13-d67b237e654e)




after that we gert the first flag 



![7](https://github.com/KA4KA4/TryHackMe/assets/101402676/867f4a87-f4ca-4e40-a639-5ca3e9788c37)




 


we need the second flag but before we get that we need to privilage esclation to root user 



lets open bak.py file



![8](https://github.com/KA4KA4/TryHackMe/assets/101402676/7210fb35-b952-4349-aa73-e4ecb90d7028)



it seems like this python file, and we can read that , lets write sudo -l to see privilage of this user 


![9](https://github.com/KA4KA4/TryHackMe/assets/101402676/ac40c4e9-f23c-47b4-9145-ad0bf7ce20d7)



run bak.py file with sudo command 





![10](https://github.com/KA4KA4/TryHackMe/assets/101402676/cc37bacc-5068-4cf2-a5db-f4825d7c8b56)

























