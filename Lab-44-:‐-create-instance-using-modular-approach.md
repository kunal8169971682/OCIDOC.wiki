**# Create Instance Using Modular Approach**

**## Section A : Create Template Module**

### Step 1 :- Create the Terraform Template Folder

Create a new folder to store the Terraform configuration files. Inside the template folder, create the required Terraform files that will be used to provision the OCI Compute Instance.

<img width="401" height="187" alt="image" src="https://github.com/user-attachments/assets/8c91ea40-c3dd-4b27-a87e-5662b6ebf958" />


### Step 2 :- Create the main.tf File

Contains the main Terraform configuration used to define OCI resources, such as the Compute Instance and its associated settings.

<img width="409" height="187" alt="image" src="https://github.com/user-attachments/assets/2ac7cf96-9388-4795-8343-39590baa6770" />


### Step 3:- Create the provider.tf File

Configures the OCI Terraform provider by specifying the authentication details and region required to connect to Oracle Cloud Infrastructure.

• Tenancy OCID

• User OCID

• Fingerprint

• Private Key Path

• Region

```
provider "oci" {
  
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaamfnmv4ola7zjuktdzg6xk3v4jc7aig4qq2t6pzjcrhzlyikiamra"
  user_ocid        = "ocid1.user.oc1..aaaaaaaahv64rrd7i5dvtsns3czfkwungzhg6fzhvgngubmka7daagixr33q"
  fingerprint      = "ec:cb:23:58:09:d0:4a:a0:74:51:21:d8:12:22:5a:52"
  private_key_path = "~/terraform_modular_compartment_template/privkey.pem"
  region           = "eu-frankfurt-1"
  
}

```

<img width="406" height="193" alt="image" src="https://github.com/user-attachments/assets/0b335c23-4da4-41e5-84f5-a82ff9b970ca" />

<img width="741" height="189" alt="image" src="https://github.com/user-attachments/assets/5d36b9ba-9dd1-42f1-81c7-708d9c631649" />


### Step 4 :- Add the privkey.pem File

Stores the OCI API private key used by the Terraform provider for secure authentication with OCI.

<img width="406" height="237" alt="image" src="https://github.com/user-attachments/assets/60fa8ec8-d416-48b3-b483-62462aab85d4" />

<img width="642" height="370" alt="image" src="https://github.com/user-attachments/assets/151f1974-bfcc-4f8d-9ea5-6220e4aad791" />


### Step 5:- Create the variable.tf File

Declares the input variables used throughout the Terraform configuration, making the code reusable and configurable.

• Define all required input variables, their data types, and descriptions.

• These variables will be referenced in the main.tf file to make the configuration reusable and configurable.

```
variable "env_display_name" {
    type = string
    description = "The display name assigned to the compute instance."
}

variable "env_memory_in_gbs" {
    type = string
    description = "The amount of memory (in GB) allocated to the compute instance."
}

variable "env_ocpus" {
    type = string
    description = "The number of OCPUs allocated to the compute instance."
}

```

<img width="399" height="220" alt="image" src="https://github.com/user-attachments/assets/e801f84c-b4be-43ca-95f3-47f56ab21d95" />

<img width="592" height="283" alt="image" src="https://github.com/user-attachments/assets/391c73ea-c909-4a64-9db4-603163ba60ec" />


### Step 6 :- Configure the Compute Instance Resource in main.tf

• Define the oci_core_instance resource.

• Reference the variables declared in variable.tf by using the var.<variable_name> syntax.

• This allows the compute instance configuration to dynamically use the input values provided through variables.

<img width="722" height="381" alt="image" src="https://github.com/user-attachments/assets/d862f021-b4a7-404b-82d0-90c181c85c0d" />

<img width="727" height="270" alt="image" src="https://github.com/user-attachments/assets/4243bb44-0ea8-4632-8bc7-bafe8d086e85" />


***


**## Section A: Create Development Environment**

### Step 1 :– Create the Development Environment Folder

Create a new folder named dev. This folder contains the Terraform configuration for the Development environment.

<img width="406" height="194" alt="image" src="https://github.com/user-attachments/assets/abff2b56-0bb7-4060-a737-3a4a5dad4abc" />


### Step 2 :– Create the provider.tf File

Create the provider.tf file inside the dev folder.

Configure the OCI Terraform provider by specifying the required authentication details to connect to Oracle Cloud Infrastructure.

<img width="401" height="140" alt="image" src="https://github.com/user-attachments/assets/693ed493-804e-415c-9440-6fbd772fa3ba" />

<img width="705" height="207" alt="image" src="https://github.com/user-attachments/assets/95769365-14c8-456b-9492-4b58fd7a1d23" />


### Step 3 :– Create the instance.tf File

Create the instance.tf file inside the dev folder.

Use the module block to reference the reusable Terraform module located in the terraform_compute_template folder and provide the required input values for the Development environment.

<img width="413" height="174" alt="image" src="https://github.com/user-attachments/assets/e85264a1-2b0d-4500-b7ef-794aea8c9409" />

The module configuration includes:

• Module source path

• Display name

• OCPUs

• Memory

• Other environment-specific input values (if required)

<img width="438" height="152" alt="image" src="https://github.com/user-attachments/assets/92c55bfd-7faf-4530-8871-7e04de719c39" />


### Step 4 – Initialize the Terraform Working Directory

In the Code Editor, right-click the dev folder and select Open in Integrated Terminal.

