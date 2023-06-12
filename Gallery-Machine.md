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




and i tried sql injection to bypass authentication  



