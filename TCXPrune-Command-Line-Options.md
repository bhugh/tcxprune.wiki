The instructions below detail how to give commands to TCXPrune when using it on the command line, and what each option does.

## COMMAND LINE USAGE EXAMPLES
  vprune INPUTFILE - ie, run with default settings, will clean Notes from entries, split the files, and eliminate Trackpoints as needed to create a series of files that should upload/run OK with a Lezyne GPS device
  vprune routefile.tcx
  vprune --maxturns 100 --maxpoints 1000 --cleancourse --nocleannotes routefile.tcx
  vprune --maxturns 60 --maxpoints 400 --prefix new_ routefile.tcx 
  vprune --split 6 --maxpoints 750 routefile.tcx                                 
  vprune --percent 50 routefile.tcx   

## COMMAND LINE USAGE
  vprune [options] [INPUTFILE]
  vprune -h
  vprune --help    

## EXPLANATION OF COMMAND LINE OPTIONS
  INPUTFILE         .TCX input filename.  If none supplied on command line a GUI window will pop up to ask you to find the file.
  -h --help     Show detailed help text (similar to this page).

  --maxturns <max # of turns/CoursePoints before file is split>  [Default: --maxturns 80]
  --split <# of files to split into>                             [Specify --maxturns OR --split, not both]

  --overlap_num <# of turns to overlap when splitting files>

  --maxpoints <# of Trackpoints in each output file>      [Default: --maxpoints 500]
  --percent <pct 0-100 of Trackpoints to retain>          [Specify --maxpoints OR --percent, not both]

  --cleancourse   Strip all Generic CoursePoints.      [Default: No cleancourse]
  --nocleannotes  Do not eliminate all Notes in CoursePoints. [Default: Eliminate all Notes]
  --trimnotes     Trim notes to 32 characters and remove any potentially troublesome characters (also forces --nocleannotes)

  --prefix <string>   Prefix output files with this string [Default: vp_]
  
  --gui               Force GUI mode
  --webgui            Force WebGUI mode (access via web browser at URL localhost:8081)  
  
      