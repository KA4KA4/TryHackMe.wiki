first module there is zip file contain two files (usernames.txt and passwords.txt). it seems like there are lists of usernames nd passwords . we will need these files later.  




![2](https://user-images.githubusercontent.com/101402676/236543448-ee2877f7-7086-47e8-9594-d95438ad900f.png)





start rustscan tool write:-
 rustscan -a 10.10.12.254

![1](https://user-images.githubusercontent.com/101402676/236542761-fb709d9f-d4a6-40d2-9e99-303ffc348353.png)





open browser and add ip 

![3](https://user-images.githubusercontent.com/101402676/236543755-5d4883d8-aa21-4400-b2d4-e23fb94cc369.png)





we found login page. this. try login anything to see the result.

![4](https://user-images.githubusercontent.com/101402676/236545271-b3d470cb-8a73-4c96-89ae-c12dad1b3f1a.png)


error indicate that the user does not exit. this mean we can brute force login page. 





POC :-


1)open foxy proxy.


![5](https://user-images.githubusercontent.com/101402676/236547182-c4703a63-010c-4fd9-902b-eb2d0a44b9f3.png)









2)open burpsuite.




![6](https://user-images.githubusercontent.com/101402676/236547656-16a89874-4a35-4e9f-8bb2-99b788be8d1b.png)



3)goto proxy and turn on intercept and reload login page.

![7](https://user-images.githubusercontent.com/101402676/236548594-d925dbe8-827f-42ed-a312-d255b47075e3.png)


4)now we gettraffic of login page send it to intruder by right click then send to intruder

![8](https://user-images.githubusercontent.com/101402676/236550343-8b427a75-8ec3-4750-9047-aa74f1cfe6fc.png)



press clear 

![9](https://user-images.githubusercontent.com/101402676/236550926-67c26034-c355-463f-bc36-1ea20458ff81.png)



double click on username and click add 

![10](https://user-images.githubusercontent.com/101402676/236551804-2f96ee78-1c2a-4dea-9bc6-9b3f27415087.png)














 

 

