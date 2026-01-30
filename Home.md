## What version of Apache

2.4.49 was founding using inspect element and scrolled down to a comment that said to update the version and also it was on the bottom of the index page on the ip 192.168.2.103


## What vulnerabilities were found? 
remote code execute was found which was CVE-2021-42013 and CVE-2021-41773 which allows for server path transversal

## how could they be exploited
CVE 2021-41773 would let attackers map URLs to files outside of the directory which usually would be denied, if they do work and CHI scripts are enabled which allows for servers to execute HTTP and HTTPS code it could allow for remote code execution which allows for CVE-2021-4201 to exist which is teh remote code execution on Mitre the technique id is T1190

## What ports are open and what services are running
the ports that were open were 22,21,80 open and using SSH which is port 22 is most likely to be to start a remote session on the VM

## What was the username

Technova was the username


Kali
Luna
lpadnode
hermione
arodriguez

## Stage 6 encrypted passwords

for the atbash you had to shift it 17 times to get the encrypted password. The password was Think-collect-Practical-Best-Gift

## 7 Going through every single account arodgriguez password was the encryptted password and allolwed us to get inside