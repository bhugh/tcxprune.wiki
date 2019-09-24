You can run VPrune on your Android device.  You first set up Termux, a terminal/command line app. Then you set up Python within Termux.  Then run VPrune via the command line with python--and access the VPrune GUI via your web browser _or_ simply run it as a command line app.

Once you have it set up, it's quite easy and quick to use.

The advantage of this method is that you can split, prune, and trim .tcx files anywhere, on the road, in remote locations, even if you have no internet connection, simply using TCXPrune on your Android device.

### Using these instructions to get TCXPrune running TCXPrune in other Unix environments
Termux under Android is a Unix environment.  So the following instructions, perhaps with some variation, may be useful for running TXCPrune under any Unix or Unix-like environment (MacOS, etc). 

The main difference will be this: Under Termux, only the Web GUI will operate.  Under most Unix systems, the normal GUI will work (along with the Web GUI _and_ the command line options - all will work and you can choose which to use).

## Step by step instructions for installing and running TCXPrune on an Android device
 
 1. Install [Termux](https://termux.com/) from the [Play Store](https://play.google.com/store/apps/details?id=com.termux&hl=en) or [F-Droid](https://f-droid.org/packages/com.termux/)

 2. Start Termux and enter the Termux command line. Install the following needed packages from the Termux command line:
 
      `pkg install python`     - to install python

      `pkg install clang`      - install c language      

      `pkg install libxml2 libxslt` - install xml libraries
 
Some of the above commands may take a few minutes to complete--or even more than a few minutes, if your device is a bit underpowered.
    
**Possible problems:** Later in the install, you may encounter issues installing the lxml python library (see below).  If you do, it is likely because of issues installing the libmxl2, libxslt, or related packages.  [This page on the Termux discussion boards](https://github.com/termux/termux-packages/issues/3793) seems to have latest discussion & info on this issue.
    
3. Once python is installed you can use pip to install the usual packages (as explained on the "Run under Python" page):
 
      `pip install docopt`

      `pip install lxml==4.4.1`

      `pip install PYSimpleGUI==4.2.0`

      `pip install PYSimpleGUIWeb==0.28.1`
         
4. You'll want access to your Android file system.  Here is how:
 
 A. Visit Android Settings, go to Apps/Termux/Permissions, and give Termux permission to access "Storage"
     
 B. Within Termux, issue this command at the command line:
     
      `termux-setup-storage` 
      
 C. More details here: https://wiki.termux.com/wiki/FAQ
     
5. Now copy _vprune.py_ and the file you want to prune into the same directory on the Android device. Let's assume this directory is _download_ - the normal Android download directory.  Usually within Termux this will be seen as _/sdcard/download_ - though this may vary on your particular device.  The examples below assume _vprune.py_ and the TCX file you wish to edit, called _sample.tcx_, are both in that directory.
 
You have two choices for running vprune:
 
 A. Run at the Termux command line: 
 
      `cd /sdcard/download`

      `python vprune.py sample.tcx`
     
See "Command Line Usage Examples" below for more options.
    
 B.  Run in the web GUI:
 
      `cd /sdcard/download`

      `python vprune.py`
     
VPrune will start, should indicate the Web GUI is engaged, and print instructions for accessing it.
     
Now switch out of Termux (leaving it running) and start your Android device's web browser.  in your web browser, navigate to this URL:
           
      `localhost:8081`
     
When that web page loads, you should see the VPrune GUI.  Choose your options, enter the name of the file to process under "Choose the Document", and press "Process File".
     
## Notes about the Web GUI
- VPrune looks in the directory where it is started for the .tcx file.  This is true even if you are operating TCXPrune via the Web GUI. So . . . if you start with vprune.py and the sample.tcx file in the same directory it is much easier and you won't have to type long directory names.

- Unfortunately in the Web GUI version the "Browse" button does not work (yet), so you cannot click a few buttons and select the desired file from a list. Instead, you must manually type the filename--and the directory name or full path to the file, if it is not in the same directory where you started _vprune.py_.