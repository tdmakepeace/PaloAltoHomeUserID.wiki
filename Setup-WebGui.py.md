To run the GUI on you local IP i recommend a static IP.<br>
<br>
To allow it to run as a back ground service.<br>
<br>
tmux new-session -s palohome<br>
python3 -m venv env <br>
export FLASK_APP=WebGui.py<br>
python3 -m flask run --host=<Host-ip> --port=5000<br>
