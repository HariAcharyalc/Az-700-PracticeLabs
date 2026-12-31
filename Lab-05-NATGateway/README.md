# NAT Gateway and Outbound Internet Access

NAT is used for associating Private IP addresses to the Public IP Address:

In my Setup:

- Hub VNet 10.1.0.0/16 and Spoke VNet 10.2.0.0/16
- VM1(Windows Server 2019) in Subnet 10.1.1.0/24, Linux Server in Subnet 10.1.3.0/24, and VM2(Windows Server 2019) in 10.2.1.0/24
- NATR Gateway:
  - Name: natgw-lab
  - VNET and Subnet: VNet-Hub, Subnet: 10.1.1.0/24
  - SKU: Standard (It supports Zonal Deployment), with a Standard Public IP
- Subnet 10.1.1.0/24 and Subnet 10.1.3.0/24 are attached to NAT Gateway
  
![NAT Gateway](../azureimages/natgateway.png)
## Before the NAT Gateway:

My windows VM showed "No Internet" and none of the VM were able to access to the internet.

And after creating the NAT Gateway and associating subnets to the newly created NAT Gateway, VMs in the VNet-Hub are able to access the internet.

![networkconnection](../azureimages/networkconnection.png)
## What I learned:

- A NAT gateway can only be associated to only one VNets and subnets under that VNet. As a result, my VM2 is still out of internet.
- Standard NAT Gateway doesn't pass ICMP i.e. ping, so only TCP connection will work such as Test-NetConnection 8.8.8.8 -Port 443, not Ping 8.8.8.8
  
  ![Connection-Pass](../azureimages/connectionpass.png)
