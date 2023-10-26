# Guru Meditation Error
* Your system (Laptop/Desktop) does not have enough resources (CPU/RAM). Try running only TWO VMs.
* Alternatively, reconfigure VMs with less RAM.
* Upgrade your system (purchase a new Laptop/Desktop)

# Network Error / Communication Error

## Step 1:

### Validate all VMs are configured for "internal" network.

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/STEP%201.JPG)

## Step 2:

### Validate Networking Setup in all VM network adapters

NOTE - ALL VMS must be configured according to the network topology STEP 2
![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/STEP2.JPG)

## Step 3:

### Validate Firewall is turned off in all VMs in the lab set up

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/STEP3%20-%20Turn%20off%20all%20Firewalls.JPG)

## Step 4

* Ping all VMs to confirm connectivity using IP address.
* Example: ping 10.0.0.1
* If ping works and you still have issues, go to the next step.

## step 5: Are you domain joined?

YOU should not be using WORKGROUP Domain joined

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/STEP5-Domain%20Joined.JPG)

## Step 6

### Log in to ALL VMs and type: ping cyber.com

* If you get response back, you are good. Consult your instructor for troubleshooting help.
* If no response, follow the guide below.