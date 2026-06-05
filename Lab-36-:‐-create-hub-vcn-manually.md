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

### Step 1. Internet Gateway (IGW) - For direct public internet traffic

### • Internet Gateways > Create Internet Gateway.

<img width="1365" height="554" alt="image" src="https://github.com/user-attachments/assets/ade6854a-5e61-4881-8f91-0cec86a67db6" />

<img width="1365" height="423" alt="image" src="https://github.com/user-attachments/assets/edc52ae0-0b0f-4771-a46f-71a961bd26e3" />

### Step 2. Name it Hub_igw and click Create.

<img width="1374" height="580" alt="image" src="https://github.com/user-attachments/assets/e0a9ce70-261f-40e8-82da-fb797978eec3" />

<img width="1354" height="427" alt="image" src="https://github.com/user-attachments/assets/e486ac3e-0a55-4e4c-a1fa-2c2b8f4dc275" />

--------------------------------------------------------------

# Create Custom Route Tables

### Instead of using the single Default Route Table for everything, we want discrete control over how traffic moves through our subnets.

### Under Resources in your VCN page, click Routing > Create Route Table:

<img width="1348" height="544" alt="image" src="https://github.com/user-attachments/assets/e74c231d-8656-433f-ac13-6d938000dffd" />

<img width="1365" height="587" alt="image" src="https://github.com/user-attachments/assets/015da0e7-685a-4be2-abc4-00860877003d" />

<img width="1365" height="560" alt="image" src="https://github.com/user-attachments/assets/97638f5b-867c-4a14-a2f6-2783e5ad6197" />

### Public Subnet Route Table (hub_publicsub_rt)

### Go to Route Rules. Click on Add Route Rules

<img width="1365" height="490" alt="image" src="https://github.com/user-attachments/assets/71be3200-4211-40a7-8d16-a1b55aa08457" />


### Add the following rules:

### • Target Type: Internet Gateway

### • Destination CIDR: 0.0.0.0/0

### • Target: Hub_igw

### Click Add Route Rules

<img width="1365" height="569" alt="image" src="https://github.com/user-attachments/assets/b2cccd12-0d86-4834-b3d1-b64cbbdd63df" />


***

# Create Security Lists

### Let's define basic guidelines for traffic. Click Security Lists > Create Security List:

<img width="1368" height="542" alt="image" src="https://github.com/user-attachments/assets/e20121cf-de45-46c0-9ae4-ed095a0f96c2" />

<img width="1377" height="575" alt="image" src="https://github.com/user-attachments/assets/ced740cc-d758-41c2-9e31-ffdb5f876f4b" />

<img width="1129" height="424" alt="image" src="https://github.com/user-attachments/assets/5cf5fc63-c20a-4e0d-9c12-8067d74353fb" />


## Inside Security List (hub_sl)

## Security Rules > Add Ingress Rules

## • Ingress Rule: Allow Port 22 (SSH) ,IP Protocol TCP

## • Ingress Rule: Allow Protocol ICMP

<img width="1129" height="424" alt="image" src="https://github.com/user-attachments/assets/00c7dca6-ee2a-4545-a1cb-cb393f9e18e5" />

<img width="1139" height="425" alt="image" src="https://github.com/user-attachments/assets/d72c911e-5680-496c-819d-cca481b66025" />

<img width="1150" height="395" alt="image" src="https://github.com/user-attachments/assets/5d84e35e-60e2-4721-a047-c726927b1113" />


## Security Rules > Add Egress Rules

## • Egress Rule: Allow all traffic (0.0.0.0/0) out.


<img width="1143" height="283" alt="image" src="https://github.com/user-attachments/assets/bed75141-2c9b-4cbe-a744-87f56af892e4" />

<img width="1366" height="577" alt="image" src="https://github.com/user-attachments/assets/97521cb0-590f-469f-8c70-5dfba7ecbf35" />


***


# Create the Subnets

### Now that the foundational routing and security boundaries are built, let's create the actual subnets.

### Click Subnets > Create Subnet:

<img width="1154" height="379" alt="image" src="https://github.com/user-attachments/assets/732af85e-695f-410b-9949-91897cda775d" />

--------------------------------------------------

### 1. Hub Public Subnet

### • Name: Hub_public_subnet

### • Subnet Type: Regional

### • CIDR Block: 10.0.0.0/25

### • Access Type: Public Subnet (Crucial: Do not miss this selection!)

### • Route Table: Select hub_publicsub_rt

### • Security List: Select hub_sl

<img width="1365" height="471" alt="image" src="https://github.com/user-attachments/assets/0a9e28f7-fbe5-4612-b3b1-fad7d4bede7f" />

<img width="1307" height="436" alt="image" src="https://github.com/user-attachments/assets/099236a1-10ad-47ba-ac09-de05758ba246" />

