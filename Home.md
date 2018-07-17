# PaloAltoHomeUserID

The following is the user guide for the tool
--------------------------------------------
I have written the tool to be able to manage the UserID data for a home FW or SOHO deployment.<br>
 <br>
There are a number of dependency for getting the tool to work. <br>
<br>
Firstly the tool will require access to a MySQL database.<br>
It has been written for Python3+ and requires the following modules. <br>
pip install flask <br>
pip install pymysql <br>
pip install flask-mysqldb <br>
pip install flask-wtf <br>
<br>

See the wiki for more details.


Once the dependency are installed, you can clone the git repo, and run the two main scripts.

	[dhcpuser.py](/tdmakepeace/PaloAltoHomeUserID/wiki/Setup-dhcpuser.py)
	[WebGui.py](/tdmakepeace/PaloAltoHomeUserID/wiki/Setup-WebGui.py)
