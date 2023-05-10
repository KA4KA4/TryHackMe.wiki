first start nmap 


![1](https://user-images.githubusercontent.com/101402676/236909625-3050fafb-24f5-41a9-91d8-02580e163698.png)




there are two ports open on this machine 

Q-Scan the machine. How many ports are open?


  Answer >>> 2









Q-What is the database management system installed on the server?




this question wants to know the database, i scanned the port number 5948 with nmap tool to retrive informations





write nmap -sV -p 5984 10.10.59.210



![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/75f2c906-8573-4e9c-991c-6a0efd2ae789)



  Answer >>> CouchDB





CouchDB is JSON document NoSQL database and open source , It is also known as Membase.  provides us with a mechanism for storage and recovery of data, It has schema-free Data Schema. It has multiple data access paths to query and manage our JSON documents.








Q-What port is the database management system running on?



  Answer >>> 5948 in the previous image 






Q-What is the version of the management system installed on the server?

  Answer >>> 1.6.1   in the same previous image too.











Q-What is the path for the web administration tool for this database management system?

i searched a lot the path administrator by search in google and write (couchedb database cheat sheet) enter to this path (https://dev.to/yenyih/apache-couchdb-cheatsheet-2ggk)  finally i found it in this url 



![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/d324fa89-569a-48b6-a1cb-0afd367b8a20)


Answer is >>> /_utils






