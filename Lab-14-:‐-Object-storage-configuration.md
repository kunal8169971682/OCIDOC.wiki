# Step 1 : Explore the Object Storage

## Click on the Burger Menu in left side, select storage than go to the object storage & archive storage

<img width="1372" height="598" alt="Step 1" src="https://github.com/user-attachments/assets/2d66772b-88d3-4317-ba4d-d38d029e640f" />

<img width="1376" height="580" alt="Step 2" src="https://github.com/user-attachments/assets/321cee68-0eb0-4714-9207-79b18fb41ac3" />


## Click on create Bucket, Fill in all the details required to create a bucket

### **A bucket in Oracle Cloud Infrastructure (OCI) is like a folder in the cloud where you can store your files — things like photos, videos, documents, or backups. **

<img width="1372" height="603" alt="Step 3" src="https://github.com/user-attachments/assets/0054724e-8202-4236-80d6-9fb04f5c4ff2" />

<img width="1364" height="564" alt="Step 4" src="https://github.com/user-attachments/assets/b69227ff-d774-4486-941b-a5693493a9d6" />

<img width="1365" height="598" alt="Step 4-1" src="https://github.com/user-attachments/assets/ea19131a-2064-4b84-ae68-c74e418670a6" />



## Bucket is created now.

<img width="1365" height="601" alt="Step 5" src="https://github.com/user-attachments/assets/80e7b438-493f-4c2a-9c80-bc3f904c4a25" />

<img width="1365" height="605" alt="Step 5-1" src="https://github.com/user-attachments/assets/be27c05c-c169-4c2a-8fc0-7f807a8ed807" />


***

# Step 2 : Upload objects in bucket

## Scroll down to the left side of the bucket. Under Resources, select Objects, and then click Upload

<img width="1365" height="599" alt="Step 6" src="https://github.com/user-attachments/assets/39183900-7ac7-419b-b0b2-fd4be036e5c7" />


## Select the file that you want to upload into the bucket and click Upload

<img width="1365" height="602" alt="Step 7" src="https://github.com/user-attachments/assets/f671ab3e-d030-47c6-8f93-759c93e2e28a" />

<img width="1360" height="600" alt="Step 7-1" src="https://github.com/user-attachments/assets/e2af2941-7348-4940-ae06-17fe5d12a4e7" />

<img width="1365" height="600" alt="Step 7-2" src="https://github.com/user-attachments/assets/067757fa-cbdb-4606-97fb-5c313b70e671" />

<img width="1365" height="600" alt="Step 7-3" src="https://github.com/user-attachments/assets/b58086c5-af58-4974-8548-bb2e43fa3c80" />

### Note :- As you can see the object which i have upload in screen-shot is different later i have change the object so you can little bit naming difference 

## And your object(file) is now uploaded.

<img width="1365" height="603" alt="Step 7-4" src="https://github.com/user-attachments/assets/aaaa45c8-fcad-4277-995b-00a933fc4752" />


***

# Step 3 . Create Pre-Authenticated request

## pre-authenticated request (PAR) for a bucket in Oracle Cloud Infrastructure (OCI), you're basically giving someone a special link that lets them interact with that bucket — without needing to log in.


### Under Resources, select Pre-Authenticated request, and then click Create Pre-Authenticated request

<img width="1365" height="602" alt="Step 8" src="https://github.com/user-attachments/assets/8720fc65-d637-4e24-b372-6239a8e6f041" />

<img width="1365" height="606" alt="Step 8-1" src="https://github.com/user-attachments/assets/e45ff6e5-d149-410f-a47f-81b45dc737f9" />


## Fill all the required details, and click on Create Pre-Authenticated request

<img width="1365" height="599" alt="Step 8-2" src="https://github.com/user-attachments/assets/6ff30169-355d-4297-9e15-d557e184a2dd" />

<img width="1365" height="601" alt="Step 8-2 1" src="https://github.com/user-attachments/assets/7d8e371a-5504-44f5-acae-c5354802e87d" />




## "After clicking on Create Pre-Authenticated Request, a tab will appear on the screen containing a Pre-Authenticated Request URL address. You need to copy and save that URL because it will not be shown again.

<img width="1365" height="603" alt="Step 8-3" src="https://github.com/user-attachments/assets/9361999e-dfb6-4884-8aa3-59f06e587edc" />

<img width="1365" height="602" alt="Step 8-4" src="https://github.com/user-attachments/assets/7ce6c72a-75f0-4221-b20c-e64ff8880626" />


### Just share this URL with the person you want to give access to for that particular object. They only need to copy that address and paste it into Google to open the object. They can execute read/write actions depending on the access type given to them


***

# Step 4 : Lifecycle Rule

## A lifecycle rule in a bucket (like in Oracle Cloud Infrastructure) is a way to automatically manage your files over time — kind of like setting up a cleaning schedule for your digital storage.

This could be:

* Move to archive (for long-term, cheaper storage)
* Delete (to free up space)
* Move to infrequent access (if you don’t use the file often)

### In the screen below, you can see that Auto-Tiering is enabled

<img width="1365" height="606" alt="Step 9" src="https://github.com/user-attachments/assets/17b0592c-5c8a-4a76-941e-f47423409abc" />


## Under Resources, select Lifecycle policy rule, and then click Create rule

### Write name for policy rule, now, you can select option Move to Infrequent access in lifecycle rule

<img width="1365" height="606" alt="Step 9" src="https://github.com/user-attachments/assets/95914a5f-aac4-4573-99db-902f4a580154" />

<img width="1365" height="601" alt="Step 9-1" src="https://github.com/user-attachments/assets/381b5067-de47-4769-86e5-d779e1f1e3c1" />

<img width="1365" height="609" alt="Step 9-2" src="https://github.com/user-attachments/assets/497f6ec6-4128-4f53-ba28-e989bcb7bbf0" />

## write number of days, enabled state and click on create

<img width="1365" height="599" alt="Step 9-3" src="https://github.com/user-attachments/assets/ae6d4e64-6eba-4f35-bbd2-a18bbc1c576c" />

## Lifecycle policy rule is created

<img width="1365" height="606" alt="Step 9-4" src="https://github.com/user-attachments/assets/8e25d1b6-104d-46d2-ba29-28427d45d5ec" />


***

# Step 5 : Create Retention rule

## A retention rule in an OCI bucket is like putting a “do not delete or change” sticker on your files — for a set amount of time.

* During that time, nobody can delete or change those files — not even admins.
* You can choose between: (a) Time-bound rules (e.g. keep for 90 days) (b) Indefinite rules (keep forever until you remove the rule) And if you lock the rule, it becomes permanent — even Oracle Support can’t undo it. So it’s powerful, but you’ve got to use it carefully.


## Under Resources, select Retention rule, and then click Create rule. fill all the details and click create

<img width="1360" height="600" alt="Step 10" src="https://github.com/user-attachments/assets/e3713700-417c-4605-a3e0-2b56022a5b3a" />

<img width="1365" height="609" alt="Step 10-1" src="https://github.com/user-attachments/assets/33e94f93-8b1f-4b64-9cf3-e4ae686f7610" />

<img width="1365" height="594" alt="Step 10-2" src="https://github.com/user-attachments/assets/fa7fec45-ec77-408e-b475-58bb5f6dc3ca" />

### Retention rule is created

<img width="1365" height="603" alt="Step 10-3" src="https://github.com/user-attachments/assets/e316a96e-07fa-43f2-839a-6ffdfcae0fd5" />
