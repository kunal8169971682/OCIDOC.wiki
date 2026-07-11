**# Create Compartment Using Modular Approach**

# Section A – Create the Terraform Compartment Template

## Step 1 – Create the Terraform Compartment Template Folder

Create a new folder named terraform_compartment_template. This folder contains the reusable Terraform configuration used to create OCI compartments.

<img width="342" height="191" alt="image" src="https://github.com/user-attachments/assets/1ac49aec-ae78-407d-8bcd-80688c5fbdc0" />


## Step 2 :– Create the provider.tf File

Create the provider.tf file inside the terraform_compartment_template folder.

Configure the OCI Terraform provider by specifying the required authentication details, such as the tenancy OCID, user OCID, API key fingerprint, private key path, and region.

<img width="1167" height="292" alt="image" src="https://github.com/user-attachments/assets/3f5e1a01-847f-4be1-b4bd-5905a85b4fe7" />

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

## Step 3 :- Create the privkey.pem File

Copy the OCI API private key privkey.pem into the terraform_compartment_template folder.

This private key is used by the OCI Terraform provider to authenticate and securely connect to Oracle Cloud Infrastructure.

<img width="1365" height="442" alt="image" src="https://github.com/user-attachments/assets/b91467c9-1033-4538-976a-a0a6f7fe9868" />


## Step 4 :– Create the variable.tf File

Create the variable.tf file inside the terraform_modular_compartment_template folder.

Define the input variables required to create the compartment. These variables will be referenced in the main.tf file, making the Terraform module reusable and configurable.

<img width="1168" height="363" alt="image" src="https://github.com/user-attachments/assets/a9b4d753-f055-4da4-b0d3-52b3df0bcc2e" />


```
variable "parent_compartment_ocid" {
  type        = string
  description = "The OCID of the parent compartment where the new compartment will be created."
}

variable "compartment_name" {
  type        = string
  description = "The name assigned to the compartment."
}

variable "compartment_description" {
  type        = string
  description = "The description of the compartment."
}

variable "enable_delete" {
  type        = bool
  description = "Specifies whether the compartment can be deleted."
}

```

## Step 5 :– Create the main.tf File

Create the main.tf file inside the terraform_modular_compartment_template folder.

Define the OCI Identity Compartment resource and reference the variables declared in the variable.tf file by using the var.<variable_name> syntax.

<img width="891" height="283" alt="image" src="https://github.com/user-attachments/assets/b8de87bc-8cd6-4fdd-947e-940fa5675546" />


***


# Section B :– Create the Regional_head Compartment

## Step 1 – Create the Compartment Folder

Create a new folder named compartment.

<img width="333" height="145" alt="image" src="https://github.com/user-attachments/assets/c7c038ad-138c-4d25-8c4f-e4d3c3721971" />


## Step 2 – Create the provider.tf File

Create the provider.tf file inside the compartment folder.

Configure the OCI Terraform provider by specifying the required authentication details to connect to Oracle Cloud Infrastructure.

<img width="1072" height="220" alt="image" src="https://github.com/user-attachments/assets/111d921a-c29c-4c68-9101-90b91532e28e" />


## Step 3 – Create the amazon.tf File

Create the amazon.tf file inside the compartment folder.

Use the module block to reference the reusable Terraform module located in the terraform_compartment_template folder and provide the required input values.

The module configuration includes:

• Module source path

• Parent Compartment OCID

• Compartment name

• Compartment description

• Enable delete option


```
module "parent_compartment" {

  source = "../terraform_modular_compartment_template"
  
  parent_compartment_ocid = "ocid1.compartment.oc1..aaaaaaaaapadkb2xqant34kjgzpwjk6a4u2b4by27hgmvnr662zcwetbmy7a"
 
 compartment_name = "regional_head"

 compartment_description = "This compartment is used for regional head application "

 enable_delete = true
}

```

<img width="1103" height="297" alt="image" src="https://github.com/user-attachments/assets/6b8b7fc1-ef52-4875-a37d-ee2e1c343e39" />


## Step 4 :– Initialize the Terraform Working Directory

In the OCI Code Editor, right-click the compartment folder and select Open in Integrated Terminal.

Run the following command:

```
terraform init

```

<img width="1079" height="283" alt="image" src="https://github.com/user-attachments/assets/3a81abe2-a76e-45c3-ad87-304d78c3cc45" />


## Step 5 :– Review the Execution Plan

```
terraform plan

```

<img width="1025" height="283" alt="image" src="https://github.com/user-attachments/assets/47ef6ce4-4ec0-402c-b647-66dc4cb195b2" />


## Step 6 :– Create the Amazon Compartment

```
terraform apply

```

And then Say "Yes"

<img width="1080" height="291" alt="image" src="https://github.com/user-attachments/assets/72d295ce-062c-4150-9268-5394c3cca26a" />

Terraform will create the regional_head compartment.

<img width="1146" height="364" alt="image" src="https://github.com/user-attachments/assets/69d0a922-1cc4-4201-b65a-78b5f261c2bc" />


## Step 8 – View the Terraform State

```
terraform state list

```

<img width="567" height="156" alt="image" src="https://github.com/user-attachments/assets/d691454c-8c7f-486d-8ba3-e6e7105da324" />


## Step 9 – Destroy the Amazon Compartment

```
terraform destroy -target=<resource_address>

```

terraform destroy -target=module.parent_compartment.oci_identity_compartment.compartment

```

When prompted, type:

                  Yes


<img width="1086" height="291" alt="image" src="https://github.com/user-attachments/assets/4d588701-899e-431c-a32a-305261ead28b" />


<img width="1142" height="245" alt="image" src="https://github.com/user-attachments/assets/a95def65-828a-433d-b94e-0f08e24e3b62" />
