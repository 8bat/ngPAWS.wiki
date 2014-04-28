This is the way ngPAWS works, see below for a diagram where you can see it more visually:

1. The location is described
2. The process 1 is run
3. Player orders are requested until a valid order is received
4. A logic sentence (LS) is built and the runtime checks for it in the response table
5. If it's found it runs commands until DONE is found. Then runs process 2 and goes back to point 3. If DESC is found instead, then it goes to point 1 (DESC is a condact similar to DONE but forces location to be described again)
6. If it's not found in the response table, then the connections table is checked, if there is a match, the player is moved to the new location and DESC is executed (so again we go to point 1).
7. If there is not a match for connections table either, then the "I can't do that" message is printed, process 2 is executed (process 2 runs no matter what player types) and back to point 3.


![ngPAWS main loop](http://www.ngpaws.com/wikires/ngpawsloop.png?1)


[Go to next chapter: The screen layout] (The screen layout)