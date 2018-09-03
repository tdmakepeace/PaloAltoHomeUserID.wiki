to be able to run the script in sections to validate its process. you can call the following options.

## python3 dhcpuserid.py dhcp
- collect the DHCP data and import it into the DB.
## python3 dhcpuserid.py xml
- Create the userID.xml file to be pushed to the firewall to update the records.
## python3 dhcpuserid.py update
- to push the XML file to the firewall.
## python3 dhcpuserid.py run
- will run all three options one after the other.