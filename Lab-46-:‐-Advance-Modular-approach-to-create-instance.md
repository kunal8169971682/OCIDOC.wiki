# Section A: Create Template Module

## Step 1 – Create the Terraform Template Folder

Create a new folder to store the Terraform configuration files. Inside the template folder, create the required Terraform files that will be used to provision the OCI Compute Instance.

<img width="307" height="213" alt="image" src="https://github.com/user-attachments/assets/ee9f931a-9d8c-45eb-bc63-3daaa99c0c15" />


## Step 2 – Create the provider.tf File

Configures the OCI Terraform provider by specifying the authentication details and region required to connect to Oracle Cloud Infrastructure.

<img width="1005" height="277" alt="image" src="https://github.com/user-attachments/assets/537c4046-62c7-42ee-8939-d5d103501a1b" />


## Step 3 – Add the privkey.pem File

<img width="1191" height="452" alt="image" src="https://github.com/user-attachments/assets/b4d2792e-a8f8-4b76-91f2-5d3c3d21c284" />

Stores the OCI API private key used by the Terraform provider for secure authentication with OCI.


## Step 4 – Create the variable.tf File

• These variables will be referenced in the main.tf file to make the configuration reusable and configurable.

<img width="918" height="316" alt="image" src="https://github.com/user-attachments/assets/718c760b-e284-4339-8fa5-8373e5774174" />


## Step 5 – Create the main.tf File and configure the Compute Instance Resource in main.tf

• Reference the variables declared in variable.tf by using the var.<variable_name> syntax.

• This allows the compute instance configuration to dynamically use the input values provided through variables.

<img width="1238" height="434" alt="image" src="https://github.com/user-attachments/assets/92ead3d3-9493-4ae6-99d7-25c0a8813458" />



***

# Section B:- Create Instance Code Folder

## Step 1 – Create the Dev Environment Folder

This folder contains the Terraform configuration for the Dev environment.

<img width="317" height="222" alt="image" src="https://github.com/user-attachments/assets/be03fc5a-b075-422c-b9a0-bf5179995dbc" />


## Step 2 – Create the provider.tf File

Create the provider.tf file inside the dev folder.

<img width="1010" height="215" alt="image" src="https://github.com/user-attachments/assets/03e74980-c517-4fca-8e71-892025d952ce" />


Step 3 – Create the instance.tf File

Create the instance.tf file inside the dev folder.

Use the module block to reference the reusable Terraform module located in the terraform_compute_template folder and provide the required input values for the Dev environment.

```
module "dev_instance" {
   
   source = "/home/kunalpawar/terraform_modular_compute_template" 
   for_each = var.inst_var
   env_display_name = var.env_display_name
   env_memory_in_gbs = var.env_memory_in_gbs
   env_ocpus = var.env_ocpus

}



```

<img width="866" height="232" alt="image" src="https://github.com/user-attachments/assets/46cbf6ae-f3d1-45d8-bad2-8d418da49a90" />


## Step 4 – Create the terraform.tfvars File

Create the terraform.tfvars file inside the dev folder.

The terraform.tfvars file is used to store values for Terraform input variables. Instead of hardcoding values inside the Terraform configuration files, you can define them in the terraform.tfvars file, making the code more reusable, organized, and easier to maintain.

<img width="311" height="286" alt="image" src="https://github.com/user-attachments/assets/4f3087f2-b3ad-4599-9c35-278397b2ed15" />

```
inst_var = {
        instance1 = {
            dev_display_name  = "adv_dev_instance"
            dev_memory_in_gbs = "12"
            dev_ocpus         = "1"
                    }

        instance2 = {
            dev_display_name  = "adv_dev2_instance"
            dev_memory_in_gbs = "24"
            dev_ocpus         = "2"
                    }
}

```

<img width="770" height="337" alt="image" src="https://github.com/user-attachments/assets/19eded23-d8d9-4ce8-822b-8a537d98ba0d" />

Why do we use terraform.tfvars? • Stores environment-specific values separately from the Terraform code.

• Avoids hardcoding configuration values.

• Makes the same Terraform module reusable across multiple environments such as Dev, Test, UAT, and Prod.

• Simplifies configuration management by allowing only the variable values to change without modifying the module code.

Specify the values required for the Dev environment, such as the instance name, shape, OCPUs, memory, subnet, compartment, image, and other environment-specific configuration values.


## Step 5 – Create the variables.tf File

Create the variables.tf file inside the dev folder.

Declare all the variables referenced in the terraform.tfvars file and use them to pass values to the reusable Terraform module.

```
variable "inst_var" {
        type = map(object({
            dev_display_name  = string
            dev_memory_in_gbs = string
            dev_ocpus         = string
   })
  )
}

```

<img width="734" height="296" alt="image" src="https://github.com/user-attachments/assets/461ad9a4-4a49-4ac4-931e-1a431a7a4e42" />


## Step 6 – Remove the provider.tf File from the Terraform compute Template Module

Before using the reusable Terraform module, remove the provider.tf file from the terraform_modular_compute_template folder.

<img width="1132" height="384" alt="image" src="https://github.com/user-attachments/assets/101711c4-fb0d-46fa-84a1-73ae7a803d9d" />

The OCI provider configuration should exist only in the root module (dev environment). Keeping a provider.tf file inside the reusable module terraform_compute_template causes Terraform to treat it as a legacy module, which prevents the use of features such as for_each, count, and depends_on.

This ensures that the reusable module remains compatible with the Advanced Modular Approach.

Note:

Keep the provider.tf file only inside the env folder. Remove it from the terraform_compute_template folder before running Terraform commands.


## Step 7 – Initialize the Terraform Working Directory

In the Code Editor, right-click the dev folder and select Open in Integrated Terminal.

<img width="945" height="266" alt="image" src="https://github.com/user-attachments/assets/291e6520-15e2-4765-a511-a5e24183ae09" />

## Step 8 – Review the Execution Plan

<img width="894" height="252" alt="image" src="https://github.com/user-attachments/assets/628773a3-7abb-48c1-95c0-181027bc242c" />
<img width="1056" height="268" alt="image" src="https://github.com/user-attachments/assets/3f28dec0-bf66-427c-8b15-914881be324b" />

## Step 9 – Provision the Compute Instance

Apply the Terraform configuration to create the OCI Compute Instance.

                   terraform apply

<img width="1030" height="287" alt="image" src="https://github.com/user-attachments/assets/34c7ca15-ab37-40c0-980f-2a4eb86d7b5d" />

## Step 10 – Verify the Compute Instance

Verify that the Compute Instance has been created successfully with the specified configuration, such as the display name, shape, OCPUs, memory, and compartment.


-------------This Lab is incomplete Last Stage while i was creating instances adv_dev_instance & adv_dev2_instance some issues came and because of that i keep this lab incomplete.  ----------------------------------------------------------

