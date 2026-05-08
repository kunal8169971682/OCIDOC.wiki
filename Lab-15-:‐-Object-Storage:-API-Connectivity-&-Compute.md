# Steps to connect Object storage with compute
--------------------------------------------------

# Step 1 : Convert file in zip

## In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format

<img width="543" height="235" alt="1" src="https://github.com/user-attachments/assets/30c51d3f-53ee-415b-832f-a12c82c6ccf9" />

<img width="655" height="574" alt="2" src="https://github.com/user-attachments/assets/6dbd331f-7108-4df0-a8b3-91e1a0418d2b" />

        
                    tar -cvf scripts06052026.tar scripts

## "In the screen below, you will find four tar files, which serve as backups for the scripts."

<img width="728" height="639" alt="3" src="https://github.com/user-attachments/assets/cb4f4749-16b9-48b2-8152-4fbdcac5dab0" />


Run this command to send file to bucket

                       oci os object put -bn Test-bucket --file scripts06052026.tar

However, we can observe an error indicating that the OCI command is not found."

<img width="1041" height="103" alt="4" src="https://github.com/user-attachments/assets/0d6f5911-616a-4fd0-8771-03186b339e07" />


***

# Step 2 : Download OCI cli package

Run below command to download OCI cli package

a)install Python 3 if not already installed:

               sudo dnf install python3

write y to begin the installation

<img width="1365" height="739" alt="5" src="https://github.com/user-attachments/assets/773ef934-5e72-45cb-a47e-ef83aa82ed7c" />


<img width="1365" height="717" alt="6" src="https://github.com/user-attachments/assets/5ce292de-bd03-4ac8-8c50-fdd428a81559" />


b)Install pip (Python package installer):

               sudo dnf install python3-pip

write y to begin the installation

<img width="1365" height="616" alt="7" src="https://github.com/user-attachments/assets/a55054bd-66a7-43b2-b257-023eaca8d419" />


c)Install OCI CLI using pip:

                             python3 -m pip install oci-cli --upgrade

<img width="1365" height="723" alt="8" src="https://github.com/user-attachments/assets/fa13c0c4-ccc8-44d4-a283-e7acb9d47480" />

<img width="1365" height="721" alt="9" src="https://github.com/user-attachments/assets/f778f9bb-3bdd-4269-b1d4-ece2f677c701" />

The OCI cli package has been successfully downloaded.


d)Verify the installation:

                      oci --version

<img width="804" height="92" alt="10" src="https://github.com/user-attachments/assets/f9e95140-0c8f-4a9f-80c6-b9cd1727c876" />


Again Run below command to send file in bucket

                         oci os object put -bn Test-bucket --file scripts01012025.tar

<img width="728" height="84" alt="11" src="https://github.com/user-attachments/assets/9b980ee4-d97d-4432-b86a-2d16e1d984c7" />


Say no to creating through browser.

We will create through CLI.

* Always enter default location to save config file

* Enter user's OCID

<img width="1365" height="723" alt="11-1" src="https://github.com/user-attachments/assets/99d9575a-6c8c-4ad3-9721-1d830fbb5f9a" />

<img width="1365" height="420" alt="11-2" src="https://github.com/user-attachments/assets/736130a6-0932-4d9b-a3d3-a1b61b11df82" />

Enter tenancy's OCID

<img width="1365" height="718" alt="11-3" src="https://github.com/user-attachments/assets/caba7124-c5c6-4927-9282-749e47c2d8e1" />

<img width="1300" height="717" alt="11-4" src="https://github.com/user-attachments/assets/071f4bc3-25e3-44c8-a915-4ecf677d4ae0" />


Open .oci folder

view config file using cat command

Ensure that all the details are accurate and match what you initially entered while creating the configuration file.

<img width="1160" height="289" alt="12" src="https://github.com/user-attachments/assets/d1fa5947-95c4-41a6-a25b-d19c85373e88" />


Use the cat command to view the API public key and copy it into Notepad for later use.

<img width="667" height="195" alt="13" src="https://github.com/user-attachments/assets/4764d8fd-aa10-4a09-a527-1d5f7f62bb5f" />



***


## Step 3 : Setting Up API Key for OCI User

Navigate to the user section within the default domain under Identity & Security

<img width="1366" height="605" alt="14 once you get into click in defualt hyperlink " src="https://github.com/user-attachments/assets/392468a0-f2fb-4750-a414-08391241dd26" />

<img width="1370" height="604" alt="14-1" src="https://github.com/user-attachments/assets/b723c889-0865-4054-8d0c-66182f059c97" />


Open the user profile, scroll down, and click on Add API Keys under the API Keys section

<img width="1369" height="605" alt="14-2" src="https://github.com/user-attachments/assets/3794f0f6-92f1-4bc5-8522-973a45cb6c81" />


Paste the public key that we previously saved in Notepad, and click on Add

<img width="1365" height="604" alt="14-3" src="https://github.com/user-attachments/assets/fa77ddbb-6a1a-4974-8b6f-63d1b3be0832" />


The following screen will appear after adding the API key

You can now verify that all the details in the tab match the ones we entered while creating the configuration file


<img width="1365" height="602" alt="14-4" src="https://github.com/user-attachments/assets/2d75e0cb-eaab-4e27-93e6-f30e34a80b08" />


"The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket. Run below command to transfer file to bucket


                                oci os object put -bn Test-bucket --file scripts01012025.tar


<img width="728" height="157" alt="15" src="https://github.com/user-attachments/assets/e69b72c8-393d-4349-9d6e-56da855de0b4" />


As the user was an administrator, I had already created a policy to manage all resources in the tenancy.

However, if you encounter an error while uploading a file, it might be due to a lack of permissions. To address this, we created a policy that allows the user/group to manage objects in Compartment.


As we can see, file is transferred in bucket successfully.

<img width="1365" height="595" alt="16" src="https://github.com/user-attachments/assets/c27b7a61-e8ec-43e7-bb77-b217caafce19" />
