If you are running TCXPrune under Windows, you can simply download and run `vprune.exe` - no need to install or run anything else.

However, you can also run vprune.py under Python. Detailed instructions are below.

## Why would I want to run vprune.py under Python?
* If you want to run vprune on any platform besides Windows.  Running under Python, vprune.py will run on:
  * MacOS
  * Every possible flavor of Unix or Linux
  * Android under Termux (see separate, detailed instructions)
  * (Perhaps?) iOS with Pythonista (not tested, but theoretically possible)
  * Any other platform where Python runs
* If you want to hack or customize vprune.py to your liking
* Because you like Python

## INSTALLING PYTHON AND VPRUNE.PY UNDER PYTHON
Installation steps:

**1. Install Python 3 (3.7+ preferred)** from https://www.python.org/downloads/

**2. After a fresh Python install, you need to install a few needed libraries.** At the command line or console enter these commands in sequence:
    
`pip install docopt`

`pip install lxml==4.4.1`

`pip install PYSimpleGUI==4.2.0`

`pip install PYSimpleGUIWeb==0.28.1`

The first two libraries are needed for all versions.  The second two are needed to run the windowed GUI and web GUI versions, respectively.

Instead of the above commands, you can simply run:

`pip install -r requirements.txt`

_requirements.txt_ is a file included in the vprune distribution.

**Troubleshooting:** If some or all of the _pip_ command above do not complete or give an error, it is probably because you do not have the required packages installed on your device or as part of your Python install.  You may need to use commands such as _pkg install libxml2_ to install the needed packages.

See some troubleshooting tips on the Install on Android/Termux page.

**3. Depending on your operating system, you may be able to double-click vprune.py to run it.** If you do this it will try to start in GUI mode, if that is possible.  

Otherwise at the command line or console type:

`python vprune.py`

Depending on your system setup, you may need to use one of these commands instead:

`python 3 vprune.py`

`py3 vprune.py`

`py vprune.py`

**4. With those commands, VPrune will run in the windowed version. If you would rather use the command line/console version, just add the command line parameters described below.** Example:

`vprune.py mygpsfile.tcx`

`vprune.py --help`

Depending on your system, you may need to add 'python' to the start of the commands, like this:

`.\vprune.py mygpsfile.tcx`  (Assuming you are in the same directory as vprune.py)

`python vprune.py mygpsfile.tcx`

`python vprune.py --help`