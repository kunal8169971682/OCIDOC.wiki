In this lab, we will connect two instances over a private network


Step 1:- Let's create one more temporary test instance

<img width="1365" height="562" alt="image" src="https://github.com/user-attachments/assets/a6906563-718f-4533-9c6b-92a8bf3923bc" />

Step 2:- Run the ping command for new instance private ip

<img width="709" height="225" alt="image" src="https://github.com/user-attachments/assets/03bd6888-7ebd-49ba-97b4-a42a896e86e3" />

Step 3:- Since ping command is not responding, we will add the ingress rule first

<img width="1365" height="568" alt="image" src="https://github.com/user-attachments/assets/a8baead2-e9e2-4108-9d65-eac6fe560450" />

<img width="1147" height="327" alt="image" src="https://github.com/user-attachments/assets/ef44cc7b-4ee1-4eb4-868e-4e0f78375d1c" />

Step 4:- We also need a egress rule because outgoing traffic need to be allowed

<img width="1136" height="313" alt="image" src="https://github.com/user-attachments/assets/ad931196-9956-4d05-bb15-a3a6bbdc6b45" />

Step 5:- Now, let's run the telnet command

<img width="731" height="456" alt="image" src="https://github.com/user-attachments/assets/2cd0dfa3-0601-4d79-b10c-70e1f69f8ca8" />


Step 6:- Let's add ingress and egress rule

<img width="1145" height="348" alt="image" src="https://github.com/user-attachments/assets/b0d667d4-a647-476c-b145-dba4f4c49807" />

<img width="1136" height="364" alt="image" src="https://github.com/user-attachments/assets/beaf7570-f54c-44fb-899a-af4f3b9d87a7" />


Step 7:- Run telnet again


<img width="833" height="474" alt="image" src="https://github.com/user-attachments/assets/8fff341c-8f60-46bf-affb-7693cf77a4bb" />
