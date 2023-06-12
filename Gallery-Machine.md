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








open another terminal and write :-

nc -nvlp 1234  note this port is that write in 










