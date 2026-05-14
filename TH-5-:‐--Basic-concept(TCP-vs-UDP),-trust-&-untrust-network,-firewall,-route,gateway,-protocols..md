# 📘 Networking Basics

As part of my learning in Oracle Corporation Cloud Infrastructure (OCI) training, understanding networking basics is essential. These concepts help in designing secure, scalable, and efficient cloud architectures.

# 1. TCP vs UDP (Detailed Concept)

🔸 TCP (Transmission Control Protocol)

TCP is a reliable, connection-oriented protocol.

✔ Key Features:
* Connection established before sending data (3-way handshake)
* Ensures data delivery
* Maintains order of packets
* Error detection and retransmission

🔁 How it works:
1. Sender sends request
2. Receiver acknowledges
3. Data transfer starts

👉 Example:

When you open a website like Google:

* All data (text, images) loads correctly
* If any part fails, it is re-sent automatically
------------------------------------------------------------------
# 🔸 UDP (User Datagram Protocol)

UDP is a fast, connectionless protocol.

✔ Key Features:
* No connection setup
* No guarantee of delivery
* No order checking
* Minimal overhead → faster

👉 Example:
* Watching live cricket match streaming
* Online games (PUBG, Call of Duty) Even if a few packets are lost, it continues smoothly

<img width="842" height="271" alt="image" src="https://github.com/user-attachments/assets/a70db7ed-2f4b-4376-bf08-31908df5ccdf" />


🔸 OCI Perspective:
* Load balancers and applications in OCI use TCP for reliability
* Streaming or real-time services may use UDP

***

# 2. Trusted vs Untrusted Network

🔸 Trusted Network

A network you control and consider secure

✔ Examples:
* Office internal network
* Private cloud (OCI VCN)
* Database subnet

🔸 Untrusted Network

A network that is external and potentially unsafe

✔ Examples:
* Internet
* Public WiFi
* External users accessing your app

🔸 Real-Life Scenario:

* Your bank server is in a trusted network
* Customers accessing it from internet → untrusted network

🔸 OCI Perspective:
* VCN (Virtual Cloud Network) = Trusted
* Internet Gateway traffic = Untrusted

# 3. Firewall (Deep Explanation)

🔸 What is Firewall?

A firewall is a security system that filters traffic based on rules

🔸 Types of Rules:
* Allow / Deny based on:
* IP address
* Port number
* Protocol (TCP/UDP)

🔸 Real-Life Example:

Office security:

* Employees allowed
* Unknown visitors blocked

🔸 Technical Example:
* Allow: Port 443 (HTTPS)
* Block: Port 23 (Telnet - insecure)

🔸 OCI Perspective:
* Security Lists → subnet level firewall
* NSG (Network Security Group) → instance level firewall

# 4. Route (Traffic Flow Concept)

🔸 What is Route?

A route defines where the traffic should go

🔸 Example:

You send a parcel:

Courier chooses best path → highways, roads

🔸 Technical Example:
* Traffic to internet → Internet Gateway
* Traffic to private server → internal route

🔸 OCI Perspective:

* Route Tables define:
* 0.0.0.0/0 → Internet Gateway
* Private CIDR → Local routing

# 5. Gateway (Connection Bridge)

🔸 What is Gateway?

A gateway is a bridge between two different networks

🔸 Types with Examples:

## 1. Internet Gateway
* Connects VCN to internet

👉 Example: Public website access

## 2. NAT Gateway

* Allows private subnet to access internet (without exposing it)

👉 Example: Server downloading updates securely

## 3. Service Gateway

* Connects privately to OCI services

👉 Example: Access Object Storage without internet

🔸 Simple Analogy:

Gateway = Door to outside world


# 6. Protocols (Communication Rules)

🔸 What is Protocol?

A protocol is a set of rules that devices follow to communicate

🔸 Real-Life Analogy:

Like language:

* English → communication works
* Different languages → confusion


<img width="846" height="330" alt="image" src="https://github.com/user-attachments/assets/7a6a8871-ca01-4f81-bd27-f740a6699b34" />


🔸 Real Flow Example:

When you open a website:

1. DNS → finds IP
2. TCP → establishes connection
3. HTTPS → loads secure page

-----------------------

# 🔚 Final Conclusion

These networking concepts are essential in OCI cloud environments because they help in:

* Securing applications (Firewall, Trusted networks)
* Managing traffic (Routing, Gateway)
* Ensuring communication (Protocols, TCP/UDP)

