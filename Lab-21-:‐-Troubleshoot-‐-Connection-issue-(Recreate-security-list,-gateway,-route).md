🔥 Firewall Troubleshooting

 Step 1- Navigate to Networking and select the option Virtual Cloud Networks

<img width="1365" height="599" alt="1" src="https://github.com/user-attachments/assets/9ab72d59-0fb3-4755-abbe-c71e60d8e9c3" />

<img width="1375" height="568" alt="2" src="https://github.com/user-attachments/assets/789d3f11-80e2-4178-a444-f89577a4b20c" />


 Step 2- Navigate to the compartment where our network is created

<img width="1365" height="600" alt="3" src="https://github.com/user-attachments/assets/6f179b8d-44ba-4ff4-8473-d64787767121" />

<img width="1368" height="585" alt="3-1" src="https://github.com/user-attachments/assets/cfe81a76-5c5f-42a6-899a-c1d27b3e9968" />


 Step 3- Under Amazon-Network go to subnet tab and click on [public subnet-Amazon-Network], as our instance is hosted on it.

<img width="1365" height="601" alt="4" src="https://github.com/user-attachments/assets/79c0e710-54c9-4b16-80c7-5c6d3e7b36cc" />


Step 4- Inside public subnet-Amazon-Network go to security tab which is equivalent to firewall and select the option [Default Security List for Amazon-Network]

<img width="1365" height="575" alt="5" src="https://github.com/user-attachments/assets/91bb8145-bb79-448e-a193-6443b801565d" />


Step 5- Under Default Security List for Amazon-Network select the tab security rules

<img width="1365" height="602" alt="6" src="https://github.com/user-attachments/assets/6b4fcee2-565c-48b3-8afc-e03581cb731e" />

<img width="1365" height="576" alt="6-1" src="https://github.com/user-attachments/assets/23937827-fa33-462b-9eb3-9ba28f4ad5a9" />

--------------------------------------------------
## 🔹 Ingress vs Egress (OCI)

<img width="847" height="337" alt="image" src="https://github.com/user-attachments/assets/eb6dba15-6937-4337-895c-2916a3cc0792" />


<img width="822" height="223" alt="image" src="https://github.com/user-attachments/assets/777ab1f2-ae23-46b6-a863-aa47c6bd193f" />


🔹 One-Line Memory Trick

* 👉 Ingress = Incoming
* 👉 Egress = Exit (Outgoing)

--------------------------------------------------------------------

Step 6- To form a connectivity via putty this rule is mandatory

<img width="1365" height="608" alt="7" src="https://github.com/user-attachments/assets/4b9f5b81-1a13-4aff-a2ee-a7a26513d886" />


Step 7- As we can see "TCP traffic for ports: 22 SSH Remote Login Protocol" rule is there hence we can login.

<img width="1365" height="298" alt="8" src="https://github.com/user-attachments/assets/2627bfd8-eda3-4fc6-b126-13775f89bf9e" />


Step 8- What if we delete the rule "TCP traffic for ports: 22 SSH Remote Login Protocol" ?

<img width="1365" height="599" alt="9" src="https://github.com/user-attachments/assets/6e191147-9d46-4ff1-83ec-1e9c4f1848e2" />

<img width="1356" height="508" alt="9-1" src="https://github.com/user-attachments/assets/f317cf92-0580-4e0c-8563-af2369386d68" />



We'll not be able to login

<img width="666" height="421" alt="10-1" src="https://github.com/user-attachments/assets/31f16c28-3a0f-46df-9196-26a3748a9bc6" />


Step 9- To fix the issue lets add back the rule "TCP traffic for ports: 22 SSH Remote Login Protocol"

<img width="1377" height="575" alt="11" src="https://github.com/user-attachments/assets/13873332-9960-40a8-8f87-becfa63401cf" />

Now, let's try to login again

<img width="663" height="407" alt="12" src="https://github.com/user-attachments/assets/155fb501-4cf9-400f-ba1a-24e7ac95e146" />

--------------------------------------------------

# 🔧 Troubleshooting Routes and Gateways

Step 1- Inside public subnet-Amazon-Network, we'll see the route table / If we delete the route rule, we'll not be able to connect to internet


<img width="1365" height="576" alt="13" src="https://github.com/user-attachments/assets/3905f82d-4e54-44f7-a223-f28d88b5a047" />

<img width="1365" height="581" alt="14" src="https://github.com/user-attachments/assets/b14ccee3-1d03-44f7-9162-50910e45ca26" />

<img width="666" height="421" alt="10-1" src="https://github.com/user-attachments/assets/31f16c28-3a0f-46df-9196-26a3748a9bc6" />


Step 2- Navigate to Amazon-Network and select the gateway tab

<img width="1365" height="600" alt="16" src="https://github.com/user-attachments/assets/cba58ebc-fef4-4ecd-85e0-48308dac5be5" />

lets terminate the internet gateway

<img width="1362" height="461" alt="16-1" src="https://github.com/user-attachments/assets/9f462997-7c96-43d5-a85f-5e5d09064295" />


Now, we cannot login to putty

<img width="666" height="421" alt="10-1" src="https://github.com/user-attachments/assets/31f16c28-3a0f-46df-9196-26a3748a9bc6" />


Step 3- Let's create the route table back

<img width="1365" height="570" alt="17" src="https://github.com/user-attachments/assets/194e7187-e447-45ed-872e-a258e2d98cfd" />

As there is no gateway, we can't create route table.

Step 4- As we know to land traffic, we need internet gateway, so let's create it

<img width="1365" height="594" alt="18" src="https://github.com/user-attachments/assets/2835a3e1-b2cf-4e05-8e4b-13ab3718bfe6" />

<img width="1144" height="272" alt="18-1" src="https://github.com/user-attachments/assets/9775b379-ac4e-4ee9-9030-18dc40ff1de7" />


Step 5- As we have internet gateway, let's create route

<img width="1365" height="608" alt="18-2" src="https://github.com/user-attachments/assets/086bef4d-223b-4f22-97b9-8725c2a3bde4" />

<img width="1365" height="591" alt="18-3" src="https://github.com/user-attachments/assets/484efe27-decd-4af0-8800-d8d8704b5f27" />


Step 6- Now let's try to reconnect via putty

<img width="690" height="420" alt="19" src="https://github.com/user-attachments/assets/0d6b3d23-6962-4b89-8fb3-457bf4338217" />

