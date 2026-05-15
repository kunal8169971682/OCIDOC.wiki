# ☁️ OCI Cloud Shell

OCI Cloud Shell is a ready-to-use terminal (command line) that you can open directly in your browser to manage your OCI resources.

✅ Key Features (Simple)

* 🖥️ Pre-installed tools

Already has tools like OCI CLI, Git, Terraform

👉 No need to install anything

* 🌐 Works in browser

Just open it from OCI Console and start using

* 🔐 Auto login

Already connected to your account

👉 No need to configure login manually

* 💾 Storage available

You can save files, and they stay even after session ends

-----------------------------------

✅ Why It’s Useful (Simple)
* No setup required — start working instantly
* Run commands to manage OCI resources
* Helpful for testing, troubleshooting, and automation

🔹 One-Line Definition (For Interview)

👉 “OCI Cloud Shell is a browser-based terminal with pre-installed tools to manage OCI resources without any setup.”

***

# 🧑‍💻 How to work on OCI Cloud Shell

Step 1- Go to developer option and select cloud shell

<img width="1365" height="601" alt="1" src="https://github.com/user-attachments/assets/3070e5e3-a945-446e-a8ba-889ed25ea771" />


By default, we can see that we are connected to a public network where we can run basic Linux commands.

<img width="1365" height="545" alt="2" src="https://github.com/user-attachments/assets/c1ae19d6-52f9-4606-9523-23c3a4d07fc6" />

<img width="1365" height="565" alt="3" src="https://github.com/user-attachments/assets/88a270e9-5e7d-48eb-85b0-26d590440493" />


## 🔐 To connect cloud shell via private network

Step 1- To connect via private network, switch the network from public to "Private network definition list"

<img width="1366" height="768" alt="4" src="https://github.com/user-attachments/assets/1f832328-bf54-430b-b801-1ad2ee1ede4f" />


In above screenshot we can see, multiple networks, let's try to understand what it means?


* Public Network - It connects our cloud shell to internet

* OCI Service Network - OCI Service Network is Oracle’s internal network infrastructure used to host and deliver public cloud services, including Cloud Shell

* Private network definition list - This option allows us to use predefined private network configurations. OCI administrators can create reusable private network definitions.

* Ephemeral Private Network Setup - It is a temporary private network created for short-term communication and automatically removed after use.


Step 2- Now, select Create private network definition option and select the compartment (where you have created the VCN), enter a name for the private network definition, select ‘Use as active network,’ and then click on ‘Create.’”

<img width="1365" height="600" alt="5" src="https://github.com/user-attachments/assets/9d94708c-352b-482f-8e97-d2d18666484c" />


<img width="1365" height="578" alt="6" src="https://github.com/user-attachments/assets/89e7dc49-5429-4770-9bee-06d20092ee31" />


Step 3- After creating if we want to use this private network we need to click on Use as Active Network

<img width="1365" height="598" alt="7" src="https://github.com/user-attachments/assets/34bb4777-db6b-4c1c-9385-1290bb364cc9" />


<img width="1330" height="433" alt="7-1" src="https://github.com/user-attachments/assets/9d4fd4d5-863d-4c80-aa66-3865099c57d3" />


<img width="1365" height="271" alt="7-2" src="https://github.com/user-attachments/assets/d05d5813-385b-4942-b9b7-be691b5f3555" />


<img width="511" height="582" alt="image" src="https://github.com/user-attachments/assets/a122a332-5fab-4349-bce9-b97d80a40d05" />



***

## 📥 How to download files from cloud shell?

We can only download the files from home directory

Step 1- Let's create a directory and inside that directory we create a file which we will download from OCI cloud shell to our laptop.

<img width="1363" height="534" alt="8" src="https://github.com/user-attachments/assets/6f5e9c9a-2b29-49bd-bc5a-51182ef96d16" />


<img width="1365" height="602" alt="9" src="https://github.com/user-attachments/assets/fe51470b-8686-4c0c-b971-d1fdbe1b4f1c" />


<img width="1360" height="594" alt="9-1" src="https://github.com/user-attachments/assets/f932651e-e858-4070-a2d6-4e094e3c27a8" />


<img width="1365" height="599" alt="10" src="https://github.com/user-attachments/assets/aad1a802-1d92-43af-a0c1-9db9b0b178af" />


### Note :- Actually i have recreate the directory because the previous abc.txt is been deleted so now i have created again with new naming convention "kp.txt"


Step 2- To download the file, click on setting option and select the option download

<img width="1366" height="768" alt="11" src="https://github.com/user-attachments/assets/94ecfc3f-3388-4db8-bc0f-22966bd2f6d5" />


Step 3- Give path of file only, as it'll take home path by default


<img width="1359" height="521" alt="12" src="https://github.com/user-attachments/assets/309d043f-40e9-47fc-a508-41e673dcc6ed" />


<img width="1365" height="549" alt="13" src="https://github.com/user-attachments/assets/287a705e-ecbc-4594-8856-6f382df89b16" />


### Note :- This file/document contain hub related information.