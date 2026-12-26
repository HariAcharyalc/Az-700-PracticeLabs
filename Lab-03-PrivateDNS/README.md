# Create a Private DNS Zone and add records
- First, create the Private DNS Zone, and link the Hub and Spoke VNet to the Private DNS zone.
- Now, create A records to associate the name with the IP address
  
    ![Private DNS Zone Records](../azureimages/privatednsrecords.png)

- Now, try to ping using A record and look for the associated IP using nslookup command
  
     ![Ping Command using the VM name](../azureimages/privatednspingresult.png)
  
