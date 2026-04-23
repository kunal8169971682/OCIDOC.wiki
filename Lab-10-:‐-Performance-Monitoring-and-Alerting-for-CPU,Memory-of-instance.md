# How to create alarm (Monitoring) (Cpu Performance Monitoring)


***

Step 1:- Click burger menu. Go to Observability & Management > Monitoring > Alarm Definitions.

<img width="1365" height="599" alt="step 1" src="https://github.com/user-attachments/assets/31842be2-56d3-4ead-85de-23e931af9d67" />

<img width="1365" height="576" alt="step 02" src="https://github.com/user-attachments/assets/01919276-bf9d-4b94-9e8d-74aafcfc1a05" />

***
Step 2:- Click Create Alarm.

<img width="1365" height="599" alt="step 3" src="https://github.com/user-attachments/assets/7c498cbc-2b57-4280-99bf-9103034eacf5" />

***
Step 3:- Configure Metric Description

## 📌 1. Compartment

* A Compartment is the logical container where your resources (like Compute instances, databases, networks) are organized.
* It helps in access control, billing, and resource isolation.
* You must select the correct compartment where your VM (Compute Instance) is deployed.

👉 Example:
* If your server is in Prod_Compartment, selecting another compartment will show no metrics.


📌 2. Metric Namespace

* A Metric Namespace defines the service or source generating the metrics.
* It acts like a category of metrics.

👉 Common namespaces:

* oci_compute → Infrastructure-level metrics (CPU, network)
* oci_compute_agent → OS-level metrics (RAM, disk inside OS)

👉 Simple meaning:
* Namespace tells “which service this metric belongs to.”


📌 3. Resource Group (Optional)

* A Resource Group is a sub-classification within a namespace.
* It helps organize metrics for specific components of a resource.

👉 Example:

Inside a VM, you might have:

* Disk-specific metrics
* Network-specific metrics

These can be grouped using resource groups.

👉 Note: Often left blank unless needed.



📌 4. Metric Name

* This is the exact metric you want to monitor.

👉 Examples:

* CpuUtilization
* MemoryUtilization
* DiskReadOps

👉 Simple meaning:

This is the actual parameter you are tracking.

<img width="1365" height="374" alt="Step 4" src="https://github.com/user-attachments/assets/da71178e-2f5e-4c1c-8e0c-7054aa72784a" />


<img width="1365" height="598" alt="Step 5" src="https://github.com/user-attachments/assets/56b97ed4-ef85-433a-a44d-f1b1ef32c44d" />

***

Step 4:- Configure Metric Dimensions

<img width="1365" height="596" alt="Step 6" src="https://github.com/user-attachments/assets/afd79fa4-2984-46ac-a990-aa979aef730a" />

***

Step 5:- Configure Trigger Rule

<img width="1365" height="596" alt="Step 6" src="https://github.com/user-attachments/assets/a023e772-7804-42a0-9930-830418a8d8f1" />

<img width="1365" height="547" alt="Step 7" src="https://github.com/user-attachments/assets/43362504-ae43-40ba-b391-ca8f0efe35ca" />

<img width="1380" height="603" alt="Step 8" src="https://github.com/user-attachments/assets/b78de213-bd87-4df3-865d-b1201911a575" />

<img width="1365" height="598" alt="Step 9" src="https://github.com/user-attachments/assets/60d413cc-899c-4a80-b9a1-dc52ff0388f7" />
---------------------------------
Final showcase :- 
<img width="1365" height="597" alt="Last step" src="https://github.com/user-attachments/assets/b0c90d11-a3c9-4d50-a5a6-7f6a584eb430" />
