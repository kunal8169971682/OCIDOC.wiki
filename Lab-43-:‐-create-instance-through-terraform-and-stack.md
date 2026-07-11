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

**Note :- Plz do not click  "Run Apply"  check button.**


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

**Open the OCI Console, click the Profile icon, and go to User settings. Under Resources, open Tokens and Keys and click Add API Key.**

<img width="1365" height="284" alt="image" src="https://github.com/user-attachments/assets/ff38187c-4037-41bf-8d40-d29a478739ff" />
<img width="1365" height="506" alt="image" src="https://github.com/user-attachments/assets/ec6d0bcd-52aa-4cc2-8a96-b814b7f91ed8" />


**Choose Generate API Key Pair if you want OCI to create the key pair automatically, or choose Paste public keys if you already have a public key. Download the generated private key and public key, or save the private key securely if it is already available.**

<img width="1365" height="571" alt="image" src="https://github.com/user-attachments/assets/893eedd7-5214-4ed6-a294-53853a491bbb" />
<img width="1365" height="571" alt="image" src="https://github.com/user-attachments/assets/fd5594ee-b3d3-4a99-b10c-d536b18bcb1f" />

**After the key is generated, click Add to upload the public key to OCI. The configuration preview displays details such as user OCID, tenancy OCID, fingerprint, and region, which can be used in the Terraform provider block.**

<img width="1365" height="577" alt="image" src="https://github.com/user-attachments/assets/21e3b638-088c-403e-894e-3a7ee8bbc4a4" />


### Step 7: Create the Private Key File

**Create a file for the private key, paste or upload the private key content into that file, and save it in the required location. This file will be referenced in the OCI Terraform provider configuration.**

**Example path: ~/.oci/oci_api_key.pem**

<img width="1365" height="572" alt="image" src="https://github.com/user-attachments/assets/dc333353-97af-4397-a91f-1d3dbe27ec3d" />

<img width="1365" height="577" alt="image" src="https://github.com/user-attachments/assets/35d4bd3b-2f15-4e35-b1d9-a562bba39a19" />


### Step 8: Configure the OCI Provider Block

**In the Terraform script, update the provider "oci" block with the required OCI authentication details such as:**

**• auth**

**• tenancy_ocid**

**• user_ocid**

**• fingerprint**

**• private_key_path**

**• region**


<img width="1071" height="332" alt="image" src="https://github.com/user-attachments/assets/9fb5eb19-4911-4973-b599-a38c666e79da" />
<img width="1365" height="603" alt="image" src="https://github.com/user-attachments/assets/a5a25875-c56e-44a8-9909-41c7499ab102" />

### Step 9: Open the Terminal

Open the terminal and navigate to the folder where the Terraform files are saved.

Example:

                                  cd <terraform-folder-path>


### Step 10: Initialize Terraform

**Run the following command to initialize Terraform in the working directory:**

                    terraform init

<img width="1362" height="577" alt="image" src="https://github.com/user-attachments/assets/784e0586-4d2c-4ab4-8585-6d12d2502469" />

****This command downloads the required Terraform provider plugins and prepares the working directory.****


### Step 11: Review the Execution Plan

**Run the following command to review the execution plan and verify the resources Terraform will create:**

                       terraform plan

<img width="1365" height="552" alt="image" src="https://github.com/user-attachments/assets/402cf0d3-3538-4af9-9789-9cb328610628" />
<img width="1365" height="581" alt="image" src="https://github.com/user-attachments/assets/6a84ae5b-64ba-4eab-96bd-a1228db0768e" />

**This step helps confirm that the configuration is correct before creating the resources.**


### Step 12: Apply the Terraform Configuration

**Run the following command to create the resources in OCI:**

         terraform apply

**When prompted for confirmation, type yes and press Enter.**

<img width="1364" height="561" alt="image" src="https://github.com/user-attachments/assets/79742c8a-2ea1-48e2-a925-82062f65855c" />
<img width="1365" height="562" alt="image" src="https://github.com/user-attachments/assets/c7c5568e-8d58-4411-9baf-ada53db0c8df" />


### Step 13: Verify the Compute Instance

**After the terraform apply command completes successfully, go to the OCI Console and verify that the compute instance has been created successfully.**

<img width="1136" height="294" alt="image" src="https://github.com/user-attachments/assets/06c4c70d-8b9e-4b1f-8cd7-e1cb9d413f9c" />


### Step 14: Destroy the Terraform Resources

If you want to delete the resources created by Terraform, run the following command:

                          terraform destroy

**Review the resources listed for deletion. When prompted for confirmation, type yes and press Enter.**

<img width="1365" height="500" alt="image" src="https://github.com/user-attachments/assets/53af180f-d48b-4ff0-a517-2e2942615779" />


### Step 15: Verify Resource Deletion

**After the terraform destroy command completes successfully, verify in the OCI Console that the compute instance and any related resources created by Terraform have been deleted.**

<img width="1147" height="293" alt="image" src="https://github.com/user-attachments/assets/e9b7ebcb-8529-44a5-bade-810d7ccfa965" />


-------------------------------------------------------------

Additional Notes
• Make sure the Terraform file, private key file, and provider configuration are all correct before running terraform init, plan, or apply.

• The region in the provider block should match the OCI region where you want to create the resources.

• If we are running Terraform from our local machine, the recommended authentication method is APIKey.

• Keep the private key file secure and do not share it with others.

Common auth methods in the OCI Terraform provider
1. APIKey

When to use:

Use this method when running Terraform from our local machine, laptop, VS Code, or any external system outside OCI.

How it works:

