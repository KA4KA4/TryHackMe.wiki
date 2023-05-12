first start nmap 


![1](https://user-images.githubusercontent.com/101402676/236909625-3050fafb-24f5-41a9-91d8-02580e163698.png)




there are two ports open on this machine 

Q-Scan the machine. How many ports are open?


  Answer >>> 2






***








Q-What is the database management system installed on the server?




this question wants to know the database, i scanned the port number 5948 with nmap tool to retrive informations





write nmap -sV -p 5984 10.10.59.210



![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/75f2c906-8573-4e9c-991c-6a0efd2ae789)



  Answer >>> CouchDB







CouchDB is JSON document NoSQL database and open source , It is also known as Membase.  provides us with a mechanism for storage and recovery of data, It has schema-free Data Schema. It has multiple data access paths to query and manage our JSON documents.





***




Q-What port is the database management system running on?



  Answer >>> 5948 in the previous image 






***



Q-What is the version of the management system installed on the server?

  Answer >>> 1.6.1   in the same previous image too.






***






Q-What is the path for the web administration tool for this database management system?

i searched a lot the path administrator by search in google and write (couchedb database cheat sheet) enter to this path (https://dev.to/yenyih/apache-couchdb-cheatsheet-2ggk)  finally i found it in this url 



![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/d324fa89-569a-48b6-a1cb-0afd367b8a20)


Answer is >>> /_utils




***



Q-What is the path to list all databases in the web browser of the database management system?

here it wants to list all database ok write the URL that we faund it in the previous question 




![6](https://github.com/KA4KA4/TryHackMe/assets/101402676/8e262ed5-7442-43d9-a383-2191e82c991d)






Answer is _all_dbs






***



Q-What are the credentials found in the web administration tool?

after enter /
_utils path 



![7](https://github.com/KA4KA4/TryHackMe/assets/101402676/50818337-9b78-4b41-8ce2-4789e37b797d)




then enter secret 




![8](https://github.com/KA4KA4/TryHackMe/assets/101402676/d290cdad-4cc2-4753-9417-07bc4f00f2c2)



then click on red line 





![9](https://github.com/KA4KA4/TryHackMe/assets/101402676/0e4cd552-3c52-4111-8895-c70bf7cdcd5a)




we found credential of username and password 



Answer >>> atena:t4qfzcc4qN##







![10](https://github.com/KA4KA4/TryHackMe/assets/101402676/4b86fc69-3c03-457e-aaca-c3c0c3d930ed)





***




remember in the first scan we found port number 22. we can login with ssh with this username and password 👍 




  





![11](https://github.com/KA4KA4/TryHackMe/assets/101402676/09eac9ed-4f70-4a7d-8f55-7fc544ec4bf0)






Q-Compromise the machine and locate user.txt?


the first flag is in user 




![14](https://github.com/KA4KA4/TryHackMe/assets/101402676/e23b4629-e77c-4ff1-a388-0007a09229c3)



Answer >>> THM{1ns3cure_couchdb}






***
***



Privilege Escalation ...
 

Q-Escalate privileges and obtain root.txt?





now i tried open sudo command but seems like that user does not have privilege sudo command. 




![12](https://github.com/KA4KA4/TryHackMe/assets/101402676/ab3a85dc-1856-489b-bdf2-97eb31865de0)




then tried knowing what is inside crontab but nothing important





![13](https://github.com/KA4KA4/TryHackMe/assets/101402676/41dfebc2-18b1-4663-827f-2c337f86a97c)






after searching not found interesting. 




when open history file user with ls -la found good things 






![15](https://github.com/KA4KA4/TryHackMe/assets/101402676/a3da5f68-5253-4ff5-9d1c-fd0a258b3da6)






![16](https://github.com/KA4KA4/TryHackMe/assets/101402676/b64a0a49-abb5-43dc-9418-a94c85d153bf)






![17](https://github.com/KA4KA4/TryHackMe/assets/101402676/00520399-1ae5-412b-adb9-fe7de56a230b)




we found Docker .

What is Docker ?

Docker is a tool designed to make it easier to create, deploy, and run applications by using containers. Containers allow a developer to package up an application with all of the parts it needs, such as libraries and other dependencies, and deploy it as one package.



you can also look at this url https://flast101.github.io/docker-privesc/ for more information.








now we can run dacker and we wil get root 




![18](https://github.com/KA4KA4/TryHackMe/assets/101402676/fde33e41-cd38-4b3f-87c5-aafe2169353b)





now we are root . next step search on root.txt file . this file is not in root directory . to find path of file we will search with it via find command 

write 



![19](https://github.com/KA4KA4/TryHackMe/assets/101402676/d9f56221-e2c2-4429-8cc3-0459586cf534)







now we now the path of root file 👍  cat the file to get root flag 







![20](https://github.com/KA4KA4/TryHackMe/assets/101402676/2a424846-1521-4bdd-b2d7-0ba84a21a7bc)


Answer is THM{RCE_us1ng_Docker_API}




now we get root flag 🥇 




thank you ....







