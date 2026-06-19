# What is OCI Network Visualizer?

OCI Network Visualizer is a graphical tool within the OCI Console that automatically discovers and displays your network topology, helping you understand connectivity, routing, and relationships between OCI networking resources.


***
## Key Features

### 1. Regional Network Topology View

Provides a high-level diagram of all networking components in a region, including:

* VCNs
* DRGs
* Internet Gateways
* NAT Gateways
* Service Gateways

This helps quickly understand hybrid and hub-spoke architectures.

### 2. VCN Topology View  (Allows you to drill down into a specific VCN and see:)

* Public Subnets
* Private Subnets
* VLANs
* Route connectivity
* Gateway attachments

Useful when validating VCN design.

### 3. Subnet Topology View (Shows resources inside a subnet such as:)

* Compute Instances
* Load Balancers
* OKE Components
* File Storage resources

Helpful for application-level troubleshooting.

### Troubleshooting :- 

Example:

Application server cannot reach database.

Using Network Visualizer you can quickly check:

* Wrong subnet placement
* Missing gateway
* Missing DRG attachment
* Missing peering

Then use Network Path Analyzer for detailed packet path validation.

### One-Line Answer for Interview

**OCI Network Visualizer is a topology visualization tool that provides graphical views of VCNs, subnets, DRGs, gateways, VPNs, FastConnect, and routing relationships, helping architects and administrators understand, document, and troubleshoot OCI network configurations.**


***
## Steps to Access Network Visualizer

**Step 1- Navigate to Network Visualizer via Networking → Network Command Center → Network Visualizer**

<img width="1366" height="548" alt="image" src="https://github.com/user-attachments/assets/537da031-952e-461a-b8ab-83f72213a806" />


**Step 2- Choose the compartment where your resources are located, until unless it won't able to give a architecture pic.**

<img width="1365" height="599" alt="image" src="https://github.com/user-attachments/assets/b424153e-2fa1-443c-a412-a5e8af6e28c0" />

<img width="1365" height="599" alt="image" src="https://github.com/user-attachments/assets/aad5baf4-7435-4a36-b9f3-86db509fa431" />

<img width="1365" height="599" alt="image" src="https://github.com/user-attachments/assets/6823d5b6-7ae7-4654-8259-c74b721cfd4d" />

<img width="1365" height="525" alt="image" src="https://github.com/user-attachments/assets/0a1e785d-a973-4ac3-b2dc-2fd0b411deae" />

<img width="1344" height="524" alt="image" src="https://github.com/user-attachments/assets/fc3df70c-8841-4352-b2b6-c271a82adede" />

<img width="876" height="510" alt="image" src="https://github.com/user-attachments/assets/38c1ea45-3c82-4f63-99a4-2fce3b15a4a4" />

