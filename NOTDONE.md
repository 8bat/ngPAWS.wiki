**NOTDONE**

This action jumps to the end of the process table and flags to ngPAWS that no action has been carried out.  
i.e. no more condacts or entries are considered.  A return will this be made to the previous calling 
process table or to the start point of any active [DOALL](DOALL) loop.  This will cause ngPAWS to print one of the  "I can't" messages if needed.  i.e. if no other action is carried out and no entry is present in connections for the current Verb.