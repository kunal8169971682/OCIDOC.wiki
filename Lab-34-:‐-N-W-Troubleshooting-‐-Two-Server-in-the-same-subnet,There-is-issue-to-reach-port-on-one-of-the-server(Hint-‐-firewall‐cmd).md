# # N/W Troubleshooting - Two Server in the same subnet,There is issue to reach port on one of the server(Hint - firewall-cmd)

Scenario

• Server A and Server B are in the same subnet.

• Ping is working between servers.

• OCI Security List / NSG rules are already configured correctly.

• Still unable to access a specific port (for example 80, 8080, 22, 443, etc.).

• Issue may be due to Linux Firewall (firewalld) on the target server.

--------------------------------------------
# # Troubleshooting Steps

Step 1:- check ping command

