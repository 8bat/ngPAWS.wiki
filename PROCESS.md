**PROCESS procno.**

This powerful action transfers the attention of ngPAWS to the specified Process table number.  This sub-
process will exhibit the same features as the table which called it.  i.e. if called by Response, PAW will 
match the Verb and Noun1 of the LS against the word entries as with the main table.  Note that it is a 
true subroutine call and any exit from the new table (e.g. DONE, OK etc) will return control to the 
condact which follows the calling PROCESS action.  A sub-process can call (nest) further processes.