Once the terminal opens, verify that the current working directory is the dev folder, then run the following command to initialize the Terraform working directory.

```
terraform init

```

<img width="902" height="295" alt="image" src="https://github.com/user-attachments/assets/f2bcb768-9bb8-4229-abc9-00719eba1ba2" />


### Step 5 :– Review the Execution Plan

Generate and review the execution plan before creating the Compute Instance.

```
terraform plan

```

This command displays the resources that Terraform will create without making any changes.

<img width="939" height="289" alt="image" src="https://github.com/user-attachments/assets/107b8c04-e446-4652-b17d-667a7e136b00" />


### Step 6 – Provision the Compute Instance

Apply the Terraform configuration to create the OCI Compute Instance
```
terraform apply

```

When prompted, type:
```
yes

```

<img width="961" height="283" alt="image" src="https://github.com/user-attachments/assets/280aae91-ad4a-4918-b84b-081ed865f7fa" />


### Step 7 – Verify the Compute Instance through frontend

<img width="1091" height="107" alt="image" src="https://github.com/user-attachments/assets/1aed4efa-523b-4f47-b736-4f216e6d143a" />


### Step 8 – View the Terraform State

To view the resources currently managed by Terraform, run the following command:

```
terraform state list

```

<img width="569" height="103" alt="image" src="https://github.com/user-attachments/assets/d24991c3-e815-450c-9006-b05ff391d692" />


### Step 9 – Destroy the Compute Instance

To destroy only the Compute Instance without affecting other Terraform-managed resources, run the following command:
```
terraform destroy -target=<resource_address>

```

```
terraform destroy -target=module.dev_instance.oci_core_instance.generated_oci_core_instance

```

When prompted, type: yes

This command destroys only the specified Compute Instance resource managed by the dev_instance module.

<img width="939" height="261" alt="image" src="https://github.com/user-attachments/assets/d4585398-7409-48ae-ba3f-37e026f821be" />

<img width="936" height="290" alt="image" src="https://github.com/user-attachments/assets/2008a3d6-5108-4fd9-824e-e56aaeb64604" />


### Step 10 – Verify the Resource Deletion

After the terraform destroy command completes successfully, sign in to the OCI Console and navigate to Compute → Instances.

Verify that the Compute Instance has been successfully deleted and is no longer listed in the selected compartment.

<img width="1121" height="114" alt="image" src="https://github.com/user-attachments/assets/60ba1061-2fec-40df-b991-d1aef654f8bf" />


***

**Creating Compute Instances for Multiple Environments**

The same Terraform deployment process used for the Development (Dev) environment can also be applied to the Test, UAT, and Production (Prod) environments.

The reusable Terraform module (terraform_compute_template) remains the same across all environments. No changes are required to the module itself. To provision compute instances for a different environment, simply update the environment-specific input variables (such as display name, OCPU, memory, subnet, and other configuration values) before executing the Terraform commands.

This approach promotes code reusability, consistency, and simplified infrastructure management across all environments.


```
module "dev_instance" {
   source = "../terraform_modular_compartment_template" 
   env_display_name = "dev_instance"
   env_memory_in_gbs = "12"
   env_ocpus = "1"
}

module "test_instance" {
   source = "../terraform_modular_compartment_template" 
   env_display_name = "test_instance"
   env_memory_in_gbs = "12"
   env_ocpus = "1"
}

module "uat_instance" {
   source = "../terraform_modular_compartment_template" 
   env_display_name = "uat_instance"
   env_memory_in_gbs = "12"
   env_ocpus = "1"
}

module "prod_instance" {
   source = "../terraform_modular_compartment_template" 
   env_display_name = "prod_instance"
   env_memory_in_gbs = "12"
   env_ocpus = "1"
}

```

<img width="793" height="431" alt="image" src="https://github.com/user-attachments/assets/6ed11db5-503e-4cff-9e6e-b1c34b71fdec" />

<img width="563" height="310" alt="image" src="https://github.com/user-attachments/assets/abcbd8c6-1091-4e8a-98aa-b3d8b7c593a3" />

<img width="926" height="311" alt="image" src="https://github.com/user-attachments/assets/acea2cef-c56e-4595-ad0b-72f0d7d8edb2" />

<img width="1158" height="192" alt="image" src="https://github.com/user-attachments/assets/2f7b31c1-0db5-4bc7-8015-5a4b94418b4a" />

<img width="971" height="308" alt="image" src="https://github.com/user-attachments/assets/49871e92-8f99-4bb3-ac69-37c704edcece" />

<img width="1134" height="146" alt="image" src="https://github.com/user-attachments/assets/0f5f3724-60db-4b77-9595-205bb5beadfc" />

<img width="882" height="155" alt="image" src="https://github.com/user-attachments/assets/6e8c8275-7b45-4724-8e76-128e8166add8" />

<img width="625" height="29" alt="image" src="https://github.com/user-attachments/assets/e98f2b7c-bd4e-4fc0-a089-70b64fdcde5d" />
<img width="621" height="33" alt="image" src="https://github.com/user-attachments/assets/7dd39ada-0034-4874-83a5-899e039be5e2" />
<img width="608" height="29" alt="image" src="https://github.com/user-attachments/assets/5c785901-23f4-4060-a223-a0922483a867" />

<img width="1124" height="148" alt="image" src="https://github.com/user-attachments/assets/e4d10f43-3b12-4ad8-9410-de7c21551947" />







