#  Encrypt Boot volume with Custom managed keys

### Step 1:- Go to the instance, i.e. bastion_server and then storage

<img width="1365" height="600" alt="image" src="https://github.com/user-attachments/assets/12822b8c-b53f-4d3a-9f63-2a8ed61735ca" />

<img width="1365" height="609" alt="image" src="https://github.com/user-attachments/assets/022e75da-374c-488f-9125-3107c8576b4f" />


### Step 2:- Click on the boot volume

<img width="1357" height="597" alt="image" src="https://github.com/user-attachments/assets/aaf0fd69-0106-4292-8dce-be6fd949fa35" />

### Step 3:- Scroll down and look for encryption key

<img width="1359" height="604" alt="image" src="https://github.com/user-attachments/assets/579d3058-d624-4406-b125-a58c896e00ab" />

### Step 4:- As we can see it is oracle managed key, so we will assign it to the key that we have created. Click on assign

<img width="1365" height="579" alt="image" src="https://github.com/user-attachments/assets/633b7d56-b629-45dc-aed0-6127685733e1" />

### Step 5:- Select the vault and the key in the drop down and click on assign but as we see that there is an error

<img width="1365" height="575" alt="image" src="https://github.com/user-attachments/assets/3cf43f66-31a3-4abb-ad3e-665e9cf4957e" />

<img width="1363" height="567" alt="image" src="https://github.com/user-attachments/assets/9b1bd822-5faa-4ac5-9ac3-eb5ae0d3b73a" />

We need to add the policy statement for this first



### Step 6:- Now Go to the policies

<img width="1375" height="599" alt="image" src="https://github.com/user-attachments/assets/f3bc74b5-2a97-4083-8ffb-3f7620f3699a" />

<img width="1365" height="500" alt="image" src="https://github.com/user-attachments/assets/d41b766e-c6db-4843-bae2-5cfb5c42b704" />


Step 7:- Click on create policy, give a name, description and policy statement

<img width="1362" height="443" alt="image" src="https://github.com/user-attachments/assets/3bd9d69c-f3b1-436c-8123-acb36aa5ae82" />

<img width="1365" height="535" alt="image" src="https://github.com/user-attachments/assets/99fdc260-1957-4877-a9ba-8a723054e9a6" />

Step 8:- Now the policy has been added

<img width="1365" height="531" alt="image" src="https://github.com/user-attachments/assets/27d80810-dd20-458f-89d5-0f55eb2b92e6" />


Step 9:- We will go to the instance >> storage >> boot volume and click on assign key

<img width="1365" height="569" alt="image" src="https://github.com/user-attachments/assets/07f9d63c-25d6-4a4c-aa6f-6f7173e0fe39" />


Step 10:- Click on assign and wait for couple of minutes, As we can see, the encryption key has been changed to test_vault_key



<img width="1365" height="595" alt="image" src="https://github.com/user-attachments/assets/02772930-aa30-4359-8f4e-23f42137dcd5" />

