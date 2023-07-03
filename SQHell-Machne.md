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




































































































****





last Flag5 we can find it with Easly by is dump all of data by using dump arguments in SQLmap 



sqlmap -u http://10.10.48.140/post?id=2 --dump






![last](https://github.com/KA4KA4/TryHackMe/assets/101402676/d675e3f4-5407-4e96-907e-8077d49fa21d)








now we find flag5 






![flag5](https://github.com/KA4KA4/TryHackMe/assets/101402676/3e7023ef-183b-408b-8e26-2d08891a9a0a)







