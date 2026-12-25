# Network Security Group

## Rule to block RDP between VNETs/ VMs
- Before creating the Deny Rule, Test the RDP connection in each VMs' PowerShell with command:
  #### Test-NetConnection 10.1.1.4 -Port 3389
- After confirming the connection, create the inbound or outbound Deny rule matching the subnet or VM IP address:
  Like. Add Deny Rule from IP Source IP 10.1.1.4 and Any source port or any random port 60000 or higher and Destination IP as 10.2.1.0/24 or 10.2.1.4 and destination port 3389 (RDP)
  ![Deny Rule in NSG] (../azureimages/DenyRuleinNSG.png)
- Check the connection in the VM if the Test-NetConnection to the Hub/Spoke is success on RDP port.

### Check the status in Network Watcher
![Network Watcher Result] (../azureimages/NetworkWatcher-IpVerify-Result.png)
