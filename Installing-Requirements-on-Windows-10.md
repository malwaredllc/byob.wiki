# Package Installation

### 1. Make sure Python is installed
* Follow the [Python setup guide](https://github.com/malwaredllc/byob/wiki/Python-Setup-on-Windows-10) for Windows 10.

### 2. Run setup.py
* In a terminal navigate to your BYOB folder (ex. `cd Desktop/byob-master/byob`)
* Run `python setup.py`
* Enter password if prompted (it may need to run in sudo mode to install Python packages depending on your configuration)

### 3. If you are still missing packages after running setup.py, manually install requirements.txt
* In a terminal navigate to your BYOB folder (ex. `cd Desktop/byob-master/byob`)
* Run `python -m pip install requirements.txt`
* If prompted, install any needed packages using pip (ex. `python pip install colorama`)

