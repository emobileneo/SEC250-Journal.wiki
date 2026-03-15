[Backdoor Lab.pdf](https://github.com/user-attachments/files/26001011/Backdoor.Lab.pdf)



## setting up rule ifle
> <img width="945" height="543" alt="image" src="https://github.com/user-attachments/assets/a927c9d5-c2ba-4545-92a9-903ebd04f3b6" />



## seeing each other term

What I see being connected to
> <img width="634" height="138" alt="image" src="https://github.com/user-attachments/assets/e982e438-aa8d-47c1-9730-af3d560cb739" />

What he sees connecting ot me 
> <img width="652" height="119" alt="image" src="https://github.com/user-attachments/assets/525adec2-e220-4d74-bbfa-80e2a48edc93" />

Whats happening when eve runs commands
> <img width="344" height="112" alt="image" src="https://github.com/user-attachments/assets/5f76a429-bb1e-4723-8ac2-e3392dcf4a60" />
> <img width="1377" height="281" alt="image" src="https://github.com/user-attachments/assets/4c777ffe-afb5-4731-98cf-a49f14cd0948" />
> <img width="910" height="448" alt="image" src="https://github.com/user-attachments/assets/77e0420e-ec11-4327-a2d5-e73ed9d52c67" />
> <img width="575" height="61" alt="image" src="https://github.com/user-attachments/assets/3a794bdf-3b24-448f-bf50-b70002cc390d" />


## Seeing each other term pt 
connecting to eve
> <img width="771" height="164" alt="image" src="https://github.com/user-attachments/assets/17aa544d-66b3-48ee-846c-43fc5dae2242" />
> <img width="700" height="131" alt="image" src="https://github.com/user-attachments/assets/7026670b-55a9-4637-9c2d-c794f560fd40" />

putting password

> <img width="370" height="84" alt="image" src="https://github.com/user-attachments/assets/e89ab814-5982-411c-bff1-8bbbf4a9b6e2" />
> <img width="935" height="842" alt="image" src="https://github.com/user-attachments/assets/51e8f476-a458-4551-9e25-3f6612048382" />


## logs
I think we set up the file wrong because we both didnt have any logs
> <img width="393" height="172" alt="image" src="https://github.com/user-attachments/assets/8fe70e52-acb7-4b00-8e54-7639f01387d5" />

1. Because just running netcat and listening to poor 8001 it was listening and then when it got a conneciton it allowed it throguh however adding hte -e flag made it execute bash which allowed any connected host to have access to bash and run commands and when any execution is made since its connected to that terminal on port 8001 everything goes through that computer, the files stored and created are created wherever the current path of the terminal is 

2. Attacks could use this way to somehow make sure that ever single time it gets the cahnce netcat is executed allowing for the aiblityh to be able to connect to the computer again, they could as well install some sort of malware. Another thing that could happen is opening up more ports like SSH and figuring out the username and password allowing for privlaged access

3. ausearch captures logs using the timestamp to see when and how recent, an IP Address which is most likely figuring out who or what device ran the command, what type it was so if it was bash or an login, as well as any sort of status codes that could of occured when running something like system calls. Ausearch only captures logs that are described in the file so if you were looking for port 443 and it wasnt in the rules file, you wouldnt be able to see any logs form 443



