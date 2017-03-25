[[ ← Previous topic: Directory Naming Conventions | Directory Naming Conventions ]]  | [[Next topic: Common Variable Names → | Common Variable Names ]]

Argus measurement capabilities require good control of time and space.  While spatial control and image geometry solution occupies a lot of research focus, understanding time standards is also very important.  Argus must be accurate to small fractions of a second in order to be synchronous with other instruments and must be organized in a way that works for decades over multiple time zones.

Common time standards might be local time, matlab's datenum, and epoch time.

The time standard adopted by the CIL has been epoch time, the number of seconds past 12:00 am, January 1, 1970, in the GMT time zone.  For example epoch time 1424646004 corresponds to 23:00:04, 22 Feb, 2015 GMT.  This was adopted from the Unix community and is a broadly accepted standard.  There are several reasons for this choice.  
* Stations are operated across multiple time zones or may be controlled by a computer in a different time zone than the station,
* the choice of time standard should not change for daylight savings time.  GMT is always GMT
* epoch time values currently have 10 digits, so can be conveniently used as an integer in CIL file naming conventions and is, in fact, a key to many time search functions in CIL routines.  Datenum expresses fractional days and could not be as easily incorporated in file naming algorithms.

That said, epoch time is often inconvenient for matlab analysis and display.  Thus routines are supplied to convert to and from datenum.  These are epoch2Matlab and matlab2Epoch.

[[ ← Previous topic: Directory Naming Conventions | Directory Naming Conventions ]]  | [[Next topic: Common Variable Names → | Common Variable Names ]]
