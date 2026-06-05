# Create HUB VCN Manually 

## To terminate (delete) a VCN in OCI, you must first delete all resources attached to it. OCI will not allow you to delete a VCN if dependencies exist.

## Steps to Delete a VCN in OCI

### 1. Log in to OCI Console

* Sign in to your OCI account.
* Select the correct compartment.

<img width="1365" height="601" alt="image" src="https://github.com/user-attachments/assets/ee55ab2e-b506-4bc0-93b6-4f0a9f12f61a" />

<img width="1365" height="544" alt="image" src="https://github.com/user-attachments/assets/df64b723-d530-4d3f-b682-51c77b05a385" />

<img width="1365" height="477" alt="image" src="https://github.com/user-attachments/assets/537d974d-11ef-4cca-90a0-001cd05998e2" />

------------------------------------------------------

### 2. Check Resources Attached to the VCN

Click your VCN and review attached resources such as:

* Subnets
* Compute Instances  
* Internet Gateway
* NAT Gateway
* Service Gateway
* Dynamic Routing Gateway (DRG)
* Route Tables
* Security Lists
* Network Security Groups (NSGs)
* Private Endpoints

Once everything is terminated now try to delete VCN .

-----------------------------------------------------

#  Create the VCN

### Step 1. Open the OCI Console, open the navigation menu, and go to Networking > Virtual Cloud Networks.

### Step 2. Ensure you are in the correct Compartment.

### Step 3. Click Create VCN.

<img width="1365" height="469" alt="image" src="https://github.com/user-attachments/assets/fa1304bf-8a7f-45bf-9ebc-042d911e2fcb" />

### Step 4. Fill in the details:

Name: Hub_vcn

Create in Compartment: (Select your preferred compartment)

IPv4 CIDR Block: 10.0.0.0/24  And Also Scroll to the bottom and click Create VCN.

<img width="1365" height="575" alt="image" src="https://github.com/user-attachments/assets/1c8b6174-d0aa-4d80-b5e0-ae9528218586" />

<img width="1365" height="585" alt="image" src="https://github.com/user-attachments/assets/6abdc5ba-e57a-40ad-8345-22fd3b5230b7" />

-----------------------------------------------

#  Create the Gateways (The Doors)

## A Hub VCN needs to communicate with the outside world and other internal networks. Let's create the necessary gateways.

## Inside newly created Hub_VCN details page, Click on Gateways

Step 1. Internet Gateway (IGW) - For direct public internet traffic

• Internet Gateways > Create Internet Gateway.

<img width="1365" height="554" alt="image" src="https://github.com/user-attachments/assets/ade6854a-5e61-4881-8f91-0cec86a67db6" />

<img width="1365" height="423" alt="image" src="https://github.com/user-attachments/assets/edc52ae0-0b0f-4771-a46f-71a961bd26e3" />

Step 2. Name it Hub_igw and click Create.

<img width="1374" height="580" alt="image" src="https://github.com/user-attachments/assets/e0a9ce70-261f-40e8-82da-fb797978eec3" />

<img width="1354" height="427" alt="image" src="https://github.com/user-attachments/assets/e486ac3e-0a55-4e4c-a1fa-2c2b8f4dc275" />

--------------------------------------------------------------

# Create Custom Route Tables

Instead of using the single Default Route Table for everything, we want discrete control over how traffic moves through our subnets.

Under Resources in your VCN page, click Routing > Create Route Table:

<img width="1348" height="544" alt="image" src="https://github.com/user-attachments/assets/e74c231d-8656-433f-ac13-6d938000dffd" />

<img width="1365" height="587" alt="image" src="https://github.com/user-attachments/assets/015da0e7-685a-4be2-abc4-00860877003d" />

<img width="1365" height="560" alt="image" src="https://github.com/user-attachments/assets/97638f5b-867c-4a14-a2f6-2783e5ad6197" />

Public Subnet Route Table (hub_publicsub_rt)

Go to Route Rules. Click on Add Route Rules

<img width="1365" height="490" alt="image" src="https://github.com/user-attachments/assets/71be3200-4211-40a7-8d16-a1b55aa08457" />


Add the following rules:

• Target Type: Internet Gateway

• Destination CIDR: 0.0.0.0/0

• Target: Hub_igw

Click Add Route Rules

<img width="1365" height="569" alt="image" src="https://github.com/user-attachments/assets/b2cccd12-0d86-4834-b3d1-b64cbbdd63df" />


***

Create Security Lists

Let's define basic guidelines for traffic. Click Security Lists > Create Security List:

<img width="1368" height="542" alt="image" src="https://github.com/user-attachments/assets/e20121cf-de45-46c0-9ae4-ed095a0f96c2" />

