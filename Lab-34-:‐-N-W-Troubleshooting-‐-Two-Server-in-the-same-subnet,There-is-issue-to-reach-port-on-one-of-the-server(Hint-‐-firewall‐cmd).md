# # N/W Troubleshooting - Two Server in the same subnet,There is issue to reach port on one of the server(Hint - firewall-cmd)

Scenario

• Server A and Server B are in the same subnet.

• Ping is working between servers.

• OCI Security List / NSG rules are already configured correctly.

• Still unable to access a specific port (for example 80, 8080, 22, 443, etc.).

• Issue may be due to Linux Firewall (firewalld) on the target server.

--------------------------------------------
# # Troubleshooting Steps

## 1. Verify Basic Connectivity

### From Source Server:

                   ping <target_server_ip>


                      ping 10.0.0.36

### If ping works, network connectivity is fine. Our ping works fine.

<img width="671" height="359" alt="1" src="https://github.com/user-attachments/assets/f20fe03c-d2dd-4b6a-bd87-2ffabc094030" />


2. Check Port Connectivity

From Source Server:

                      telnet <target_server_ip> <Port_Number>

                              
                            ping 10.0.0.36



Our connection fails, so we have to continue troubleshooting.



3. Verify OCI Network Configuration
Security List Ingress Rule

Here we have the ingress rule



4. Check firewalld Status

On Target Server:

                                    systemctl status firewalld

Output:

running

If firewalld is running, check firewall rules. Our firewall is active(running).




Check Allowed Ports

                                 firewall-cmd --list-ports


Expected Output:

80/tcp

If our port is not listed, firewall is blocking it or port is not added in firewall


Add Required Port

Example for port 80:

                                     firewall-cmd --permanent --zone=public --add-port=80/tcp

Reload firewall:


                               firewall-cmd –reload

Verify:


                              firewall-cmd --list-ports


Expected:

80/tcp


5. Test Again
From Target Server:


                          telnet <Server_IP> <Port_Number>

                          telnet 10.0.0.61 80


Expected:

Connected to <Server_IP>



But still we get connection refused error.




6. Verify Service is Listening on Port 80

                                          netstat -tulnp | grep 80

Expected Output

tcp LISTEN 0 128 *:80 :


No output is displayed. So no application/service is listening on Port 80.


7. Verify Apache (httpd) Service Status

Check whether Apache service is running:

                                             systemctl status httpd


Port 80 was allowed in OCI Security Lists and Linux firewalld. However, no application or service was listening on Port 80 on the target server. Therefore, connection attempts were rejected with "Connection Refused".

Why "Connection Refused"?

• Connection Timed Out → Network/Firewall issue

• Connection Refused → Server reachable, but no service listening on that port



8. Install Apache HTTP service

Install the Apache package:

                                               yum install httpd -y 


Apache HTTP Service was installed successfully.

Start and Enable Apache Service

                                            systemctl start httpd

Enable the service to start automatically after reboot:

                                                      systemctl enable httpd

Verify service status:

                                              systemctl status httpd

Expected Output

active (running)


Apache service is running successfully.


9. Verify Port 80 is Listening

                                              netstat -tulnp | grep 80

The server is now listening on Port 80.



10. Verify port connectivity on source Server

                                                  telnet 10.0.0.61 80


The web service is responding successfully on Port 80.



***

# Troubleshooting Summary

The issue was related to port 80 connectivity between two servers in the same subnet. Initial troubleshooting confirmed that basic network connectivity was working successfully, as the target server responded to ping requests. Port connectivity testing using telnet failed, indicating that further investigation was required.

OCI Security List configuration was verified, and the required ingress rule for TCP port 80 was already present. The Linux firewall (firewalld) was checked and found to be active. Port 80 was verified in the firewall configuration and was successfully allowed.

Despite the firewall configuration being correct, telnet continued to return a "Connection Refused" error. This indicated that the target server was reachable, but no service was listening on port 80. Verification using netstat confirmed that no process was listening on the required port.

Further investigation revealed that the Apache HTTP Server (httpd) package was not installed on the target server. The Apache HTTP Server was installed, started, and enabled. After installation, port 80 was verified to be in a listening state. A final telnet test from the source server confirmed successful connectivity to port 80.

Root Cause

No application/service was listening on port 80 because the Apache HTTP Server (httpd) was not installed on the target server.

Resolution

Installed and started the Apache HTTP Server (httpd), verified port 80 was listening, and successfully restored connectivity between the servers.