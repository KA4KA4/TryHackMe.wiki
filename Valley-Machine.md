Hello, Let's get straight to the point



first i start scanning with nmap tool 



![1](https://github.com/KA4KA4/TryHackMe/assets/101402676/f63f69a7-c8a5-46b2-916e-ff4ba6ba453f)



there are 2 ports open on this machine 





try another tool called rustscan 



![2](https://github.com/KA4KA4/TryHackMe/assets/101402676/c05bf63a-5bbb-4d49-bec2-27e07c417257)




this tool disply 3 ports open . Cool 




next step is brute force directory that listed on machine by gobuster tool 


write (gobuster dir -u http://10.10.231.79 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt)







![3](https://github.com/KA4KA4/TryHackMe/assets/101402676/a85fa783-7b25-4338-a46c-5fed3c4f32bb)







there are 3 directory paths, open every directory an lets see What do they have



after open the first directory :



![4](https://github.com/KA4KA4/TryHackMe/assets/101402676/428bed17-2e1c-45ff-af84-6ef850c802dc)




click on (gallery.html) and let's see :



![5](https://github.com/KA4KA4/TryHackMe/assets/101402676/f2a4fd91-b883-40a2-93df-5c28c55e5209)



there are some picture and i tried open any gallery but nothing intrastent. it return to home page.




open second directory :




![6](https://github.com/KA4KA4/TryHackMe/assets/101402676/3fcce815-c2ca-43ce-8203-8e92a85ba82d)



nothing intrastent




open third directory :




![7](https://github.com/KA4KA4/TryHackMe/assets/101402676/920f6a96-8b29-4fb3-b7f3-67cd315608bd)




 


note that there is file called note.txt, open it:





![8](https://github.com/KA4KA4/TryHackMe/assets/101402676/dd1d6a50-93a7-4c9f-9bf6-81f21a110596)



i think this message for me, open another file this returned to home page.





get back to static and brute force directory 



![9](https://github.com/KA4KA4/TryHackMe/assets/101402676/10d707eb-a003-418b-92b6-35c1162febfb)





all of this paths after static path, open ech path you will see all of this this gallery , open the last path called /00 you will find something intersting :






![10](https://github.com/KA4KA4/TryHackMe/assets/101402676/86d38678-96d5-468c-a93c-738136f58660)







new path yessssss , open it 




![11](https://github.com/KA4KA4/TryHackMe/assets/101402676/99aedcaf-d38a-452f-9083-c9ebdd2d308e)





this login page this is goood












advice for you :- when you see login page you should see source code page too and focus on anything ended with js extention 




open (dev.js)



![12](https://github.com/KA4KA4/TryHackMe/assets/101402676/e8e0c3ae-6b85-4472-b3e1-f0f226d8614c)





![13](https://github.com/KA4KA4/TryHackMe/assets/101402676/870d0099-73ae-4ca5-9473-0e9c143dd520)








another something intersting . the last of this page has credential and new path. open the path and we will use this credential later.



![14](https://github.com/KA4KA4/TryHackMe/assets/101402676/7fee43ad-3722-45ca-86cb-03a43aebf1a6)





this note told that ftp protocol is working on this machine, i tried default credential but not valid, we need crediential 
remember the last page we see username and password we can use this for access ftp 


username === "siemDev" && password === "california"






![15](https://github.com/KA4KA4/TryHackMe/assets/101402676/ed4e5897-3b16-47b2-9f43-46201bd8a33c)








and we got access, write ls command and you will see 3 PCAP file.




What is PCAP?

this application programming interface (API) that can store traffic live data into file this can log data from layers 2-7 osi model. Network analyzers like Wireshark create .pcap files to collect and record packet data from a network. this used to identify rogue DHCP servers, monitor, detecting malware, DNS resolution, and incident response.

there are many different types of PCAP files, including:

Libpcap
WinPcap
PCAPng
Npcap


read this link for more informations (https://www.comparitech.com/net-admin/pcap-guide/)







transfer these to my machine 

write (mget *)








![16](https://github.com/KA4KA4/TryHackMe/assets/101402676/9ec72c75-ad0f-4810-a2cc-769c36e5a1ac)





after transfer these to our system we need to analysis, i used strings command to see something interesting but nothing, we can use this with Wireshark tool.i already open first file but nothing intrastent. 

write (Wireshark siemHTTP2.pcapng)




![17](https://github.com/KA4KA4/TryHackMe/assets/101402676/6c83a120-d93b-41a8-85c6-39637b12f8b0)







wireshark tool will open, search /index.html





![18](https://github.com/KA4KA4/TryHackMe/assets/101402676/704a1204-b011-47d9-ad75-73e14d3cb683)





right click > follow > http stream 


![19](https://github.com/KA4KA4/TryHackMe/assets/101402676/8db5672b-d06d-4d5e-8ae1-d64e637ba39e)






we will see user credential.

uname=valleyDev & psw=ph0t0s1234
 





lets try access with this user credential via ssh protocol 



![20](https://github.com/KA4KA4/TryHackMe/assets/101402676/fd8b3f33-208a-4fbb-b335-85667d49a939)






write ls command and open user.txt file 


![21](https://github.com/KA4KA4/TryHackMe/assets/101402676/46cf34cc-67fb-412b-bc3c-85e5c2d006f8)






Boooom, we get first flag 👍 


Flag (THM{k@l1_1n_th3_v@lley})



***

second flag we need to get root user to open root.txt file 







after search on anything interesting i found file called (alleyAuthenticator) in home 




![22](https://github.com/KA4KA4/TryHackMe/assets/101402676/931d5cc2-0fea-4be7-b138-7d1984938a13)






when open alleyAuthenticator file it has unreadable data so we need transfer file to our machine maybe can help us 


open hhtp server in terminal machine :-

![23](https://github.com/KA4KA4/TryHackMe/assets/101402676/e22238a8-e5e0-4e50-8f95-fdffc34738e8)






write in my terminal system :-

wget 10.10.173.185:5000/valleyAuthenticator



![24](https://github.com/KA4KA4/TryHackMe/assets/101402676/540348c6-b371-40c5-bdca-e88b2a75d0a0)




now we get file in our system machine 





now we need to analyze this file, the first thing wehn analyze is use (strings) command to Display all printable strings in a single file. write :-

strings valleyAuthenticator





![25](https://github.com/KA4KA4/TryHackMe/assets/101402676/71bc4513-48ef-458e-8471-1bea9d6c5b53)





there are alot of data displaies, but note last word something called UPX: 



![26](https://github.com/KA4KA4/TryHackMe/assets/101402676/f38917ad-a444-463c-9070-1e24eef2fa2e)



UPX((Ultimate Packer for executables) is way that compress files in operating systems, it minimizes file sizes to 50% or 70%, upx used algorithm called ucl .


for more informations >>> https://upx.github.io/




after understanding upx , compress file :-

![27](https://github.com/KA4KA4/TryHackMe/assets/101402676/44078d30-397f-4b80-86b0-4f7a9922f11a)






write 

strings valleyAuthenticator  > file 



![28](https://github.com/KA4KA4/TryHackMe/assets/101402676/998feaf2-298a-4bb1-af93-f9fc7d0b6205)



i used > file to transfer output to text file called file.



now use any text editor to read output, i used subl 



![30](https://github.com/KA4KA4/TryHackMe/assets/101402676/f9a9c844-4bc8-4b23-bd31-a48ffa36eee4)








now search on anything related with user i found md5 hash 



![31](https://github.com/KA4KA4/TryHackMe/assets/101402676/e738201b-ec69-4e92-a8d0-e84631966480)






open crackstation online tool and paste hashed




![32](https://github.com/KA4KA4/TryHackMe/assets/101402676/ed19de61-4069-467d-85a0-5946781057eb)



nnow we have new credential 

username = valley & password = liberty123


switchuser by su command 

su valley



![33](https://github.com/KA4KA4/TryHackMe/assets/101402676/6f561a0a-3f62-46d2-8ad6-f3efec8e2c1f)






now write cat etc/crontab

![34](https://github.com/KA4KA4/TryHackMe/assets/101402676/86311bef-265c-42d1-a255-fefb543890f7)




open file in path /photos/script/photosEncrypt.py 



![35](https://github.com/KA4KA4/TryHackMe/assets/101402676/5c4150da-36ab-465e-9791-1fe8df0555f9)





The code provided is written in Python 3 and uses the base64 module to encode image files. It first specifies the path to an image file, reads its contents, and then encodes the image data in Base64 format. The resulting encoded data is then written to an output file. This process is repeated for six different image files, with each file being named and numbered according to its sequence in the loop. The resulting encoded image files are stored in a folder called "photoVault" within the "photos" folder.




now find writable files then search base64 

![36](https://github.com/KA4KA4/TryHackMe/assets/101402676/d49ef90e-55cd-4f70-acb7-9bf88803ac9b)





now we will 
-add our payload in this file, we can get it from revshells.com by write our ip machine and detect python3#2 
-open another terminal and write 
  nc -nvlp 1234



![37](https://github.com/KA4KA4/TryHackMe/assets/101402676/3c59b674-a42a-447b-b286-82ea242706bd)






![38](https://github.com/KA4KA4/TryHackMe/assets/101402676/6bf9f475-9d99-47b4-9f9e-cf995c2cb570)






![39](https://github.com/KA4KA4/TryHackMe/assets/101402676/4c7af8a9-b7fd-4ba9-9297-df5a108128aa)



wait until get root  shell




![40](https://github.com/KA4KA4/TryHackMe/assets/101402676/2343e07d-dd09-43b9-9dbb-71ab854b7442)




now we are root, open root.txt file and we will get root flag 







![41](https://github.com/KA4KA4/TryHackMe/assets/101402676/daee0e13-9960-4280-974f-f5dc46aab935)



flag >> THM{v@lley_0f_th3_sh@d0w_0f_pr1v3sc}





💯 🥇 

thankyou












