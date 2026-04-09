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

     Allow group <group-name> to <verb> <resource-type> in compartment <compartment-name>