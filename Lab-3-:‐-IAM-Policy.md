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
1. Open ☰ (Burger Menu)
2. Go to Identity & Security → Policies
3. Select Compartment
4. Click Create Policy
5. Add:
* Name
* Description
* Policy statement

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