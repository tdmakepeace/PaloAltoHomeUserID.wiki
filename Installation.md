Based on a vanilla Ubuntu 16.04 server install. The following steps can be taken to set up the tool.


sudo apt-get install python3.5-dev libmysqlclient-dev <br>
sudo apt-get install build-essential libssl-dev libffi-dev python-dev <br>
sudo apt-get install python3-venv <br>
sudo apt-get install python3-pip <br>
<br>
pip3 install cryptography <br>
pip3 install flask <br>
pip3 install pymysql <br>
pip3 install flask-mysqldb <br>
pip3 install flask-wtf <br>

Once the dependency are installed, you can clone the git repo, and run the two main scripts.

	[dhcpuser.py](/tdmakepeace/PaloAltoHomeUserID/wiki/Setup-dhcpuser.py)
	[WebGui.py](/tdmakepeace/PaloAltoHomeUserID/wiki/Setup-WebGui.py)