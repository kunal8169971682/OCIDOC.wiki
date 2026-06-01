# Encrypt Object storage with Custom managed Keys

### Step 1:- Go to the storage and select buckets

<img width="1365" height="498" alt="image" src="https://github.com/user-attachments/assets/b487a0d3-1f2e-434d-a223-f436d27b1a4d" />

### Step 2:- Select the bucket that was created

<img width="1365" height="498" alt="image" src="https://github.com/user-attachments/assets/b487a0d3-1f2e-434d-a223-f436d27b1a4d" />

### Step 3:- Enter into test bucket details and you will see "Encryption key" to your right-side click on assign button 

<img width="1365" height="564" alt="image" src="https://github.com/user-attachments/assets/50a3b079-d504-435f-81aa-0dda12c9f472" />


### Step 4:- Assign the encryption key while doing this, you will see the error, so let's add the policy statement first

<img width="1365" height="582" alt="image" src="https://github.com/user-attachments/assets/c716acd3-72f0-4fda-88d8-b95745532d54" />

<img width="1365" height="560" alt="image" src="https://github.com/user-attachments/assets/b4933919-0806-4dfc-b7ab-a37f7274da64" />


### Step 5:- Go to the policies and add this statement


                  Allow service objectstorage-eu-frankfurt-1 to use keys in compartment Hub_Compute_and_Storage_Compartment


<img width="1365" height="548" alt="image" src="https://github.com/user-attachments/assets/d904a885-bd6e-44b1-bbae-f90684310aa1" />

<img width="1365" height="524" alt="image" src="https://github.com/user-attachments/assets/c49b552b-9644-4ea3-8cdd-36dc31243aff" />

<img width="1365" height="574" alt="image" src="https://github.com/user-attachments/assets/77d8a126-0181-467d-9ef9-4a6774758c92" />

<img width="1365" height="549" alt="image" src="https://github.com/user-attachments/assets/dcdab74c-da24-41e7-a41f-74f0c6002117" />



### Step 6:- Now go to our bucket and assign the vault and key

<img width="1365" height="561" alt="image" src="https://github.com/user-attachments/assets/3317e87f-3059-4d75-8b2e-67d5184c85b5" />


The object storage is now secured using a custom-managed key



