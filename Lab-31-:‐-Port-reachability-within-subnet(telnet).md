# Port reachability within subnet(telnet)

# How to create Security_List

### Step 1:- Go to VCN and click on security list

<img width="1372" height="535" alt="image" src="https://github.com/user-attachments/assets/17def41d-2778-465c-b8f8-b44dbbcf7041" />

<img width="1365" height="577" alt="image" src="https://github.com/user-attachments/assets/ce2b02f6-1e37-47d2-9863-ebedcc3829e1" />

### Step 2:- Click on 'create security list' and give the name of SL

<img width="1365" height="561" alt="image" src="https://github.com/user-attachments/assets/f3739df0-96dd-4e9b-b99d-17d9716e0f46" />

<img width="899" height="289" alt="image" src="https://github.com/user-attachments/assets/6c0ace02-8848-4498-b6e1-d0d5c0c463d1" />

### Step 3:- A custom SL has been created

<img width="1365" height="553" alt="image" src="https://github.com/user-attachments/assets/30c3c1bd-506a-4601-bce8-6d3bdccc164b" />


# Now add custom SL and remove default SL from public subnet

### Step 1:- Go to the VCN and click on subnet

<img width="1360" height="551" alt="image" src="https://github.com/user-attachments/assets/43066d4b-fa84-45f9-96d8-cc2c357ec034" />

### Step 2:- Click on public subnet and go to security

<img width="1155" height="498" alt="image" src="https://github.com/user-attachments/assets/7ef11f30-cfbd-4fbe-9b6a-e22bee9a6baf" />

<img width="1155" height="549" alt="image" src="https://github.com/user-attachments/assets/73985b93-56f5-4393-a101-922ef916c6c2" />

### Step 3:- Click on Add security list

<img width="1155" height="549" alt="image" src="https://github.com/user-attachments/assets/73985b93-56f5-4393-a101-922ef916c6c2" />

### Step 4:- Select the custom SL from the dropdown and hit add security list

<img width="1355" height="562" alt="image" src="https://github.com/user-attachments/assets/ba952974-5c58-41e4-8393-2f5c66676cd6" />

### Step 5:- Custom SL has been added to the public subnet

<img width="1151" height="505" alt="image" src="https://github.com/user-attachments/assets/071b51e2-2f1e-402e-aa26-6557fb15cf9f" />

### Step 6:- Now remove the default SL

<img width="1356" height="580" alt="image" src="https://github.com/user-attachments/assets/7e0d056b-43d1-4bec-9684-39f438464c99" />

<img width="1352" height="539" alt="image" src="https://github.com/user-attachments/assets/364851b4-67fc-4c1d-a215-5dd74c634ed7" />

### Step 7 & 8:- Now we will check if server is reachable, Also As we can see, we are getting fatal error - connection timed out

<img width="774" height="461" alt="image" src="https://github.com/user-attachments/assets/7f451026-8ae1-474b-a2b6-3e71083fc674" />


Now we will add the ingress rule. We need to add a rule for incoming traffic.



### Step 9:- Go to the custom SL and add ingress rule

<img width="1365" height="547" alt="image" src="https://github.com/user-attachments/assets/6aa8c003-4389-433b-b77a-6d1594688e31" />

<img width="1365" height="466" alt="image" src="https://github.com/user-attachments/assets/757a76e0-04e2-4002-9d6f-7eabdc8b34bd" />

<img width="1365" height="514" alt="image" src="https://github.com/user-attachments/assets/6c265c02-6df2-47b5-9f5c-93e6daa49fa9" />

### Step 10 :- Now we will add ingress along with my ip address 

<img width="1314" height="359" alt="image" src="https://github.com/user-attachments/assets/6cd1ca52-a31c-4cf6-a5cb-7dd6f13f67d7" />

<img width="1365" height="586" alt="image" src="https://github.com/user-attachments/assets/f5eec834-a0bd-4124-b571-3f64ebebffd7" />

### Step 11:- Click on add rule and then try to login to server via puTTy Also open putty and login


<img width="1145" height="516" alt="image" src="https://github.com/user-attachments/assets/98639711-9ca0-4de2-b1d2-c5ac6551177e" />

<img width="770" height="461" alt="image" src="https://github.com/user-attachments/assets/3d944e18-b325-4a79-9a46-63c5a0cc0016" />

As we see that server now can be accessed.


# Ping command

###  Step 1:- Try to ping google.com, as we can see, it is not responding because there is no egress rule written in our custom SL

<img width="658" height="410" alt="image" src="https://github.com/user-attachments/assets/704152b1-fe6a-47a6-8a5c-f012d6f0355c" />

### Step 2:- Go to the custom SL and add egress rule

<img width="1365" height="576" alt="image" src="https://github.com/user-attachments/assets/c21c8502-b683-4154-8215-8440bf89f078" />

### Step 3:- As soon as we added egress rule, ping started responding

<img width="1343" height="571" alt="image" src="https://github.com/user-attachments/assets/74c3eea1-c6b2-43d7-af95-871ec7b12a78" />

<img width="774" height="418" alt="image" src="https://github.com/user-attachments/assets/6e495615-d97b-404a-910b-ae5e9a0fc257" />

Step 4:- Now try to run telnet

<img width="1345" height="721" alt="image" src="https://github.com/user-attachments/assets/48e8f97f-421b-4945-91c3-1422e3c2718b" />

Step 5:- First install the telnet

<img width="1354" height="178" alt="image" src="https://github.com/user-attachments/assets/adf123ba-5df4-4182-91bf-8a0fcf39077a" />

Step 6:- Since there is no egress rule with TCP protocol, this telnet command is unable to download files

So Now go to again egress rule page and add one more rule having TCP Protocol

<img width="1365" height="566" alt="image" src="https://github.com/user-attachments/assets/1f199de7-b8f3-44f3-8706-c02816fcb8fd" />

<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/ddd2dc1e-64e7-4bce-a69a-d8d7c4771793" />

Step 7:- Now try the telnet command again

<img width="1365" height="704" alt="image" src="https://github.com/user-attachments/assets/37d8d636-91c9-4644-923a-6c2d37e719eb" />



