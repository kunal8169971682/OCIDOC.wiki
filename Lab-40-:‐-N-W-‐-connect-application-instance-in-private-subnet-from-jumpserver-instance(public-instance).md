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

Step 1: Log in to the Jump Server

Connect to the Jump Server (bastion_server) using its Public IP address and SSH key.





