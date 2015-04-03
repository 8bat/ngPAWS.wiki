** ASK "question" "options" flagno **

ASK shows the text questions and wait for a key press until the key pressed is in the options string, then changes the value of flagno to the position in the options string where the key pressed is. First position in the options string is position 0.

Example:

```
ASK "Do you want to go back (B), up (U) or kill the orc(K)? " "BUK" 100
```

When executed, the game will stop until the player presses "B", "U" or "K". If player presses B flag 100 will be set to 0, if he/she presses U it will be set to 1 and if the key pressed is K, the flag will be set to 2.