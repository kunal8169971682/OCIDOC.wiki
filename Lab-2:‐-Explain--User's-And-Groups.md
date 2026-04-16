# 1. What is a User?
 User = Individual person or system identity

* Represents a real person (employee) or application
* Used for:
* Login to OCI Console
* API access

📌 Example:

Kunal (Developer),
Ravi (Admin)
***
# 2. What is a Group?

Group = Collection of users

* Used to assign permissions collectively
* Policies are always written for groups (best practice)

📌 Example:

* DevTeam
* QATeam
* Admins

***
# Core Concept

* ❌ Never assign policies to users
* ✅ Always assign policies to groups

***
# 3. Basic Flow (Very Important)

User → Group → Policy → Resource Access

👉 Meaning:

* User joins group
* Group has policy
* Policy gives access 

## Real-Time Example (Basic)

Scenario:
3 Developers need access to Dev environment

❌ Wrong Approach:
* Allow user Kunal to manage instances in Dev
* Allow user Amit to manage instances in Dev
* Allow user Ravi to manage instances in Dev

👉 Problem:

* Too many policies
* Hard to manage

✅ Correct Approach:

Allow group DevTeam to manage instance-family in compartment Dev

👉 Add users to DevTeam group

***
# 4. Real-Time Company Structure 
🏢 Organization Setup:
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/KUNALP~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/KUNALP~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	white-space:normal;}
.xl67
	{text-align:left;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Sr. | Team | Group Name | Access
-- | -- | -- | --
1 | Developers | DevTeam | Full access in Dev
2 | QA | QATeam | Limited access
3 | Network | NetworkTeam | Network only
4 | DBA | DBTeam | Database only
5 | Auditors | AuditTeam | Read-only



</body>

</html>

_**✅ Policies:**_
* Allow group DevTeam to manage all-resources in compartment Dev
* Allow group QATeam to use instance-family in compartment QA
* Allow group NetworkTeam to manage virtual-network-family in Network
* Allow group DBTeam to manage database-family in Data
* Allow group AuditTeam to read all-resources in tenancy

***
# 5. Common Mistakes (Very Important)

❌ Mistake 1: Creating Policy per User

👉 Leads to:

* Policy limit issue
* Hard maintenance

❌ Mistake 2: One Group for Everything

AllUsers group → manage all-resources

👉 Problem:

* No security
* No control

❌ Mistake 3: Duplicate Groups

* DevTeam1
* DevTeam_New
* Dev_Team_Final

👉 Confusion + errors

***
# 6. Real-Time Scenarios 

🧑 Scenario 1: New Employee Joins

👉 Instead of:

* Writing new policy ❌

👉 Do this:

* Add user to group ✅
------------------------------------------------
🔁 Scenario 2: Employee Changes Role

👉 Example:

* Dev → QA

👉 Action:

* Remove from DevTeam
* Add to QATeam
-----------------------------------------------------
🚫 Scenario 3: Employee Leaves

👉 Action:

* Disable/delete user
* No need to change policies
-------------------------------------------------------
🔐 Scenario 4: Temporary Access

👉 Create:

* Temp-Access group

👉 Add user temporarily
👉 Remove later

***
# 7. 👤 Step-by-Step: Create User And Group in OCI Instances
 👉 Click ☰ (Burger Menu)
<img width="1365" height="598" alt="1 click on burger menu " src="https://github.com/user-attachments/assets/fceadf3b-d188-4da5-a690-ee1330bbb7bf" />

 👉 Go to
Identity & Security → Users
<img width="1365" height="602" alt="2 click on indentity secutrity for create user" src="https://github.com/user-attachments/assets/cd538755-0726-4ffc-a5ae-e2b7e5b9a4d8" />

 👉 After that view domain and click on that
  
<img width="1365" height="600" alt="3 after that view domain and click on that" src="https://github.com/user-attachments/assets/10ce0bf0-1002-47c9-bf32-0906006cb7f2" />

 👉 Click on domain
<img width="1365" height="600" alt="3 after that view domain and click on that" src="https://github.com/user-attachments/assets/2aa1be3b-6ebc-4446-a979-1df9341790db" />
 
 👉 Click on default link 
<img width="1365" height="600" alt="4 click on default link " src="https://github.com/user-attachments/assets/a2f101fb-f0ff-4313-a17e-43ccdcd54e5e" />

 👉 Go to user management
<img width="1363" height="601" alt="5 go to user management" src="https://github.com/user-attachments/assets/ec0afe6d-ef82-4b20-be69-d29537730e10" />

 👉 Click on create user
 
<img width="1364" height="601" alt="6 click on create user" src="https://github.com/user-attachments/assets/81f38d75-7686-4f2f-b0bf-50b991d68b7d" />

 👉 Fill the details and create the user 
    
<img width="1365" height="603" alt="7 fill d details and create the user " src="https://github.com/user-attachments/assets/c4948767-68c9-4899-8b27-b94cf03baef0" />

 👉 You can view the user which we have create now
   
<img width="1365" height="598" alt="8 you can view the user which we have create now" src="https://github.com/user-attachments/assets/6f1e7473-3113-4504-8cd7-0306aec52086" />

 👉 Now scroll down and see the groups click on create 
    
<img width="1365" height="650" alt="9 now scroll down n see the gruops click on create " src="https://github.com/user-attachments/assets/e94a4da8-bf7d-4bcb-be20-a98434644dc0" />

 👉 Now you create the group and filling the details  
   
<img width="1364" height="564" alt="10 now you create the gruop filling d details " src="https://github.com/user-attachments/assets/ee734b60-eefb-4385-a948-2b07f673c02a" />

 👉 Our grup is also created 
   
<img width="1365" height="598" alt="11 our grup is also created" src="https://github.com/user-attachments/assets/5ed0d654-bca7-4464-85e7-8c3c4b02d56a" />


***

🔐 Step 6 (Very Important – Login Access)

👉 After creating user:

* Click on the user
* Go to Capabilities / Credentials
* Create:
* Password (for console login)
* OR API key (for programmatic access)
---------------------------------------------
## 📌 Real-Time Example

👉 Create user:

* Name: Rahul

👉 Use case:

* Rahul is a developer
* Will be added to DevTeam group

***
# 8. 👥 Step-by-Step: Create Group in OCI 

Step 1. 👉 Click ☰ (Burger Menu)

Step 2. 👉 Go to
Identity & Security → Groups

Step 3. 👉 Click Create Group

Step 4. 👉 Enter details:

* Name → (e.g., DevTeam)
* Description → Developers group

Step 5. 👉 Click Create

## 🔹 Step: Add User to Group (Very Important)

🛠️ Steps:
* Open Group (DevTeam)
* Click Add User to Group
* Select user (e.g., Rahul)
* Click Add
----------------
👉 Now user inherits group permissions
--------------------------------
### 🔗 Final Step: Attach Policy to Group
👉 Without policy → user has no access

Example Policy:
`Allow group DevTeam to manage instance-family in compartment Dev`