<img width="1363" height="511" alt="image" src="https://github.com/user-attachments/assets/2ee75db2-de8f-43b9-bd25-460cc3f5e4d8" />

-----------------------------------------------------------------------------------

### 2. Hub Private Subnet

### • Name: Hub_private_subnet

### • Subnet Type: Regional

### • CIDR Block: 10.0.0.128/25

### • Access Type: Private Subnet

### • Route Table:

### o If you do not have a NAT Gateway, use hub_publicsub_rt (for lab purposes only).

### o If you have a NAT Gateway, create a separate route table (hub_privatesub_rt) and route 0.0.0.0/0 to the NAT Gateway.

### • Security List: hub_sl

<img width="1365" height="513" alt="image" src="https://github.com/user-attachments/assets/0962cc66-efde-4f0a-ab04-07970f57d896" />

<img width="1359" height="431" alt="image" src="https://github.com/user-attachments/assets/b6669e19-0cf3-4a2d-9a70-fd8baff27739" />

<img width="1381" height="521" alt="image" src="https://github.com/user-attachments/assets/3bc1fcfe-0e9a-42e1-a589-3020e44701cf" />


Both Public and Private Subnets are ready.

<img width="1365" height="470" alt="image" src="https://github.com/user-attachments/assets/d9dd5fef-2852-4b7d-b0ea-826f5375c389" />


------------------------------------------------

# Associate Route Tables with Subnets

### Public Subnet

### 1. Open Hub_public_subnet.

### 2. Click Edit.

<img width="1365" height="463" alt="image" src="https://github.com/user-attachments/assets/57ac167b-933b-44b7-a149-850387dce9fe" />

### 3. Under Route Table, select hub_publicsub_rt.

### 4. Click Save Changes.

<img width="1097" height="510" alt="image" src="https://github.com/user-attachments/assets/0a317c08-98ae-4eaf-8a6f-3b5ebb954717" />


### Private Subnet

### 1. Open Hub_private_subnet.

### 2. Click Edit.

<img width="1365" height="482" alt="image" src="https://github.com/user-attachments/assets/4957a920-270d-482c-bbab-cb516e9902f1" />

### 3. Under Route Table, select:

### hub_publicsub_rt (if using only an Internet Gateway for the lab), or

### hub_privatesub_rt (if using a NAT Gateway).

### 4. Click Save Changes.

<img width="1095" height="524" alt="image" src="https://github.com/user-attachments/assets/70b60afc-a8c6-4986-b746-d1b107686ebe" />

----------------------------------------------

# Associate Security Lists with Subnets

### Public Subnet

### 1. Open Hub_public_subnet.

### 2. Go to Security > Click on Add Security List

### 3. Under Security Lists, select hub_sl.

### 4. Click Save Changes.

<img width="1146" height="483" alt="image" src="https://github.com/user-attachments/assets/375191e9-f12e-44c2-85fb-c7f141358533" />


### Private Subnet

### 1. Open Hub_private_subnet.

### 2. Go to Security > Click on Add Security List

### 3. Under Security Lists, select hub_sl.

### 4. Click Save Changes.

<img width="1133" height="480" alt="image" src="https://github.com/user-attachments/assets/86d805ed-381a-4b3a-8dbd-84f57f5c7cd5" />

---------------------------------------

# Verify the Configuration

### Public Subnet (Hub_public_subnet)

### • CIDR Block: 10.0.0.0/25

### • Route Table: hub_publicsub_rt

### • Security List: hub_sl

### • Access Type: Public

<img width="1134" height="522" alt="image" src="https://github.com/user-attachments/assets/4ed0a13d-f93d-4e96-8456-74d4bc423e25" />


### Private Subnet (Hub_private_subnet)

### • CIDR Block: 10.0.0.128/25

### • Route Table: hub_publicsub_rt (or hub_privatesub_rt)

### • Security List: hub_sl

### • Access Type: Private


<img width="1146" height="523" alt="image" src="https://github.com/user-attachments/assets/68b2ca37-9627-485d-9f88-cd89b2a50ade" />


***

# Create Instance using Hub_vcn

<img width="1360" height="562" alt="image" src="https://github.com/user-attachments/assets/a756778d-336d-4629-a58e-72b07ed16e65" />

<img width="1365" height="589" alt="image" src="https://github.com/user-attachments/assets/0ea39d5e-0813-4496-a5c8-4f865d641c06" />

<img width="1359" height="526" alt="image" src="https://github.com/user-attachments/assets/bae57329-1809-4918-ad78-cecc0ce7ca17" />


***

# Verify Instance Connectivity Using PuTTY

<img width="634" height="411" alt="image" src="https://github.com/user-attachments/assets/aa5207df-908c-4278-aadf-05401a1d4ff0" />


### Verify network connectivity using ping

<img width="673" height="418" alt="image" src="https://github.com/user-attachments/assets/fe81cafd-a0a3-48b3-82d3-0e0f7d0cb15b" />


