# What is Tag ?

* In Oracle Cloud Infrastructure (OCI), a Tag is a label or metadata that you attach to cloud resources to organize, track, automate, and manage them easily.

 Think of tags like name stickers placed on resources.

* Important Benefit: Cost Tracking

Companies often use tags to see:

Which department is spending money Which project uses the most resources

Types of Tags in OCI

OCI mainly has 2 types of Tags :- 

1. Defined Tag :- Predefined and controlled by admins

2. Free-form Tags :- Simple key-value tags without strict control


***

# How to create Tag

### Step 1:- Go to the Navigation menu >> Governance & Administration >> Tag Namespace

<img width="1385" height="569" alt="image" src="https://github.com/user-attachments/assets/98682956-33d2-45d9-bc46-1aafc1ace361" />

<img width="1324" height="511" alt="image" src="https://github.com/user-attachments/assets/e2634b31-492c-45b4-95e8-b4dc9ff6518e" />

<img width="1365" height="514" alt="image" src="https://github.com/user-attachments/assets/b2c5fee9-ec88-4e33-b754-03f3cd08d47c" />

### Step 2:- Click on Tag Namespace and select the compartment as Root compartment (We need to place the tag on the very top of every app and service for governance)

<img width="1365" height="447" alt="image" src="https://github.com/user-attachments/assets/1ee04da6-5767-4daa-8734-902bcae3c874" />


### Step 3:- Click on Create tag namespace and fill in the required details

<img width="1365" height="582" alt="image" src="https://github.com/user-attachments/assets/cff4db6c-170f-4bf6-a710-eda00c4018e6" />


### Step 4:- Hit create, and the tag namespace has been created

<img width="1365" height="536" alt="image" src="https://github.com/user-attachments/assets/5942c10c-9993-41d7-8075-eeb00abd6583" />


### Step 5:- Click on Flip_tags and enter the create tag key definition

<img width="1365" height="577" alt="image" src="https://github.com/user-attachments/assets/5b708cdf-e336-4175-acab-0cc351a97d50" />


### Step 6:- Enter tag key, description, enable cost-tracking and tag value type

<img width="1349" height="517" alt="image" src="https://github.com/user-attachments/assets/7bfbcded-176d-43f2-9b2a-9f7ee22c7744" />

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/d2ae5471-7a0f-46b8-b6db-d28c8fa8fead" />


### Step 7:- Create one more tag key

<img width="1365" height="575" alt="image" src="https://github.com/user-attachments/assets/7250cb86-8981-4bf9-a7fd-15ad4d3f7867" />

<img width="1354" height="581" alt="image" src="https://github.com/user-attachments/assets/3e6aa7b4-865d-4e09-adf4-ae5ab5749fcd" />

***

# How to apply tags

### Step 1:- Go to the instances and enter into the instance then look for tags

<img width="1365" height="578" alt="image" src="https://github.com/user-attachments/assets/9d24bac7-9c7a-475e-ab65-f36d9753db50" />

Step 2:- Click on tags and then click on add

<img width="1365" height="531" alt="image" src="https://github.com/user-attachments/assets/f8933af4-2902-4dff-99c7-3f1ec139a868" />

Step 3:- Select the namespace which you have created, tag key and value



Step 4:- Click on add tags



Now you can see that this instance has been tagged under the prod team and with the owner's name darsh. So in future, if we need cost tracking of services that are created under owner Darsh, we can filter out easily.


Step 5:- We can add these tags under any service, lets add it in block volume
