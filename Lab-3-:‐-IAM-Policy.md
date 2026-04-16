# **IAM Policy **

##     IAM stands for Identity and Access Management.

What is IAM Policy? (Simple Meaning)
IAM Policy = Permission Rule

👉 It defines:

* Who (user/group)
* can do what action
* on which resource
* in which location (compartment)

📌 In one line:

IAM Policy ensures the right people get the right access to the right resources.

***

# **Four Levels of IAM Policy (Very Important)**

1. Inspect (Lowest Access)
* Can only see basic info
* Example:
* List resources (names, IDs)
* ❌ Cannot open or use

 Like: Seeing a file name but not opening it

2. Read
* Can view full details
* Example:
* Check configurations
* View instance details
* ❌ Cannot change anything

👉 Like: Opening a file but not editing it

3. Use
* Can operate resources
* Example:
* Start/stop VM
* Connect to DB
* ❌ Cannot create/delete

👉 Like: Using an app but not installing/uninstalling 

4. Manage (Highest Access)
* Full control
* Example:
* Create, update, delete resources

👉 Like: Admin access 
***

# Policy Syntax (Most Asked in Interview)

👉 ## Standard format:
```
     Allow group <group-name> to <verb> <resource-type> in compartment <compartment-name>
```
#   How to Create IAM Policy (OCI Steps)
1. Open ☰ (Burger Menu)-->  Go to Identity & Security → Policies
   
<img width="1365" height="598" alt="1 click on burger menu " src="https://github.com/user-attachments/assets/1d3f7f91-39d5-4b93-976a-09dc50160054" />

<img width="1365" height="602" alt="2 click on indentity secutrity for create user" src="https://github.com/user-attachments/assets/79c5b9e1-6bac-4f11-9f2b-a00184265eb5" />

<img width="1365" height="448" alt="13 click on create policy " src="https://github.com/user-attachments/assets/c963cf0c-38c8-4809-bfbd-e2f4ee824e73" />

<img width="897" height="338" alt="image" src="https://github.com/user-attachments/assets/4d1aa7b4-f6c1-437b-a15e-eb419a682e7b" />


<img width="1365" height="602" alt="14 this how our policy looks" src="https://github.com/user-attachments/assets/f90a71c9-732c-4e86-95d7-9059a67fba61" />



***
# **Real-Time IAM Policy Examples (OCI)**
## Situation:

Company has 3 environments:

* Dev (Development)
* QA (Testing)
* Prod (Production)

**Requirement:**
* Dev team → full access in Dev only
* QA team → limited access in QA
* No one should touch Prod except Admin

Policies:

 Allow group DevTeam to manage all-resources in compartment Dev

 Allow group QATeam to use instance-family in compartment QA

 Allow group Admins to manage all-resources in compartment Prod

Explanation:

 Devs can do anything in Dev

 QA can only operate (not create/delete)

 Only Admin handles Production

***
What is Policy Limit in OCI?

👉 Simple Meaning:

* Each compartment can have maximum 500 policy statements

📌 Important:

* 1 line starting with “Allow” = 1 statement
* It doesn’t matter how many policy documents you create
👉 OCI counts total statements