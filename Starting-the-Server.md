# server.py
* Open up a terminal, or command prompt, and navigate to your BYOB folder (ex. "cd desktop/byob-master/byob")<br><br>
* The syntax is "python server.py --host YourIp --port YourPort"<br><br>
* A simple command to start the server would be "python server.py 192.168.1.1 --port 8080" where our external ip address is 192.168.1.1 and the port we wish to use is 8080<br>
* **The port used to start the server and the port used to generate the payload must match**


### Arguments
* "**--help**" Shows a help message and exits (ex. "python server.py 192.168.1.1 --port 8080")

* "**--host**" assigns an External IP Address to the server. (ex. "python server.py --host 192.168.1.1 --port 8080")

* "**--port**" assigns a certain port to the server. Must be the same as the one used to create the payload (ex. "python server.py --host 192.168.1.1 --port 8080")

* "**--database**" SQLite database (ex. "python server.py --database YourDataBaseHere --host 192.168.1.1 --port 8080")

* "**--imgur**" assigns an imgur API key (ex. "python server.py --imgur APIKeyHere --host 192.168.1.1 --port 8080")

* "**--pastebin**" Assigns a pastebin API key (ex. "python server.py --pastebin APIKeyHere --host 192.168.1.1 --port 8080 --debug")

* "**--ftp**" Creates FTP connection (ex. "python server.py --ftp hostname username password --host 192.168.1.1 --port 8080")

* "**--debug**" additional logging (ex. "python server.py --debug --host 192.168.1.1 --port 8080")

* "**--version**" show program's version number and exit (ex. "python server.py --version --host 192.168.1.1 --port 8080")