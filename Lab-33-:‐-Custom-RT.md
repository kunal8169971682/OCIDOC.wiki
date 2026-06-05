# What is Custom Route Table in OCI

What is a Route Table?

In Oracle Cloud Infrastructure (OCI), a Route Table is a set of rules that tells network traffic where to go when it leaves a subnet.

Think of it like a Google Maps for your network. When a packet wants to travel to a destination, the route table decides the next path it should take.

## Simple Example

Imagine you live in a city and want to travel somewhere:

* If the destination is inside your city → take local roads.
* If the destination is outside your city → take the highway.

Similarly, in OCI:

* Traffic within the VCN uses local routing.
* Traffic going to the internet uses an Internet Gateway.
* Traffic going to a private network uses a DRG or NAT Gateway.


## What is a Custom Route Table?

A Custom Route Table helps us decide where network traffic should go by creating our own routing rules for specific subnets or resources in OCI.Default Route Table vs Custom Route Table

## Why Use Custom Route Tables?

• Network segmentation

• Better security control

• Different routing policies for different subnets

• Traffic steering through firewalls

• Hybrid cloud connectivity through DRG

• Separate routing for public and private workloads

-----------------------------------------------------------------------------

# Steps to Create a Custom Route Table

### Step 1:- Navigate to Networking → Virtual Cloud Networks (VCN) → Select VCN → Select Routing → Click Create Route Table.

<img width="1370" height="603" alt="image" src="https://github.com/user-attachments/assets/e008b253-77e0-44c5-87c0-faaad17d8571" />

<img width="1365" height="569" alt="image" src="https://github.com/user-attachments/assets/82a27ade-e518-44fd-8743-b16a84a55196" />

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/b348dc7a-b7f7-423a-bc23-0e0152cce9f3" />

### Step 2:- Inside Create Route Table Give name Select compartment Click on create

<img width="1365" height="595" alt="image" src="https://github.com/user-attachments/assets/37d56e96-ef19-4c0c-a24c-a7562192743e" />

### Step 3:- To add rule in route table, click on custom route table which we have created now 

<img width="1365" height="441" alt="image" src="https://github.com/user-attachments/assets/f3b7e13f-4d74-4203-a6bb-3374f69f36c3" />

Step 4:- Then Click on Add Route Rules then add Route Rules 

<img width="1365" height="575" alt="image" src="https://github.com/user-attachments/assets/4b3d5339-3177-4e9d-b8d6-27df298572dd" />


<img width="1365" height="533" alt="image" src="https://github.com/user-attachments/assets/bed5fcba-dcd0-487d-b098-9ef172284646" />

Step 5:- To attach the Route Table to subnet- Go to the subnet, select public subnet and attach the newly created custom route table.

<img width="1362" height="566" alt="image" src="https://github.com/user-attachments/assets/966b1815-3edd-4488-be9a-32e36a50b044" />

a. Click on Edit :-

<img width="1365" height="571" alt="image" src="https://github.com/user-attachments/assets/5f6f3560-05e6-46f1-87cf-c0cc00d691fe" />


b. Select Custom Route Table and Click Save Changes :-

<img width="1106" height="593" alt="image" src="https://github.com/user-attachments/assets/e72b78fd-4497-42f4-8a8e-b851e32ae44f" />


c. Now Our Custom Route Table successfully attached to public subnet

<img width="1365" height="567" alt="image" src="https://github.com/user-attachments/assets/910ae206-ce69-4f03-a079-a01048c170a7" />

<img width="1365" height="214" alt="image" src="https://github.com/user-attachments/assets/d80c42cf-1547-47c9-acc6-6f73e66f090d" />






