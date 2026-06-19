# N W ‐ connect application instance in private subnet from jumpserver instance(public instance)

## Scenario

An Application Instance is deployed in a private subnet without a public IP address. To securely access this instance, a Jump Server is deployed in a public subnet with a public IP address. The required Security List and Route Table configurations are in place to allow communication between the two instances. The objective is to validate connectivity and establish SSH access from the Jump Server to the Application Instance using its private IP address.


## Prerequisites

* A VCN must be available.
* One Public Subnet for the Jump Server.
* One Private Subnet for the Application Instance.
* A Jump Server instance deployed in the Public Subnet with:

 a. Public IP Address
 b. Private IP Address

* An Application Instance deployed in the Private Subnet with:
  
   a. Private IP Address

***
Lab Practice

Step 1: Create 2 server (instances), one with public subnet which is bastion_test_server and another one we create in private subnet which is app_server

<img width="1128" height="314" alt="image" src="https://github.com/user-attachments/assets/15196419-ebd0-4b2a-b0e5-7df0589dba7a" />

Step 2 : 






