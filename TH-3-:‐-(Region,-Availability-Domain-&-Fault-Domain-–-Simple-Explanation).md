**Region, Availability Domain & Fault Domain – Simple Explanation**
## • Region:
A region is a large geographical area where cloud data centers are located. 

## •Availability Domain (AD):
An Availability Domain is a data center inside a region. Each AD is isolated from others. 

## •Fault Domain (FD):
A Fault Domain is a smaller group inside an AD, used to protect against hardware failures. 

# **Even Simpler (Human Language):**
### •Region = City 
### •Availability Domain = Building 
### •Fault Domain = Floor in the building 

# **Example:**
# Imagine a company like Oracle Corporation has cloud setup like this:
## •Region (Mumbai) → Big area where Oracle has data centers 
## •Inside Mumbai Region → 3 Buildings (Availability Domains) 
## •Inside each Building → Multiple Floors (Fault Domains) 

### If one floor fails (FD) → only small impact
### If one building fails (AD) → others still work
### If one region fails → you use another region (like Hyderabad)

