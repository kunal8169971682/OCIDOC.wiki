# 💻 What is an Instance in OCI?

A compute instance in Oracle Cloud Infrastructure Compute is a virtual server (VM) in the cloud used to run applications, websites, or services.

👉 In simple terms:
Instance = Your cloud-based server

Also Virtual Machine (VM), Compute, Instance are all different name of a same thing.

***
## 🎯 Why Do We Create an Instance?

We create an instance to:

* Run applications (web apps, APIs)
* Host websites
* Process data or jobs
* Replace physical servers
* Scale resources based on demand

👉 Without an instance, your application cannot run in the cloud
***
## 🧠 Real-Life Example

🌐 Example: E-commerce Website

Imagine you are building a website like Flipkart:

* You create an instance
* Install:
1. Web server (Nginx/Apache)
2. Application code
3. Assign a public IP
4. Users access your site via browser

👉 Flow:

User → Internet → Public IP → Instance → Website loads

***
## ⚙️ Prerequisites (Before Creating Instance)

Make sure you have:

✔️ VCN (Virtual Cloud Network)
✔️ Subnet
✔️ Internet Gateway (for public access)
✔️ Security Rules (port 22, 80, 443)
✔️ SSH Key

***
# 🧪 Step-by-Step: Create Instance in OCI :

🔹 Step 1: Login to OCI

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/2f6e5b37-ff14-4970-b1a0-7f8d1dbc9446" />

🔹 Step 2: Go to Humburger --> Compute --> Instance

<img width="1365" height="600" alt="image" src="https://github.com/user-attachments/assets/e320cece-876f-4578-9dfc-a880bf996de0" />

🔹 Step 3:  Once you get in Instance click on create and then fill d details like Name , Compartment name 
After filling the details scroll down you will see the placement section under that section you have to select availabilty domain which is "AD1".

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/c92a9820-712b-4d8e-9840-25fe2cc3ad4f" />

<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/8da23d1d-bf1a-49e8-b442-16325b7ff507" />

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/053cfafe-4267-4953-b499-bb511110a504" />
 
🔹 Step 3: After that scroll down and you will see Advance option click on that, now you have to select capacity type there are 5 types.
            Out of it we have to select "On-demand capacity" .

    * On-demand capacity 
    * preemtible capacity
    * capacity reservation
    * dedicated host
    * compute cluster

       
<img width="1365" height="595" alt="image" src="https://github.com/user-attachments/assets/84df2a35-f04d-4fd9-ad23-c6b696c5297f" />



  Explain in details :- 

## 1. On-Demand Capacity

👉 Default & most commonly used

Simple meaning:
You create a server anytime, and OCI gives you one instantly.

Real-life example:
Like booking a cab on Uber 🚗—you request, and you get it immediately.

Key points:

* No long-term commitment
* Always available (most of the time)
* Slightly higher cost than some options

**✔ Best for: Normal usage, labs, learning, most projects**

## 2. Preemptible Capacity

👉 Cheap but risky

Simple meaning:

OCI gives you unused servers at low cost—but can take them back anytime.

Real-life example:

Like sitting in a train without reservation 🚆—if the seat owner comes, you must leave.

Key points:

* Very low cost 💰
* Can be stopped anytime by OCI
* Not reliable for important work

✔ Best for: Testing, batch jobs, temporary work

## 3. Capacity Reservation

👉 You reserve resources in advance

Simple meaning:
You book capacity even before using it.

Real-life example:
Like reserving seats for a movie in advance 🎟️—no tension later.

Key points:

* Guaranteed availability
* You pay even if not fully used
* Useful during high demand

✔ Best for: Critical workloads where availability is must

## 4. Dedicated Host

👉 Full physical server just for you

Simple meaning:
You don’t share hardware with anyone else.

Real-life example:
Like renting an entire bungalow 🏠 instead of a flat.

Key points:

* Highest isolation & security
* Expensive 💸
* Full control over hardware

✔ Best for: Compliance, security-heavy applications

## 5. Compute Cluster

