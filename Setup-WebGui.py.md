To run the GUI on you local IP i recommend a static IP.
<br>
To allow it to run as a back ground service.

tmux new-session -s palohome
python3 -m venv env 
export FLASK_APP=WebGui.py
python3 -m flask run --host=<Host-ip> --port=5000
