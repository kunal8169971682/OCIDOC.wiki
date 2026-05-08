# What is Anouncement

While OCI Notifications and Announcements both keep you informed, they serve different purposes: Notifications are for things you build and monitor (like your servers), while Announcements are for things Oracle manages (like the data center itself).

------------------

# What Announcements Do

The Announcements service acts as a specialized communication channel from Oracle to you. It ensures you don't miss critical changes to the underlying infrastructure:

* **Maintenance Warnings**: Provides advanced notice (usually 14 days) for maintenance that might affect your compute instances.
* **Actionable Tasks**: Flags issues where you must take action, such as updating a security certificate or moving a resource.
* **Incident Reports**: Notifies you of active service outages or performance degradation in your region.
* **Centralized History**: Keeps a record of past alerts in the console (accessible via the bell icon) so you can audit what happened during a specific window.

-------------------------
# How to create Anouncement

## step 1: Open the OCI menu and go to Governance & Administration -> Tenancy Management -> Announcements.

<img width="1365" height="604" alt="image" src="https://github.com/user-attachments/assets/91c57c92-4bba-4905-9c47-1ae059efb44c" />


## step 2: Click on Announcement Subscriptions in the left-hand menu under Announcement.

<img width="1365" height="604" alt="image" src="https://github.com/user-attachments/assets/f8b293fe-25a2-49fb-ac76-f77549de818b" />


## step 3: Click Create Announcement Subscription.

<img width="1367" height="575" alt="image" src="https://github.com/user-attachments/assets/1d4ebbc9-6f73-43c0-a166-8fdbbe5d41fa" />


## step 4: Enter a Name and select the Compartment where the subscription will reside.

<img width="1379" height="572" alt="image" src="https://github.com/user-attachments/assets/35fe47e0-41a4-4092-9246-3b6c4becd068" />

<img width="942" height="190" alt="image" src="https://github.com/user-attachments/assets/30733050-6c67-4285-97f0-9feedffab7df" />


## step 5: Under Notification Topic, choose an existing Topic or click Create Topic to define where the alerts will be sent.

<img width="1365" height="578" alt="image" src="https://github.com/user-attachments/assets/b57b9a46-5890-4a8a-a580-4febed398ded" />


## step 6: Click Create to save your subscription and start receiving alerts.

<img width="1365" height="562" alt="image" src="https://github.com/user-attachments/assets/50dfd0c2-d7c9-4f4f-9256-06440f866403" />
