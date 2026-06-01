# What is Data encryption at rest

Data encryption at rest means protecting stored data by converting it into unreadable encrypted text while it is saved on disks, databases, block volumes, or storage systems.

If someone gains unauthorised access to the storage, they cannot read the data without the encryption key.

In Oracle Cloud Infrastructure, encryption at rest is commonly used for:

OCI Object Storage Block Volumes Databases File Storage Boot Volumes


## Example

Without encryption:

      CustomerPassword123

With encryption:

      X7s@9K!mP#2zL


Only systems with the correct encryption key can convert it back to readable data.

# Why Encryption at Rest is Important

<img width="669" height="195" alt="image" src="https://github.com/user-attachments/assets/68d7c934-f72b-4367-881c-1f1443762e0a" />


# Types of Encryption at Rest in OCI

1. Oracle-Managed Keys :- 

OCI automatically manages encryption keys.

Advantages:

Easy to use No key management effort

2. Customer-Managed Keys (Vault/KMS) :- 

You manage keys using OCI Vault.

Advantages:

More control Key rotation Security compliance Ability to disable/revoke keys

This is the method you were configuring for Object Storage.


<img width="894" height="561" alt="image" src="https://github.com/user-attachments/assets/1194b71a-0bed-4b7a-869d-e370cfe70ab3" />

 