👉 Group of machines working together

Simple meaning:
Multiple servers connected for very high performance.

Real-life example:
Like a team of workers 👷 doing one big job together instead of one person.

Key points:

* Very high performance
* Used for heavy processing (AI, HPC, analytics)
* Complex setup

✔ Best for: Advanced workloads (not typical OIC use)

<img width="794" height="321" alt="image" src="https://github.com/user-attachments/assets/e903dbef-123b-4776-b524-b4a7e143e941" />


***


🔹 Step 4: After that there will be Fault domain which oracle itself choose by default we don't have todo anything.
   
<img width="1365" height="603" alt="image" src="https://github.com/user-attachments/assets/eb46bf7e-70c6-48db-a79d-4586f9598c2e" />


🔹 Step 5: Next scroll down you will view Image and shape , click on "Change Image" and select Oracle Linus image 

<img width="1365" height="574" alt="image" src="https://github.com/user-attachments/assets/90da0172-339c-4ede-b96b-9442ae6957f2" />

<img width="1365" height="599" alt="image" src="https://github.com/user-attachments/assets/9f5b5d47-8f4f-4410-a9c5-29ffb532d031" />

🔹 Step 6: Go down --> Shape --> click on "Change Shape"  ---> select "Virtual Machine" ---> Shape series you have to select "AMD" and then select shape name of your server we have select "VM.standard.E5.Flex" this indicated the size of the server in another word we called tshirt size of your server --> and then click on select shape 

<img width="1365" height="599" alt="image" src="https://github.com/user-attachments/assets/fb443f6f-1d63-4e1c-8b3f-ba18c1763e3a" />

<img width="1365" height="600" alt="image" src="https://github.com/user-attachments/assets/55a32231-1967-4c5a-b1fa-01273f1034e7" />

<img width="1365" height="602" alt="image" src="https://github.com/user-attachments/assets/3698f2ab-6e61-44b3-8afc-00a19e05e8cc" />


🔹 Step 7: Once you select shape , you have to click on next button 

<img width="1365" height="602" alt="image" src="https://github.com/user-attachments/assets/fdecb9a9-0005-4116-bbc1-93af81fd2292" />


🔹 Step 8: After that in Security Section don't do anything just simple click on next 

<img width="1365" height="600" alt="image" src="https://github.com/user-attachments/assets/86f414c8-cf53-4e44-8b7a-3316514c4a4a" />


🔹 Step 9: Now in Network section select Primary network as a "Select existing virtual cloud network" And under Virtual cloud network compartment select the "Hub_Network_Compartment", make sure the compartment selection is very curcial seelct wisely ---> after that in Subnet section select "Select existing subnet" and select subnet compartment as  "Hub_Network_Compartment" And subnet as "public subnet-Hub_Network (regional)" 

<img width="1358" height="600" alt="image" src="https://github.com/user-attachments/assets/4c54befe-ee8b-4b24-b2ca-29ef536f11f0" />

<img width="1363" height="593" alt="image" src="https://github.com/user-attachments/assets/4dee9b6a-607a-4289-ab9f-8157cce31cce" />


🔹 Step 10: After that in same Networking page you will see  Private IPv4 address assignment in that keep Private IPv4 address as "Automatically assign private IPv4 address"

<img width="1365" height="600" alt="image" src="https://github.com/user-attachments/assets/a47d6240-603c-4756-8f79-0c8b40d46f15" />

🔹 Step 11: After that in Public IPv4 address assignment make sure that the Automatically assign public IPv4 address should always be enabled 

<img width="1365" height="601" alt="image" src="https://github.com/user-attachments/assets/74156eb3-c7a1-4180-a0c9-1646f7058ca5" />


🔹 Step 12: Now if we scroll down you will see Add SSH keys make sure that for a fisrt time if we are creating instance we have to select "Generate a key pair for me" because it will generate private and public key for us after that once you download on both of them saved it in local folder one more thing this 2 keys are in pem format but we have to login in server we haev convert private key into ppk format and for that for purpose we have softwatre called putty gen. 

