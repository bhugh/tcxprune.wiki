If you are using the GUI or WebGUI version of TCXPrune, when you run TCXPrune you will see an options page similar to this:
![](https://user-images.githubusercontent.com/2321668/63480757-aff8e000-c458-11e9-913b-3a2edda90dc4.png)

## Explanation of Options

### Split the File Options

If you want to split your file into 2 or more smaller files, you can use one of these options:

** * Max Turns:** If chosen, the file will be split into several files. Each file will have_at most_ the number of turns indicated here. A "turn" is a directional instruction such as "Turn Left," "Turn Right," or "Go Straight."

In the .tcx files these "turns" are technically called "CoursePoints".  Many less-capable GPX devices have a maximum number of CoursePoints they can reliably handle--perhaps 80, 100, or 200.  If you know that number for your device, you can enter it here to ensure that the split files are always small enough for your device to handle.

** * Use File Split #:** If chosen, will split the .tcx file into X new files.

If you don't want to split the file, just choose File Split with 1 file.

** * Overlap split files by:** New .tcx files will overlap by this number of turns.  If you overlap by, say 4 or 5 turns that gives you the opportunity to stop and load the new .tcx file at an opportune time when you are getting near the end of the previous .tcx file.

If you overlap but just 1 turn, the new file will pick up exactly where the previous file ended.

### Reduce Trackpoints
Most .tcx files will have hundreds to many thousands of Trackpoints, plotting every twist and turn of the road or trail in great detail. Usually you can reduce the amount of Trackpoints by 25%, 50%, or perhaps even 90% without much loss of fidelity.

Choose one of these options for reducing the number of Trackpoints in your .tcx file:

** * Use Max Trackpoints**: Many devices will have a maximum number of Trackpoints they can comfortably handle--perhaps 500, 1000, 2000, or 5000. If you know this number for your device, you can set it here to ensure that the new .tcx files never exceed this amount.

** * Use Percentage of Trackpoints**: Here you can choose the percentage of Trackpoints to retain. You will have to determine an appropriate percentage based on how your .tcx file is generated and the capabilities of your GPS device--balanced against the mapping accuracy you need.

With many .tcx files, if you retain 50% or 75% of the Trackpoints, you may not be able to tell much difference in the output file--except that the size is reduced by 25-50%.

On the other hand, if you have a long and detailed route and retain only 10% of Trackpoints, the resulting route as drawn is likely to be very jagged and diverge significantly from the intended path.

**File Prefix**: These characters will be added to the beginning of the filename.  If you device lists routes in alphabetic order, you can strategically choose the prefix so that you can keep your split .tcx files grouped together on the device and easily find them.

## Clean the output files

** * Strip all "Generic" CoursePoints:** CoursePoints are turn directions (left, right, straight, etc) and "Generic" CoursePoints are custom turn directions or points of interest added by route designers.  Some devices cannot properly handle or display these. In those cases, you can remove them so as to reduce file size.

** * Remove or Trime Notes:** CoursePoints can have Notes, added by the route designer to give more details or (for example) detailed information about a Point of Interest.  Some devices cannot display Notes, or can only display a few characters.  In those cases you can eliminate or trim Notes so as to save on file size.

## Choose the document
  
** * Input filename:** TCXPrune should be able to process any .tcx file.  Just click **Browse** and navigate to the file you wish to process.  Output files will be placed in the same directory and will have a prefix added.  (The prefix can be specified above.)

**NOTE:** The "Browse" function is not yet working in the Web GUI version of TCXPrune.  If you are using a Web GUI, you will need to type the _path_ (relative to the directory vprune.py started in) and _filename_ of the file you would like to process.  **WebGUI Pro tip #1:** Start vprune.py in the same directory as the .tcx file you wish to process. **WebGUI Pro tip #2:** Rename the .tcx file to something short and sweet, such as "lakeroute.tcx" - easier to type and less opportunity for typos.