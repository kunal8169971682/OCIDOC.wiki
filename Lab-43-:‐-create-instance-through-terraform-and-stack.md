# Create Instance through Terraform and Stack in OCI


***
## Introduction to Terraform

**Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp that is used to create, manage, and automate infrastructure through code. Instead of manually creating resources from the cloud console, Terraform allows users to define the required infrastructure in configuration files and deploy it in a consistent and repeatable way.**

**In Oracle Cloud Infrastructure (OCI), Terraform can be used to provision and manage resources such as compute instances, virtual cloud networks (VCNs), subnets, block volumes, load balancers, and many other OCI services. Terraform uses provider blocks to connect to OCI and resource blocks to define what infrastructure needs to be created.**

**Terraform follows a simple workflow:**

• Write the Terraform configuration

• Initialize the working directory using terraform init

• Review the execution plan using terraform plan

• Create or update resources using terraform apply

• Delete resources when no longer needed using terraform destroy

**Using Terraform provides several benefits such as:**

• Automation of infrastructure deployment

• Consistency and repeatability

• Version control for infrastructure

• Reduced manual effort

• Faster provisioning and easier management of cloud resources


***
### Create Instance through Terraform and Stack using CLI

------------------------------

### Step 1: Create the Compute Instance and Save it as a Stack

In the OCI Console, start creating a Compute Instance and complete all the required details. On the Review page, click Save as Stack instead of Create. This saves the instance configuration as a Resource Manager Stack that can be used with Terraform.

<img width="1365" height="588" alt="image" src="https://github.com/user-attachments/assets/9d9905ff-9fe3-4372-aea8-31d892714bf7" />


### Step 2: Create the Resource Manager Stack

**After clicking Save as Stack, the Create Stack page opens.**

**• In Stack information, verify the Stack Name, Compartment, and Terraform Version, then click Next.**


<img width="1365" height="512" alt="image" src="https://github.com/user-attachments/assets/63aedb3c-6170-45db-ab28-078030589a09" />
<img width="1365" height="601" alt="image" src="https://github.com/user-attachments/assets/c888189a-aaee-4501-9c65-6042249acf27" />


**• In Configure variables, review the variables and keep the default values if no changes are required, then click Next.**

<img width="1365" height="586" alt="image" src="https://github.com/user-attachments/assets/1639f0dc-4694-417d-94ad-e585c293cecf" />


**• In the Review page, verify the stack details. If you want OCI to create the resources immediately, select Run apply.**

**• Click Create.**

<img width="1365" height="585" alt="image" src="https://github.com/user-attachments/assets/186471e3-b650-4c66-a86a-8fb33f121986" />


### Step 3: Download the Terraform Configuration

**After the stack is created, open the Stack details page and click Download next to Terraform configuration to download the Terraform files to our local machine.**

<img width="1370" height="487" alt="image" src="https://github.com/user-attachments/assets/5e19480f-62e9-47ac-89e8-f4d652e6deb2" />


### Step 4: Open the Code Editor

**Open your preferred code editor, such as VS Code, IntelliJ, or any editor where you want to work with the Terraform files. Here we use Oracle Code Editor.**

<img width="1365" height="514" alt="image" src="https://github.com/user-attachments/assets/6a87acd5-2a48-48f4-a5e6-bbd2e2b3be90" />

### Step 5: Create the Terraform Script File

**Create a new file for the Terraform script. Then open the Terraform configuration file downloaded from the stack, copy its code, paste it into the new file, and save it.**

**Example file name: main.tf**

<img width="1365" height="604" alt="image" src="https://github.com/user-attachments/assets/1bfb1963-9d67-46bf-8fc3-dbb5fe651246" />
<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/7dda3942-a448-4a48-a7da-652a5c378225" />
<img width="1362" height="573" alt="image" src="https://github.com/user-attachments/assets/e709e72d-48c0-4000-a1c2-c682c26ac0c1" />
<img width="772" height="114" alt="image" src="https://github.com/user-attachments/assets/03604ddc-b91b-48f3-9689-a66fd9ed0aa6" />
<img width="751" height="84" alt="image" src="https://github.com/user-attachments/assets/1dd23ebe-acc9-4178-a0c0-e800bed17b7e" />
<img width="1365" height="599" alt="image" src="https://github.com/user-attachments/assets/5856df02-2304-43dc-825d-76d3c79a3bc1" />
<img width="1365" height="579" alt="image" src="https://github.com/user-attachments/assets/5cdbaee5-9c70-4ea4-8ee1-f1decada0a37" />
<img width="1365" height="580" alt="image" src="https://github.com/user-attachments/assets/01b15104-cead-4264-ac23-cd6fcda268b7" />

<img width="1365" height="582" alt="image" src="https://github.com/user-attachments/assets/518620fc-b940-40f2-b175-8827471cd38f" />


### Step 6: Generate and Configure the OCI API Signing Key


