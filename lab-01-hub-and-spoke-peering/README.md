# Lab 1: Hub and Spoke VNet Peering:
![VNet Design](../azureimages/Lab-1-Hub-and-Spoke-Peering.png)
## What I built:
- Hub VNet 10.1.0.0/16 with subnet 10.1.1.0/24
- Spoke VNet 10.2.0.0/16 with subnet 10.2.1.0/24
- Windows Server 2019 VM in each subnet
- VNet Peering between two VNets and both VMs are attached to the same NSG
- Azure Bastion in the Hub VNet with the separate 10.1.2.0/26 (AzureBastionSubnet) and with a Public IP, used to open RDP session from the portal

 ## Testing
|  Test  |    Result   |
| --- | ---------------|
| 1 | Tried pinging between VMs but it was not successful |

What went wrong!
1) Checked both NSG inbound and outbound rule, and nothing was blocking, confirmed by Diagnostic and Solve tool in Azure
2) And searched for the issue in the Google and found out that the Guest OS Firewall blocks the ICMP by default. So, created a firewall rule in both VMs to allow ICMP traffic from the specific IP.

## Powershell Command to add firewall Rule

New-NetFirewallRule -DisplayName "Allow ICMPv4-In" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
