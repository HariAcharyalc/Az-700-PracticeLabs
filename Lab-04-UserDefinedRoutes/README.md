# Setup

Same Hub and Spoke VNets

Created a custom Route Table as "rt-hub"

Created a route that block traffic to the spoke (i.e. when the traffic is coming from Spoke VM, it just drops the packets), and associated to Subnet1A (Under Hub VNet)

![DropSpoke](../azureimages/dropspoke.png.png)

Verified the route in the Effective Route Section:

![Effective Route](../azureimages/effectiveroute.png.png)


Tested the configuration in Network Diagnostics from Hub Subnet to Spoke Subnet:

![NSG Verify](../azureimages/ipflowverify.png.png)

And the result is success because NSG is stateful and once it do not find any matching entries in NSG, it thinks that the connection is right.


And, Tested the actual ping connection from the Spoke VM/Subnet to the Hub VNet.

![Ping Test from Spoke to Hub](../azureimages/pingfromspoketohub.png.png)

## Here, the ping test is unsuccessful, because the packet travelled from Spoke to Hub, and when Hub tries to echo reply to Spoke, it checks the Route Entries. Once it find the matching entries for Spoke Network to forward traffic to NONE, it just drops the traffic.
