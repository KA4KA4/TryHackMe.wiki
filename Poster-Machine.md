Hello this is my write up for paster machine, let's start.


the machine is talking about RDBMS what is this 


what is RDBMD ?



this is relational database it allow user to build, update, manage and interact with relational database, this stores data as table inside database 

companies use relational database because it can handle a wide range of data formats and process queries efficiently. basically, This allows the user to easily retrieve one or more tables with a single query








start nmap scan 



![1](https://github.com/KA4KA4/TryHackMe/assets/101402676/c21a3c8e-a0b1-4990-b881-ab1313044110)




there are two ports open on this machine 



Q- What is the rdbms installed on the server?



![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/e1a0f0cc-168e-47db-b29a-21cd487d5615)



Answer >>> postgresql




****


Q- What port is the rdbms running on?

Answer >>> 5432




****



Q- After starting Metasploit, search for an associated auxiliary module that allows us to enumerate user credentials. What is the full path of the 
   modules (starting with auxiliary)?



open metasploit 



write msfconsole 

![3](https://github.com/KA4KA4/TryHackMe/assets/101402676/46c52320-a748-425e-ac69-481752701d17)



then search on (postgres)




![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/821f0990-b657-4a6e-91b1-982857fc814f)





the result is all of payloads related of postgresql database. 






![5](https://github.com/KA4KA4/TryHackMe/assets/101402676/60b48953-da9c-4120-81a1-369b4e8569db)





Answer >>> auxiliary/scanner/postgres/postgres_login







****



Q- What are the credentials you found?








use this auxiliary.




![6](https://github.com/KA4KA4/TryHackMe/assets/101402676/56701560-a238-476c-ab4a-e596c94cffe0)



write info and then edit rhosts with ip of machine 


![7](https://github.com/KA4KA4/TryHackMe/assets/101402676/fd7a03b2-42a2-4eb4-8e3d-6a6e923174eb)




then run 



![8](https://github.com/KA4KA4/TryHackMe/assets/101402676/57a1ef3a-9cb6-4731-9615-9d1ec66cb321)



result display credintial of username and password 

 Answer >>> postgres:password







****



Q- What is the full path of the module that allows you to execute commands with the proper user credentials (starting with auxiliary)?

in the previous photo we can found the auxiliary


