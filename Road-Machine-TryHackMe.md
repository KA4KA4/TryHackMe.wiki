Hello this is my first writeup in Pen testing and CTF in TryHackMe. I will get straight into the matter. let's start



## information gathering & reconnaissance




**** first thing happens in pen testing and ctf is reconnaissance. so, i used rustscan tool via this command:-
       rustscan -a 10.10.37.236


****and result is :-
       Open 10.10.37.236:22
       Open 10.10.37.236:80
       



    there are 2 ports open on this machine, open browser and write ip machine, and open this page 










* use dir tool, write 

   gobuster dir -u http://10.10.37.236 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt 


result:-
  /assets (Status: 301)
  /v2 (Status: 301)
  /server-status (Status: 403)
  /phpMyAdmin (Status: 301)




write in the URL path /V2, it opened login page, but we don't have account. i tried some of vulnerability but didn't get any. in here regist as regular user and browse profile 


after enter edit profile 




  










