NOTE: make sure you are in the previously installed/configured virtualenv - see [Installation](/tdmakepeace/PaloAltoHomeUserID/wiki/Installation) for instructions if you need them <br>
##### To start run the dhcp collector - [dhcpuserid.py](/tdmakepeace/PaloAltoHomeUserID/wiki/Setup-dhcpuserid.py):
```
python ./dhcpuserid.py
```

##### To start the web UI - [WebGui.py](/tdmakepeace/PaloAltoHomeUserID/wiki/Setup-WebGui.py):
```
python ./WebGui.py
```

Once the WebGui is up and running you should something similar to this:
```python
* Serving Flask app "WebGui" (lazy loading)
* Environment: production
   WARNING: Do not use the development server in a production environment.
   Use a production WSGI server instead.
* Debug mode: on
* Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
* Restarting with stat
* Debugger is active!
* Debugger PIN: 186-983-504
```

You can now point your browser at http://127.0.0.1:5000/ and start to use PaloAltoHomeUserID 
