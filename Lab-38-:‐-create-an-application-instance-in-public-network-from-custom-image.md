# Create an application instance in public network from custom image

## What is a Custom Image?

A Custom Image is a reusable copy of an existing OCI instance that contains:

* Operating System (OS)

* Installed Software

* Applications

* Configuration Files

* Packages

* System Settings



### In simple terms:

### A Custom Image is a template of a fully configured server that can be used to create new instances with the same configuration.

------------------------------------------------------

## Why Do We Create a Custom Image?

If we need to create multiple servers with the same setup, installing and configuring everything manually on each server would take a lot of time.

By creating a Custom Image, we can reuse the existing server configuration and quickly launch new instances.

Benefits

* Saves deployment time

* Ensures consistent configuration

* Reduces manual effort

* Minimizes human errors

* Enables faster server provisioning

-------------------------------------------------------------

## What Is a Custom Image Used For?

1. Application Deployment

When a server already has all required software and applications installed, a Custom Image can be used to create additional servers with the same setup.

Example:

Server-1

├── Apache
├── Java
├── Tomcat
└── Application

Create a Custom Image and launch:


Server-2

Server-3

Server-4

with the same configuration.


2. Backup and Recovery

A Custom Image can serve as a backup of a configured server. If the original server fails or is deleted, a new instance can be launched from the image.

3. Scaling

When application demand increases, additional instances can be created quickly from the Custom Image instead of configuring new servers from scratch.

4. Disaster Recovery

In the event of server failure, a replacement server can be deployed rapidly using the Custom Image.


## When Do We Use a Custom Image?

Scenario 1: Multiple Identical Servers Are Required

When several servers need the same operating system, software, and configuration.

Scenario 2: Software Is Already Installed

When the source server already contains:

Java

Apache

Tomcat

Python

Monitoring Tools

Business Applications

and we want the same setup on new servers.

Scenario 3: Training and Lab Environments

To quickly create multiple machines with identical configurations for training or testing purposes.

Scenario 4: Production Environments

To maintain standardization and consistency across production servers.

--------------------------------------------------------------------------------------

# Scenario

An existing OCI instance already has the required software installed and configured. The goal is to create a Custom Image from this server and then launch a new application instance using that Custom Image.


## Step 1: Verify required Softwares Installed on the Source Instance

                           yum list installed <software/service name>

<img width="728" height="313" alt="image" src="https://github.com/user-attachments/assets/56098f87-8ae3-41d1-a894-625e31687437" />


## Step 2: Create a Custom Image

### Navigate to:

### OCI Console → Compute → Instances → Select the Source Instance

### Click:

### Actions→ More Actions → Create Custom Image

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/33401164-9c27-4ad7-95f2-f5001b02a4f1" />


### Provide:

### Name: bastion_hardened_image_12062026

### Compartment: Select Required Compartment

### Click:

### Create Custom Image

<img width="1363" height="579" alt="image" src="https://github.com/user-attachments/assets/5f1b2e09-99eb-4a36-801c-1795b9928fad" />


### Monitor the image creation process:

### Compute

### → Custom Images

### Verify:

### State = Available

<img width="1365" height="527" alt="image" src="https://github.com/user-attachments/assets/622a4294-db77-480b-81d8-3c407961efca" />


### Step 3: Launch a New Instance from the Custom Image
### Navigate to:

### Compute → Instances → Create Instance

### Enter:

### Instance Name: new_server_withcustomimage

<img width="1365" height="346" alt="image" src="https://github.com/user-attachments/assets/ca3bbdef-91d8-4667-8465-57a124278214" />

### Under Image and Shape:

### Change Image

### → My Images

### → Select bastion_hardened_image_12062026

### Select the required shape as per requirement.

<img width="1365" height="575" alt="image" src="https://github.com/user-attachments/assets/d954bf9b-77e3-433a-bd80-8a9e7e932952" />
<img width="1365" height="602" alt="image" src="https://github.com/user-attachments/assets/f657f5eb-e295-4f49-9021-093854dcaeae" />

### Fill all the required details

### And Click Create

<img width="1365" height="599" alt="image" src="https://github.com/user-attachments/assets/9157bc4b-f206-42fc-b043-c1b7389fe7ff" />
<img width="1158" height="592" alt="image" src="https://github.com/user-attachments/assets/9da91c18-517b-42c3-8292-4ec446cd158a" />
<img width="1150" height="227" alt="image" src="https://github.com/user-attachments/assets/0ee89537-7c67-4bd8-8c17-eb7c734f9fbf" />


### Step 4: Connect to the New Instance
### Connect instance via putty

### And verify the security softwares

<img width="1365" height="222" alt="image" src="https://github.com/user-attachments/assets/5ce56d8d-198d-4f3f-9753-43f182e96540" />


### Validation

### Installed software verified on source server

### Custom Image created successfully

### Custom Image state is Available

### New instance launched from Custom Image

### Public IP assigned

### SSH access successful

### Software and configurations inherited from Custom Image

### Application accessible on the new instance

* Short Answer

### A Custom Image in OCI is a reusable template created from an existing configured instance. It contains the operating system, installed software, applications, and configuration settings. Custom Images are used to quickly deploy identical servers, maintain configuration consistency, reduce deployment time, support scaling, and simplify backup and disaster recovery processesv.
