All BSV files must be of uniform column length - no ragged data! If this is required, the remaining columns must be filled in with a "NONE" character of some kind

A BSV file contains some number of smaller chunks, each one will get its own dedicated page as time goes on. For now, those chunks are:

 - [[Header]]
 - [[Data labels]] (optional)
 - [[Data]]