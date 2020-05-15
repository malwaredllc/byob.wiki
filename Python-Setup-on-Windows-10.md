# Installing Python and PIP
* Install Python if you haven't already from the official downloads page [here](https://www.python.org/downloads/)<br>
(This software was written with Python 2.7, and it is recommended to use one of the Python 2.7 releases)<br>
### 1. Add your Python root and scripts folder to your windows environment variables<br>
* Open the System Properties window (Search "View advanced system settings" in the windows start menu)<br><br>
![View advanced system settings](https://github.com/akeithx/Images/blob/master/advanced%20system.PNG)<br><br>
* Select Environment Variables<br><br>
![View advanced system settings](https://github.com/akeithx/Images/blob/master/System%20Properties.PNG)<br><br>
* Highlight "Path" in the bottom system variables tab, and click edit<br><br>
![Variables](https://github.com/akeithx/Images/blob/master/Variables.PNG)<br><br>
* Click "New" and enter the path to your Python root directory, then hit "OK". Do this again, but with the script folder inside your Python root folder<br><br>
![Path](https://github.com/akeithx/Images/blob/master/path.PNG)<br><br>
* Highlight "PATHEXT" and click "Edit". You will see a long list of extensions separated by semicolons. Add ";.PY" to the end of the list to add the python extension to windows.<br><br>
![Path](https://github.com/akeithx/Images/blob/master/Pathext.PNG)
### 2. Install PIP (Python Installation Package)<br>
PIP is needed to install the packages required to create a client file and to run the server. We will be installing it with the file found [here](https://bootstrap.pypa.io/get-pip.py)
* Open up a command prompt and navigate to the directory where get-pip.py is located using "cd your/path/here"<br>
* Run "python get-pip.py"




