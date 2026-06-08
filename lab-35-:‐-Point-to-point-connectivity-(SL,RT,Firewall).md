# Step by step procedure to troubleshoot the Point to point connectivity


***

Scenario where client want is unable to send anything from his Instace.

In that case will check below mentioned steps one by one and troubleshoot if any issue exits.

* Will check is there any planned outage from Oracle side or not if yes will ask client to wait for sometime.
* Will check RT
* Will check SL
* Will check Firewall

***

## What is a Route Table?

A Route Table is a set of rules (routes) that determine where network traffic should be directed based on the destination IP address.

Key Characteristics :- 

* Operates at: Subnet level
* Based on: Destination IP CIDR and priority
* Routes to: Internet Gateway, NAT Gateway, VPN, DRG, etc.
* Longest prefix match: Most specific route is used
* Default route: 0.0.0.0/0 (catch-all)



