**PARSE**

This action was designed to deal with speech to NPCs.  Any string (i.e. a further phrase enclosed in 
quotes [" "]) that was present in the players current phrase is converted into a LS - overwriting the 
existing LS formed originally for that phrase.  If no phrase is present or it is invalid, then ngPAWS will 
look at the next condact.  Otherwise the next entry is considered with the new LS of the speech made to 
the PSI.  Because it overwrites the current LS it must be used only in a sub-response table, the table will 
have form of:

`*	*	PARSE			; Always do this entry`
		`MESSAGE x		; "They don't understand"`
		`DONE`

`word	word	CondAct list		; Any phrase PSI understands`

`_	_	MESSAGE x		; as above or different message`

there will be two or more calling entries which will be similar to:

`	SAY	name	SAME		pos 38	; Are they here?`
			`PROCESS y		; Decode speech..`
			`DONE			; LS destroyed so always DONE.`

	`SAY	name	MESSAGE	x	; "They are not here!"`
			`DONE`