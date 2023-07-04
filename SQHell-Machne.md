hello , today we are going to solve SQHell Machine in tryhackme . let's start




start our testing with Nmap tool to reveal open ports that exist on machine. 





![Annotation 2023-07-03 225519](https://github.com/KA4KA4/TryHackMe/assets/101402676/decd9a46-1a7c-4287-9603-d1fd698b9c09)



two ports are open . use another tool to check that two ports are open. rustscan tool









![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/e5bded7c-3618-45e8-8445-bc98a222848a)






now we are making sure about just two ports are open.  






****




the next step is open browser and add Ip address we will see There is login and register page there. Let's see login page first as following:






 
![3](https://github.com/KA4KA4/TryHackMe/assets/101402676/b955ad7c-1d67-4ddb-98a5-f58fd9142a70)












- now we will try to break authentication of login page. we need to break syntax and make condition after username. it will be as following. 
  admin' or 1=1-- - 
  note that end of query will be -- - it's comment and used for knowing database the end of query 


now add query and break symtax 




![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/48079f91-18e5-43ee-9752-7d2627d686e4)








result is the first flag . tatataaaaaaaaaaa






![5](https://github.com/KA4KA4/TryHackMe/assets/101402676/63a0767c-f74f-4449-801f-cb7dab94c134)





- Flag 1
 THM{FLAG1:E786483E5A53075750F1FA792E823BD2}







****



- FLAG 2




after searching a lot go to  terms and condition in home page 



![9](https://github.com/KA4KA4/TryHackMe/assets/101402676/b9e083e9-eaeb-4763-bfe3-a4190f53dd4d)



note that this is message on page indicate website is log ip address of client. this mean e cn use X-Forwarded-For header  

 the IP address of the client will not be the same as the IP address of the original client because the client is connecting to a web server through an HTTP proxy or load balancer.  X-Forwarded-For header is used to indicate original ip address of client. 




****




- FLAG 3




the flag 3 is actually Boolean based SQL Injection. there's a few things you can do here to determine sql injection. goto register page 



![10](https://github.com/KA4KA4/TryHackMe/assets/101402676/640298d4-e332-4cd1-9136-bb8d9d0a2bf3)
 





but we know that there's user called admin already exist on database. so having username admin s true statement. so usually when trying validate user agent on database you are going to be adding some additional information in URL which is usually going to be checking the user after question mark. 



now open source page and search parameter comes after register and we find 





![11](https://github.com/KA4KA4/TryHackMe/assets/101402676/3c7212ea-83cd-4320-9f29-e6a6da296eb1)



now add Ip address and path with parameter as following:


http://10.10.61.118/register/user-check?username=admin


its false . next step is break syntax and add ' as following 




![13](https://github.com/KA4KA4/TryHackMe/assets/101402676/422658b8-2c47-4145-9a76-5b6bbb616fde)



its become true. now what we ant do is create some Boolean logic based on database and we know that the database has table named flag. so if we able to build a large enough statement where it should pull information, we should be able to kick a false statement.  false statement is actually mean that there is something existing. so, in this case true means we have error it out 

we will be going to write statement just like we did earlier. we will write union select and lets say 1 exist and save from table called flag and then where the flag is like and we will say 
 






































































****





last Flag5 we can find it with Easly by is dump all of data by using dump arguments in SQLmap 



sqlmap -u http://10.10.48.140/post?id=2 --dump






![last](https://github.com/KA4KA4/TryHackMe/assets/101402676/d675e3f4-5407-4e96-907e-8077d49fa21d)








now we find flag5 






![flag5](https://github.com/KA4KA4/TryHackMe/assets/101402676/3e7023ef-183b-408b-8e26-2d08891a9a0a)







