A .tcx file consists of a long list of **Trackpoints** and **CoursePoints**. The files are plain text--open one up in a text editor and take a look.  You can see long lists of data for both Trackpoints and CoursePoints.

**Trackpoints** are the most numerous. They are used to draw the detailed route, showing every twist and turn. 

There are many fewer **CoursePoints**, because those points are only the places where you get the "turn-by-turn" instructions.

With too few Trackpoints the route becomes "jaggy" and doesn't follow roads or trails exactly.  With too many Trackpoints the file may be too large to upload to your GPS device.

## HOW TCXPRUN REMOVES TRACKPOINTS
In remove Trackpoints, vprune simply deletes points randomly. It does not attempt to use an optimizing algorithm. This seems to work well enough with RideWithGPS style .tcx files--as long as you don't remove too many points.

Every CoursePoint (ie, point with turn-by-turn direction) must have an corresponding Trackpoint. So Trackpoints that correspond to spots with a turn-by-turn direction are never removed.

Via the GUI screen or the command line option, you can specify --percent to remove a percentage of Trackpoints.  So, for example, --percent 100 will leave all Trackpoints in place, while --percent 0 will remove all Trackpoints except those corresponding to a turn (remember, those can't be removed or the file won't work any more).

## HOW TCXPRUNE CAN SPLIT THE FILE
VPrune can also, optionally, split the file into several segments.  This allows the resulting files to be smaller and have better fidelity on the map.

Splitting the route also splits CoursePoints (with turn-by-turn directions) appropriately among the files, meaning that each of these files has far fewer CoursePoints than the original. Many GPS devices have trouble processing .tcx files with too many CoursePoints, so splitting the file into several smaller files is the best way to preserve the turn-by-turn instructions while still allowing these files to work correctly with these devices.

When the file is split into several files, each file overlaps the other by four turns (four CoursePoints/turn directions) by default. So when you you are getting close to the end of one file you can choose a convenient point with 0-4 turns left to upload you next file.  The number of turns to overlap is settable via the window or command line argument.

By default, output files are named vp_INPUTFILE (if one outputfile) or vp_1_INPUTFILE, vp_2_INPUTFILE, etc, if more than one. You can change the file prefix as desired.

## CLEANING COURSEPOINT NOTES AND GENERIC COURSEPOINTS
VPrune can also, optionally, clean CoursePoint Notes and/or Generic CoursePoints. This reduces file size, and these features may cause problems with some GPS devices or simply be useless (never displayed) in others.

## WHAT TYPE OF TCX FILES ARE SUPPORTED
VPrune is specifically designed process .tcx files created with RideWithGPS and create .tcx files that will work with Lezyne GPS devices, which often have problems when .tcx files are too large or have too many turns. 

It may be useful for .tcx files created by other sources and for other GPS devices as well, for those same purposes. You can try it and see how it works.  However, .tcx files do vary in format and so the output may not be usable by some devices.