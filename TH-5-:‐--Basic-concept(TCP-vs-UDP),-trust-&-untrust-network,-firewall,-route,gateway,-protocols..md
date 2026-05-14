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
