First i start scan 





![1](https://github.com/KA4KA4/TryHackMe/assets/101402676/daa61d8e-20af-460c-bcf6-15a52d991a0e)





Q- How many ports are open?

Answer >> 2





****








open brawser and add ip with port 8080







![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/7aa53660-dc7a-4006-ae6d-d0b6b9c0c142)






this is login page and loks like this CMS 



what is CMS >>> stands for content management system, CMS simplifies the task of website management for non-technical users, allowing them to easily create, edit and publish content to their website without needing to hire a web developer.
-examples of popular CMS platforms include:
   WordPress
   Drupal
   Joomla!
   Magento
   Squarespace
   Wix
   Ghost
   Contentful
   Shopify
   Webflow

for more informations follow this link  https://www.optimizely.com/optimization-glossary/content-management-system/




Q-What's the name of the CMS?

Answer >>> Simple Image Gallery





****





now we need to find any exploitation for this CMS ,i used searchsploit command and already find cross site scripting but not work 



command >>> searchsploit Simple Image Gallery




![3](https://github.com/KA4KA4/TryHackMe/assets/101402676/85ee5846-e01d-4b12-9be8-f3968d08e0a5)









and i tried brute force the login page but not work too 




and i tried sql injection to bypass authentication, write in login page ( ' or 1=1 -- - )








![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/87e01deb-6d57-4aae-955c-db0cff6b7730)











![5](https://github.com/KA4KA4/TryHackMe/assets/101402676/9db36973-4cab-4fa4-a802-d225ca83ba2c)









now we bypass authentication, after brawsing website i found that i can upload file in administrator account 
 

![6](https://github.com/KA4KA4/TryHackMe/assets/101402676/0c16ef77-4ede-48d2-b661-d451bc6877dc)






you can get reverse shell from this link https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php 
or if use virtaol machine on tryhackme you can found it in this path  /usr/share/webshells/php/php-reverse-shell.php






![7](https://github.com/KA4KA4/TryHackMe/assets/101402676/3b490d9d-2932-4c42-904a-82da2ed72463)



open shell to edit ip, add your ip machine to get reverse shell 

write subl php-reverse-shell.php





![8](https://github.com/KA4KA4/TryHackMe/assets/101402676/5cbce263-02cc-4748-9fd8-b802c1d6e010)











![9](https://github.com/KA4KA4/TryHackMe/assets/101402676/5521ea94-0722-470f-afda-6747d59550b8)



change to your ip address and check ports 



open another terminal and write :-

nc -nvlp 1234  note  this port is that write in shell file 






![10](https://github.com/KA4KA4/TryHackMe/assets/101402676/ebe6141f-409e-439c-a7ab-636f2a6b847c)












now go to  website and uploade shell 








![11](https://github.com/KA4KA4/TryHackMe/assets/101402676/ead66bdd-7402-47b5-b8dc-93da171a20da)






now we get shell, we can write python3 -c 'import pty;pty.spawn("/bin/bash")'   which uses Python to spawn a better featured bash shell



after write command and write id we faund this is www-data user, this default user and use by default for normal operation, The web server process can read, write, and execute files owned by the 'www-data' user and this user has limitid privilages 





so we need to switch to another user but we can do this if we have credentials. i tried search in configurations of database and finally found initialize.php








![12](https://github.com/KA4KA4/TryHackMe/assets/101402676/6306cbb2-b5c8-4a80-827b-83975910b0c6)





open initialize.php file 






![13](https://github.com/KA4KA4/TryHackMe/assets/101402676/ea98e7dd-44b7-4ce0-a25f-43cf576d0133)


 



username      >>> gallery_user
password      >>> passw0rd321
database name >>> gallery_db



now we can access with this credential into datyabase 






write (mysql -u gallery_user -p )





![14](https://github.com/KA4KA4/TryHackMe/assets/101402676/3fad0bc2-f8ca-42ca-b54e-025ff99f6eac)








now switch to the name of database 



write (use gallery_db)






![15](https://github.com/KA4KA4/TryHackMe/assets/101402676/c8455773-e0d8-48e8-b8d4-871f3c13a93b)








now write ( show tables; )






![16](https://github.com/KA4KA4/TryHackMe/assets/101402676/a74a66a7-3b97-47da-938a-e68e012e7719)







now select all informations from users columns 



write ( select * from users; )









![17](https://github.com/KA4KA4/TryHackMe/assets/101402676/c7c0ac77-4e1d-4edf-84b1-75e5a83fc637)






Q- What's the hash password of the admin user?

Answer >>> a228b12a08b6527e7978cbe5d914531c






****


now we need to switch user to privilege esclations, after alot of search i found file has credentials.






![18](https://github.com/KA4KA4/TryHackMe/assets/101402676/c02de26b-2c93-4e1f-8feb-70e4dd144577)
 



i tried access any user but nothing yet, i found another file 





![19](https://github.com/KA4KA4/TryHackMe/assets/101402676/54a78306-eeb3-4ffd-bc9b-167038287c49)


this file has logs of user, it displays credential information




 write

su mike
password >>> b3stpassw0rdbr0xx




![20](https://github.com/KA4KA4/TryHackMe/assets/101402676/a53fe859-dabe-4094-8bd9-7ebd1c46dd89)





now we are on mike user, goto home/mike and open user.txt to answer question 




![21](https://github.com/KA4KA4/TryHackMe/assets/101402676/a0d7b527-20f7-4ce7-bce2-1c4a49980a00)






Q-What's the user flag?


Answer >>> THM{af05cd30bfed67849befd546ef}






****


now write sudo -l 





![22](https://github.com/KA4KA4/TryHackMe/assets/101402676/9dbf42de-4a8e-4c21-ba51-2dd7fffc5e0c)




this open without ask for password, thats good 
