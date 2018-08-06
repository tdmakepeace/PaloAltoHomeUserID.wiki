PaloAltoHomeUserID has been tested to run using python >=3.5 on Ubuntu 16.04.x server.  Anything else (Ubuntu 18.04, OSX, Windows, etc. is done at the users peril)


#### Install supporting tools and pkgs for Ubuntu
```
sudo apt-get update && sudo apt-get install software-properties-common python-software-properties
sudo add-apt-repository ppa:git-core/ppa
sudo apt-get install curl git
```

#### Python 3.6
PaloAltoHomeUserID requires python3.x.  If you do not already have it installed, this will install python3.6 for you <br/>
NOTE: Some of these should already be installed.  This ensures it.  
```
sudo add-apt-repository ppa:jonathonf/python-3.6
sudo apt-get update && sudo apt-get -y install build-essential checkinstall 
sudo apt-get -y install python-dev python-setuptools python-pip python-smbus libncursesw5-dev libgdbm-dev libc6-dev zlib1g-dev libsqlite3-dev tk-dev libssl-dev openssl libffi-dev python3.5-dev libmysqlclient-dev python3-pip
sudo apt-get -y install python3.6
```

# NEED TO FIX THE FOLLOWING
pip3 install cryptography <br>
pip3 install flask <br>
pip3 install pymysql <br>
pip3 install flask-mysqldb <br>
pip3 install flask-wtf <br>


#### NOTE: The following is done in the home directory of the user that is going to run/manage PaloAltoHomeUserID.  All instructions after this step (tuning, configuration, troubleshooting) will refer to that directory with an assumption that YOU know where it is.  
### 1. Clone repo
```git clone https://www.github.com/tdmakepeace/PaloAltoHomeUserID.git```
<br/><br/>
### 2. Change into repo directory
```cd PaloAltoHomeUserID```
<br/><br/>
### 3. Create python 3.6 virtualenv
```python3.6 -m venv env```
<br/><br/>
### 4. Activate virtualenv
```source env/bin/activate```
<br/><br/>
### 5. Download required libraries
```pip install -r requirements.txt```
<br/><br/>
### 6. Deactivate the virutalenv (we will return to it later)
```deactivate```
<br/><br/>

### Next, you will need to [configure PaloAltoHomeUserID](https://github.com/tdmakepeace/PaloAltoHomeUserID/wiki/Configuring)