You generate an OCI API signing key for your user, upload the public key to OCI, and then provide details such as tenancy OCID, user OCID, fingerprint, private key path, and region in the provider block.

2. InstancePrincipal

When to use:

Use this when Terraform is running from an OCI Compute instance and you want that instance to access OCI resources without storing API keys.

How it works:

You create a dynamic group for the instance and add the required IAM policies. Then Terraform authenticates using the instance identity itself.

3. SecurityToken

When to use:

Use this when you want temporary, session-based authentication instead of a permanent API key.

How it works:

A temporary security token is generated (usually through OCI CLI/session authentication), and Terraform uses that token to access OCI resources.

4. ResourcePrincipal

When to use:

Use this when Terraform or automation is running inside an OCI service that needs to access other OCI resources.

How it works:

The OCI service/resource uses its own identity to authenticate, and access is controlled through IAM policies.

5. OKEWorkloadIdentity

When to use:

Use this when your workload is running inside an OKE (Oracle Kubernetes Engine) cluster and needs access to OCI resources.

How it works:

The Kubernetes workload uses OKE workload identity instead of API keys, and OCI permissions are granted through the required policies.



***

# Method 2: Create Instance through Terraform and Stack using GUI in OCI

### Step 1: Save the Instance Configuration as a Stack

**In the OCI Console, start creating a Compute Instance and complete all the required details. On the Review page, click Save as Stack instead of Create. This saves the instance configuration as a Resource Manager Stack that can be managed through Terraform in OCI.**

<img width="1365" height="543" alt="image" src="https://github.com/user-attachments/assets/9cfa1118-2808-42f9-aa61-f42bf808156c" />


### Step 2: Verify the Created Stack in Resource Manager

**After clicking Save as Stack, the stack is created successfully in Resource Manager. Open Developer Services → Resource Manager → Stacks and verify that the newly created stack is listed with the status Active.**

<img width="1365" height="505" alt="image" src="https://github.com/user-attachments/assets/1ba4ffb9-d949-4cc7-aa87-8c68cb8bbb75" />


### Step 3: Open the Stack and Run a Plan Job

**Open the created stack in Resource Manager and run a Plan job. The Plan job reviews the Terraform configuration and shows the resources that will be created by the stack without actually provisioning them.**

<img width="1365" height="550" alt="image" src="https://github.com/user-attachments/assets/ef01a893-ab1a-42fe-a569-6d1399ee0c09" />
<img width="1374" height="593" alt="image" src="https://github.com/user-attachments/assets/e56ad257-deb1-4358-b6cb-16a868f42bc0" />


### Step 4: Review the Plan Job Output

**After the Plan job completes successfully, open the Jobs section of the stack and review the plan output. Verify the resources that Terraform is going to create and confirm that the configuration is correct before proceeding with the apply operation.**

<img width="1365" height="534" alt="image" src="https://github.com/user-attachments/assets/fac602c5-a454-4275-b51d-23e6dc43c1ae" />
<img width="1128" height="396" alt="image" src="https://github.com/user-attachments/assets/d2322928-1ecc-4ca3-9164-57743e6d30fd" />

### Step 5: Run the Apply Job

**After reviewing the Plan job output, click Apply in the stack to create the resources defined in the Terraform configuration.**

<img width="1365" height="518" alt="image" src="https://github.com/user-attachments/assets/10ac4ac7-c7d8-4f10-94e8-90f9b9420765" />
<img width="1365" height="600" alt="image" src="https://github.com/user-attachments/assets/e6a90eab-e7cc-4670-b09c-9e9147460812" />

**Apply job plan resolution:**

**This option defines how the apply job uses the existing Terraform plan before creating resources. When it is set to Automatically approved, the apply job proceeds directly without waiting for manual approval.**

### Step 6: Review the Apply Job Output

**After the Apply job completes successfully, open the Jobs section of the stack and verify that the apply job status is Succeeded.**

<img width="1365" height="569" alt="image" src="https://github.com/user-attachments/assets/d4804417-5ba7-4feb-9dd4-7b052466d46b" />

### Step 7: Verify the Created Compute Instance

**After the apply job is completed successfully, go to the OCI Console and verify that the compute instance has been created successfully.**

<img width="1365" height="355" alt="image" src="https://github.com/user-attachments/assets/d5137f1a-030f-4535-91ba-38c7096708e9" />


### Step 8: Run the Destroy Job

**If you want to remove the resources created by the stack, open the stack in Resource Manager and run a Destroy job.**

**A Plan job is not mandatory before Destroy. You can directly run the Destroy job from the stack. Running a plan before destroy is optional and is useful only if you want to review which resources will be deleted before starting the destroy operation.**

<img width="1365" height="517" alt="image" src="https://github.com/user-attachments/assets/df38c197-abdc-48a7-9880-7f2e2f4a16a2" />

<img width="1365" height="569" alt="image" src="https://github.com/user-attachments/assets/f8c55f94-9b87-49ac-a54d-698fdebca5b2" />


### Step 9: Review the Destroy Job Output

**After the Destroy job completes successfully, open the Jobs section of the stack and verify that the destroy job status is Succeeded.**

<img width="1365" height="562" alt="image" src="https://github.com/user-attachments/assets/55d087c2-37c7-4a04-b0cc-7f99a8925342" />


**After the destroy job completes successfully, go to the OCI Console and verify that the compute instance and any related resources created by the stack have been deleted successfully.**

<img width="1365" height="357" alt="image" src="https://github.com/user-attachments/assets/1402c5fa-95c5-4c5c-b6bf-590a1172f49e" />
