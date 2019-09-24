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

## WHAT IS A COURSEPOINT NOTE AND WHY WOULD I WANT TO REMOVE IT?
Notes are an option field in CoursePoints.  For most CoursePoints, the note will probably be blank.  But course designers, or the software, can add notes to CoursePoints.  The can range in length from a few words to a few paragraphs or even pages of text.  Usually they give some explanation about the CoursePoint--perhaps it is a point of interest, a monument, or has some history behind it.  Perhaps the route designer wants to give some special detailed instruction such as "This right turn is difficult to spot because it is into an alley nearly hidden by bushes."

Removing CoursePoint Notes will reduce the .tcx file size by a little or, perhaps, a lot depending on how many notes there are.

Some devices are not capable of displaying notes. In that case, you can strip them out, saving file size.

## WHAT ARE GENERIC COURSEPOINTS AND WHY WOULD I WANT TO CLEAN THEM?
Most CoursePoints are standard directions such as "Left Turn" "Right Turn" "Straight ahead" and so on.

However, one type is designed to allow for customized directions, instructions, or information to be included in the course and this is called a "Generic" CoursePoint.

For example, Generic CoursePoints may be inserted to alert riders that a Rest Stop is coming soon, or to give an alert tha some Point of Interest is nearby.

Some devices cannot handle or display Generic CoursePoints.  For some devices, the Generic CoursePoints may cause the device to malfunction.

If either of those are the case, TCXPrune can remove the Generic CoursePoints, which will save some file size and (perhaps) save some device malfunctions.  Do be aware that the information in the Generic Coursepoints will be lost and not displayed on your device, if it is stripped--and the route designer may have included Generic CoursePoints because the information in them is important!  

However, if you determine that your device cannot display Generic CoursePoints then removing them saves some file size while making no difference how the route is displayed on that device.

## WHAT TYPE OF TCX FILES ARE SUPPORTED
VPrune is specifically designed process .tcx files created with RideWithGPS and create .tcx files that will work with Lezyne GPS devices, which often have problems when .tcx files are too large or have too many turns. 

It may be useful for .tcx files created by other sources and for other GPS devices as well, for those same purposes. You can try it and see how it works.  However, .tcx files do vary in format and so the output may not be usable by some devices.