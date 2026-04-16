# 1. What is a Compartment?
👉 Compartment = Logical container (folder) for resources

* Used to organize cloud resources
* Used to control access using IAM policies

📌 Simple line:

Compartment is a logical boundary to organize and secure resources in OCI.
----------------------------------------------
# 2. Why Compartments Are Important?

* 🔐 Security isolation
* 📂 Resource organization
* 🎯 Easy policy management
* 💰 Cost tracking 

***
## 🔑 Core Concept

👉 Policies are applied on compartments

User → Group → Policy → Compartment → Resource
-------------------------------------
# 3. Real-Time Examples (Very Important) 
**🏢 Scenario 1: Environment-Based (Most Common)**
Structure:
* Dev
* QA
* Prod

✅ Policies:
* Allow group DevTeam to manage all-resources in compartment Dev
* Allow group QATeam to use all-resources in compartment QA
* Allow group Admins to manage all-resources in compartment Prod

👉 Meaning:

* Dev → full control
* QA → limited
* Prod → restricted

## 🏢 Scenario 2: Department-Based

Structure:
* Network
* Database
* Security

✅ Policies:
* Allow group NetworkTeam to manage virtual-network-family in compartment Network
* Allow group DBTeam to manage database-family in compartment Data

👉 Used in:

* Large companies with specialized teams
------------------------------------------------
# 4. Hybrid Structure (Real Industry Standard ⭐)
```
Tenancy
 ├── Dev
 │    ├── Network
 │    ├── Compute
 │    └── Database
 ├── QA
 ├── Prod
 └── Security

```

* 👉 This is what real companies use
--------------------------------------
#  5. Common Mistakes 

## ❌ Mistake 1: Single Compartment

👉 Problem:

* 500 policy limit hit
* Hard to manage

## ❌ Mistake 2: Too Many Compartments

👉 Problem:

* Confusion
* Hard navigation
--------------------------------
# 6. Real-Time Redesign (Very Important)
**🚨 Problem:**
* Everything in one compartment
* 500+ policies
* Complex conditions

**🔍 Before (Bad Design):**
* Allow group DevTeam to manage instances where name='dev-*'
* Allow group QATeam to use instances where name='qa-*'

👉 Too many conditions ❌

**✅ After (Optimized Design):**

Step 1: Create compartments
* Dev
* QA
* Prod

Step 2: Move resources
* Dev resources → Dev
* QA resources → QA

Step 3: Simplify policies
* Allow group DevTeam to manage instance-family in compartment Dev
* Allow group QATeam to use instance-family in compartment QA

👉 Result:

* No conditions
* Fewer policies
* Easy management

**🔥 Real Company Case**

🚨 Before:
* 1 compartment
* 600 policies

🔄 After:
* 5 compartments
* 120 policies

🎯 Result:
* Clean IAM
* Better security
* No policy limit issue 

***
# 7. Step-by-Step: How to Create Compartment (OCI) 

## Steps:-
* 👉 Click ☰ (Burger Menu)
     
<img width="1365" height="600" alt="1" src="https://github.com/user-attachments/assets/9bd80394-a350-465b-8695-2fdc321ff2bf" />


* 👉 Inside identity and security check compartment
<img width="1365" height="600" alt="3 inside identity and security check compartment" src="https://github.com/user-attachments/assets/555f69db-cc8a-4a13-a9e6-adac65a3bf18" />

* 👉  Click on Create Compartment
<img width="1365" height="602" alt="4 click on create compartment" src="https://github.com/user-attachments/assets/63a119e3-97c2-4d52-b8ef-8aa8d4493fc9" />

* 👉  Scrol down and view create compartment
<img width="1365" height="543" alt="5 scrool down and view create compartment" src="https://github.com/user-attachments/assets/e3c27c96-0024-4f80-b11d-acb86915c7f5" />

* 👉  Under childern compartment you will see create compartment click on that
             
<img width="1365" height="601" alt="5 1 under childern you will see create compartment click on that" src="https://github.com/user-attachments/assets/1a33d5ed-9f4d-466e-a0c8-e3296cca7db6" />


* 👉 We have create compartment by giving details and then right hand side way to down see button create compartment click on that
<img width="1365" height="598" alt="6 1" src="https://github.com/user-attachments/assets/f4085269-8ea6-4b7f-ab7c-d625b2e5df63" />

* 👉  After that refresh the page and you will see compartment
<img width="1364" height="600" alt="7 after that refersh the page and you will see compartemnt" src="https://github.com/user-attachments/assets/7f348620-46c7-4989-9625-cacfe18a941b" />

* 👉 
<img width="1365" height="595" alt="8 " src="https://github.com/user-attachments/assets/61edd1d6-3a89-42b7-b74e-0edc62352894" />

* 👉  Scroll down and see create compartment under this click on that
<img width="1365" height="601" alt="8 1 scroll down and see create compartment under this click on that" src="https://github.com/user-attachments/assets/d6a98c24-7dc0-4252-bb29-ef9aac7cc677" />

* 👉  Creating child compart under Netflix
<img width="1365" height="602" alt="9 creating child compart under netflix " src="https://github.com/user-attachments/assets/7615a117-5d6b-4edb-837f-eb1981b6018d" />
 
* 👉 View first child compartment under Netlfix compartment
<img width="1363" height="599" alt="10 view first child compartment under netlfix compat" src="https://github.com/user-attachments/assets/4cb7bb96-7e48-4bdc-b8d3-c23131ff0c2f" />

* 👉 View second child compartment under Netflix
<img width="1362" height="603" alt="11 view second child compart under netflix" src="https://github.com/user-attachments/assets/b8d46923-4c6a-4dfe-83d6-bc69cd74c83e" />

* 👉 
<img width="1364" height="597" alt="12 view the 11 one " src="https://github.com/user-attachments/assets/5f1e2d6d-fa9a-4574-a02e-b3a18f899eb8" />
 
* 

***

-----------------------------------------------------------------
# 8. After Creating Compartment (Important)  
👉 Next steps:

` Create Groups`
 `Write Policies`
 `Assign access`

***
# 9. Real-Time Flow (End-to-End)

🏢 Example:
* Create Compartment → Dev
* Create Group → DevTeam
* Add Users → DevTeam
* Create Policy:
`Allow group DevTeam to manage all-resources in compartment Dev`

_**👉 Now Dev team can work**_
 