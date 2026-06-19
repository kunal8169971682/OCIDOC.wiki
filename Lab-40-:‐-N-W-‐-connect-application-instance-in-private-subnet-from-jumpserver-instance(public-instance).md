# N W ‐ connect application instance in private subnet from jumpserver instance(public instance)

## Scenario

An Application Instance is deployed in a private subnet without a public IP address. To securely access this instance, a Jump Server is deployed in a public subnet with a public IP address. The required Security List and Route Table configurations are in place to allow communication between the two instances. The objective is to validate connectivity and establish SSH access from the Jump Server to the Application Instance using its private IP address.


## Prerequisites

### * A VCN must be available.
### * One Public Subnet for the Jump Server.
### * One Private Subnet for the Application Instance.

### * A Jump Server instance deployed in the Public Subnet with:

###  a. Public IP Address
###  b. Private IP Address

### * An Application Instance deployed in the Private Subnet with:
###   
###    a. Private IP Address

<img width="1128" height="314" alt="image" src="https://github.com/user-attachments/assets/15196419-ebd0-4b2a-b0e5-7df0589dba7a" />

***
# Lab Practice......................

### Step 1: Log in to the Jump Server (Connect to the Jump Server (bastion_server) using its Public IP address and SSH key.)

<img width="639" height="182" alt="image" src="https://github.com/user-attachments/assets/e902ae5f-fc77-4764-b6c6-714552271d27" />


### Step 2 : Configure Ingress Rules on the Private Subnet

To allow communication from the Jump Server to the Application Instance, add the following Ingress Rules in the Security List associated with the Private Subnet:

• Allow ICMP traffic from the Public Subnet CIDR for Ping validation.

• Allow TCP Port 22 (SSH) from the Public Subnet CIDR for SSH connectivity.

<img width="1041" height="330" alt="image" src="https://github.com/user-attachments/assets/33c4154b-9575-414c-9fce-926e56cc1685" />

<img width="1137" height="310" alt="image" src="https://github.com/user-attachments/assets/e1d1a506-63f0-4032-9a61-acff4c192b2b" />


### Step 3 : Configure Egress Rules on the Public Subnet

To allow outbound communication from the Jump Server to the Application Instance, add the following Egress Rule in the Security List associated with the Public Subnet:

• Allow ICMP traffic to the Private Subnet CIDR for Ping connectivity

• Allow TCP Port 22 (SSH) to the Private Subnet CIDR for SSH connectivity.

<img width="1114" height="315" alt="image" src="https://github.com/user-attachments/assets/502420ea-c562-4a63-87a8-d929a3ac46e9" />

<img width="1143" height="479" alt="image" src="https://github.com/user-attachments/assets/467e3ee3-139e-4ad2-9406-799cbe9f6eb2" />


### Step 4 : Verify Network Connectivity

From the Jump Server, verify connectivity to the Application Instance using the ping command:

                     ping <Application_Instance_Private_IP>

                     ping 10.0.0.153

<img width="1143" height="440" alt="image" src="https://github.com/user-attachments/assets/8c3e48ce-c592-424c-8fc7-878a330d6184" />

<img width="686" height="423" alt="image" src="https://github.com/user-attachments/assets/4d43806b-0547-4954-93ff-6e16adab62af" />


our ping is successful, verify SSH port reachability using telnet:

                telnet <Application_Instance_Private_IP> 22

                telnet 10.0.0.153 22

<img width="576" height="241" alt="image" src="https://github.com/user-attachments/assets/4a1cf81b-702b-423d-9a8e-0cadc9b8ba67" />

Successful responses confirm that network communication and SSH port access between the Jump Server and the Application Instance are working correctly.


### Step 5 : Create a Directory and Store the SSH Private Key

Create a directory on the Jump Server to store the SSH private key securely.

                    mkdir keys

                    ls -lrth


<img width="477" height="152" alt="image" src="https://github.com/user-attachments/assets/239570be-6ecc-4c2b-82f9-8fa18834cbcd" />


Navigate to the directory and create a file with the .pem extension. Paste the private key content into the file and save it.

                          cd keys

                          vi privatekey.pem

                          cat privatekey.pem

------------------------------------------------------------------

**<img width="820" height="296" alt="image" src="https://github.com/user-attachments/assets/7b58425c-53d8-4d1e-975e-050610ec365f" />**

**If you're stuck and can't type commands**
**1. Press Esc a few times.**
**2. Type:      :q!**

**3. Press Enter.**

**This will force quit without saving changes.**


**<img width="798" height="270" alt="image" src="https://github.com/user-attachments/assets/fdb6fa89-8ffd-443d-85b7-4dc8e17abf1c" />**

-------------------------------------------------


<img width="684" height="654" alt="image" src="https://github.com/user-attachments/assets/26f917a9-62d8-42b6-b11c-0020db9b51f0" />

Assign the appropriate permissions to the private key file to ensure secure SSH authentication.

                                      
                                   chmod 600 <path of file>

                                   chmod 600 /root/keys/privatekey.pem

<img width="690" height="247" alt="image" src="https://github.com/user-attachments/assets/7c40d547-ff6f-44d6-8bcc-c8c4b14f138d" />


### Step 6: Log in to the Application Instance from the Jump Server

Use the SSH private key stored on the Jump Server to establish an SSH connection to the Application Instance using its private IP address.

              ssh -i <path of ssh key file> opc@<Application_Instance_Private_IP>
      
             ssh -i /root/keys/privatekey.pem opc@10.0.0.153


<img width="825" height="227" alt="image" src="https://github.com/user-attachments/assets/ba2d7d38-5a2e-4ad7-9ef4-87b4b08974ce" />

**And as you can see we have shifted from jump server (bastion_server) to app_server.**