<img width="1362" height="593" alt="image" src="https://github.com/user-attachments/assets/43505ed2-9337-49db-91f1-ed3fa85f4e0f" />

🔹 Step 13: Now once you download the keys click on next then Storage section will come in that under Boot volume you will get "Specify a custom boot volume size and performance setting" enabled that 

<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/17ff3019-618e-426d-be6b-0069bff155ef" />

--------------
Once you enabled that, Boot volumn Size will appear make it 100GB Size as per oracle says because if u need to update after ctreating server your application will not hang 

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/36bc2d58-a962-431d-8515-c79d32ef20ad" />
------------------------


🔹 Step 14: After that just simple click on next and click on create 

<img width="1365" height="602" alt="image" src="https://github.com/user-attachments/assets/e8f44a5e-cd70-4e6b-be9a-d8a579da675f" />



🔹 Step 15: So now the server is created Now just refresh the page or again go to humburger and click on Compute --> Instacne and select your compartment in which you created the server/instance once you select you will see your server name 

<img width="1365" height="646" alt="image" src="https://github.com/user-attachments/assets/3b26b334-ec6f-4458-bad6-9dc0b2f3f595" />

🔹 Step 16: in Instances page you will see your server along with that you will get your public / private IP 
<img width="1362" height="591" alt="image" src="https://github.com/user-attachments/assets/0ebb8416-66d4-43d2-a557-2415b1fd6f60" />

🔹 Step 17: Now we have to convert the private key from .pem format to .ppk format which we have donwloaded in step 13, for that we need putty and putty gen software 
<img width="626" height="478" alt="image" src="https://github.com/user-attachments/assets/d3bcb914-1fc3-481a-a8d1-c6e7380491f9" />

🔹 Step 18: In Puttygen software click on "Load" button

<img width="605" height="467" alt="image" src="https://github.com/user-attachments/assets/2190e1c5-2773-43af-b6be-b4c59652cd73" />
 
🔹 Step 19: After that select the private key ppk format from your local folder

<img width="607" height="474" alt="image" src="https://github.com/user-attachments/assets/fa4a458d-bc8b-4ac9-81fa-a2ca8cc54b5b" />

🔹 Step 20: after that once you select the file --> Click on "Saved private key" and give a nme for your private key and save in our loacal folder with format .PPK 

<img width="604" height="472" alt="image" src="https://github.com/user-attachments/assets/423803f6-5d16-46b4-bad4-2fa23a864cd8" />

🔹 Step 21: Now how to login in our server you have to copy the public ip from the instance where you created your server

<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/ec7ef4ad-4cfa-4494-bdeb-5d5707c1e634" />

🔹 Step 22: Once you copied the public ip and then open the putty software and paste the public ip under host Name and the go into Connection --> under SSH and click on Auth --> Credential --> there under Public key authentication click on browser and select the file which we have converted to .ppk format uplaod that file 

<img width="455" height="446" alt="image" src="https://github.com/user-attachments/assets/afb0fb04-c4ea-421f-b5ae-07a8b3dc1df9" />

<img width="455" height="446" alt="image" src="https://github.com/user-attachments/assets/89ab969f-6545-49f8-bf0a-22b634bf6c06" />

<img width="458" height="451" alt="image" src="https://github.com/user-attachments/assets/8c05435a-49da-41fd-9546-86cac1d91dd8" />

🔹 Step 22: After that one pop-up will come select active and then give login name as opc  

<img width="698" height="520" alt="image" src="https://github.com/user-attachments/assets/5ccddee7-6d9d-4f06-806e-bd679548db3e" />

<img width="711" height="455" alt="image" src="https://github.com/user-attachments/assets/b592f136-7ab9-40cf-aed0-afc55361f55d" />

🔹 Step 23: after that type cat /etc/oracle-release

<img width="669" height="413" alt="image" src="https://github.com/user-attachments/assets/801f4bc2-6cfc-447d-853b-ad6891c9d6e2" />




