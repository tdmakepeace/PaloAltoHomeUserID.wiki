### Once you have python 3, the repo and the virtualenv installed, execute the following to set up the environment

First, you need to run the "setup" to set the variables 

```
 python ./dhcpuserid.py setup
```
- the firewall admin details are not stored, they are just used to create the API key.
- all the questions are self explainatory as you go throught the process.
- if you have multiple DHCP interfaces, you can lock it down to one interface or set it to all.

Secondly, run "dbsetup" to create the table.
```
python ./dhcpuserid.py dbsetup
```
- creates the table to be used for storing the IP records in.  Expects the database to exist, and is the name you provided it during the setup.


Now you are able to [RUN](/tdmakepeace/PaloAltoHomeUserID/wiki/Running) PaloAltoHomeUserID