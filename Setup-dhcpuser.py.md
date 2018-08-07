dhcpuser.py is the main script that will talk to the firewall and the SQL database.

The script will extract the DHCP log from the firewall, and import it into a SQL table.
Once in the SQL table the script will then read the table and create a userID import file, and then post it to the firewall to maintain userID records. <br>
<br>
As the name of the DHCP hostname might not be the name you want to see in the LOG, you can change the name used via the WebGui. <br>
Also as you might have a number of devices that use Static IP-Addresses, the WebGui will allow you to manage them as entries so they also get pushed out to the firewall.<br>

Ideally you would set the dhcpuser script to update the firewall every 5 minutes, but that choice is up to you.

see [Crontab](/tdmakepeace/PaloAltoHomeUserID/wiki/Enable-Crontab)



[Testing options](/tdmakepeace/PaloAltoHomeUserID/wiki/Other-dhcpuser.py-options)