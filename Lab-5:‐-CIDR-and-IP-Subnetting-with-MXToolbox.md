_# 🌐 CIDR (Classless Inter-Domain Routing)_

**What is CIDR?**

CIDR (Classless Inter-Domain Routing) is a method used to define flexible IP address ranges. It replaced the older Class A, B, C system to avoid IP address wastage and allow better network design.

👉 Example of CIDR:

192.168.1.0/24

Breakdown:
* IP Address → Starting point of the network
* /24 (Prefix) → Number of bits used for the network
* Remaining bits → Used for host (devices)
----------------------------------------------------------------------------------------------------------------
# 📊 CIDR Reference Table


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/KUNALP~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/KUNALP~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	white-space:normal;}
.xl67
	{mso-number-format:"\#\,\#\#0";
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


CIDR   Prefix | Total IPs | OCI Usable IPs | Use Case
-- | -- | -- | --
/16 | 65,536 | 65,533 | Large VCN
/24 | 256 | 253 | Standard Subnet
/30 | 4 | 1 | Point-to-point
/32 | 1 | 1 | Single Host



</body>

</html>
------------------------------------------------------------------------------

## 🧮 How to Calculate IP Addresses

IPv4 has 32 bits.

👉 Formula:

2^(32 - n)

(where n = CIDR prefix)


<img width="244" height="214" alt="image" src="https://github.com/user-attachments/assets/306cfa89-2f74-4fa9-9000-4fa75181b5a6" />

***

# ⚠️ OCI Reserved IP Addresses

In every OCI subnet, 3 IPs are reserved:

1. First IP → Network Address
2. Second IP → Default Gateway
3. Third IP → OCI internal use

👉 Example:

* /24 = 256 total IPs
* Usable = 256 - 3 = 253 IPs

***

# 🧠 Additional Important Points (New)

* Smaller prefix (/16) → More IPs → Less segmentation
* Larger prefix (/24, /28) → Fewer IPs → Better control & security
* CIDR allows route summarization, which reduces routing table size
* Always plan CIDR blocks carefully to avoid overlap

-----------------------------------------------------------------

🔹 What is Subnetting?

Subnetting means dividing a large network into smaller networks (subnets).

👉 Purpose:

* Better organization
* Improved security
* Efficient IP usage
-----------------------------------------------------

# 🏗️ Subnetting Strategy (Example)

### Here, a large network is divided for different applications:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/KUNALP~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/KUNALP~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Application | CIDR Block | Mask | Identity
-- | -- | -- | --
Flipkart | 10.0.0.0/16 | /16 | Subnet A
Amazon | 10.1.0.0/16 | /16 | Subnet B
Swiggy | 10.2.0.0/16 | /16 | Subnet C



</body>

</html>
------------------------------------------------------------------------

## 🔑 Key Concepts

1. Subnetting Logic

* Using /16, each subnet gets 65,536 IPs
* Allows future expansion

2. Logical Segmentation

* Each application is isolated
* You can apply different:
* Security Lists
* Network Security Groups (NSGs)

3. Non-Overlapping Design

* Changing second octet (10.0, 10.1, 10.2)
* Prevents IP conflicts
* Helps in VCN Peering
-------------------------------------------

## 🚀 Benefits of This Design

* High Scalability

Each /16 can be split into /24 for Web, App, DB

* Easy Routing

IP range identifies application easily

* Strong Isolation

Issues in one subnet won’t affect others

----------------------------------------------------------

# 🛠️ MXToolbox for Networking

## MXToolbox is a useful tool for network troubleshooting and validation.

## 🔍 Key Features

1. Subnet Calculator

* Shows IP range, netmask, broadcast

2. DNS Lookup

* Checks domain to IP mapping

3. Blacklist Check

* Verifies if public IP is flagged

--------------------------------------------------

# ⚙️ How to Use (Simple Steps)

1. Open MXToolbox Subnet Calculator

2. Enter CIDR (e.g., 10.0.0.0/24)

3. Review:

* Start IP
* End IP
* Netmask

<img width="828" height="452" alt="image" src="https://github.com/user-attachments/assets/b26c4119-2edd-41d1-a5df-2059314c9dfd" />

-------------------------------------------------------------------

### ✅ Final Summary

 * CIDR → Defines IP range

*  Subnetting → Divides network into smaller parts

*  OCI → Reserves 3 IPs per subnet

*  MXToolbox → Helps validate and troubleshoot

