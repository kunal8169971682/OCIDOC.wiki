# # N/W Troubleshooting - Two Server in the same subnet,There is issue to reach port on one of the server(Hint - firewall-cmd)

Scenario

• Server A and Server B are in the same subnet.

• Ping is working between servers.

• OCI Security List / NSG rules are already configured correctly.

• Still unable to access a specific port (for example 80, 8080, 22, 443, etc.).

• Issue may be due to Linux Firewall (firewalld) on the target server.

--------------------------------------------
# # Troubleshooting Steps

1. Verify Basic Connectivity

From Source Server:

                   ping <target_server_ip>


                      ping 10.0.0.36

If ping works, network connectivity is fine. Our ping works fine.

<img width="664" height="410" alt="image" src="https://github.com/user-attachments/assets/250b2d79-f301-400b-98c6-144ddcfa425d" />


2. Check Port Connectivity

From Source Server:

                      telnet <target_server_ip> <Port_Number>

                              
                            ping 10.0.0.36

