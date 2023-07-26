Hello. Today we will solve Takeover Machine on tryhackme . ok let's start. 


first in explain details of machine indicate that name of domain. we ill add in /etc/hosts file which used to translate hostnames to IP addresses.


![3](https://github.com/KA4KA4/TryHackMe/assets/101402676/a4f7ce74-caf3-4980-85b6-e28769f0b120)





****



now use rustscan tool to detect ports that open on machine. 


![1](https://github.com/KA4KA4/TryHackMe/assets/101402676/66c0f7fa-7659-404f-ba42-bbe7e7849964)


it indicates to there are 3 ports open on this machine and open with http and https and ssh . we will use https for accessing via browser. 


****


search for subdomains 


use ffuf tool to get subdomains . 


ffuf -u https://10.10.128.185/ -w /usr/share/wordlists/SecLists/Discovery/DNS/bitquark-subdomains-top100000.txt -H "Host: FUZZ.futurevera.thm"  -fs 4605





![5](https://github.com/KA4KA4/TryHackMe/assets/101402676/2042943c-9938-407b-b739-ca8986344c6b)



****



no add to subdomains to ets/hosts file 

![6](https://github.com/KA4KA4/TryHackMe/assets/101402676/19488b3c-3abe-43f7-86a2-1edf4870a233)




****





now go to the browser and add https://support.futurevera.thm




![7](https://github.com/KA4KA4/TryHackMe/assets/101402676/be2aa488-39b3-4a93-96ad-37fea46d855e)





accept the request and go to lock mark that beside url connection not secure > more information > view certificate