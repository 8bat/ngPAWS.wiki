### The flags

Sometimes in a game/story we need to know if something has already happened. For instance, if we are at a dragon's lair we won't see the same if the dragon is dead or alive. Flags allow us to save those states.

A flag us like a box, where we can put a ball with a number on it. At the beginning all flags contain "0" ball, but we can replace it with some other at any time. 

There are 256 flags, from flag 0 to flag 255, though ngPAWS uses some of them for its own tasks (see [systems flags](system flags)). 

So if we kill the dragon we could use flag 255 to mark that we have already done it, so when we enter his lair we can see his corpse, or so we can go to the castle to claim the reward for killing him.

How can we do it? We will just replace the "0" ball sith the "1" ball in the box (flag) 255. That way, later we can check if the ball "1" is inside the flag 255 to determine if the dragon is dead.

Let's see this code:

```
KILL DRAGON
 AT LDragonsLair
 CARRIED oSword
 WRITELN "You kill the dragon with your sword."
 DONE
```

As you can see it checks we are at the proper place (AT lDragonsLair),that we carry the sword (CARRIED oSword) and then we write the text about killing the dragon. But what happens if after killing the dragon player writes "KILL DRAGON" again? As there is no control about dragon's death, you can kill him again and again.

Let's have a look at this improvement:

```
KILL DRAGON
 AT LDragonsLair
 CARRIED oSword
 ZERO 255
 WRITELN "You kill the dragon with your sword."
 LET 255 1
 DONE
```
Now before killing the dragon we check if flag 255 contains the "0" ball (ZERO 255) and only in that case we can kill the dragon. Just after writing the text we put "1" ball inside box (flag) 255, so if player tries to kill him again, will be blocked by that "ZERO 255", that will fail as the "1" ball is in there.

If in definitions section we define the flag using `#define flg fDragonIsDead 255` our code looks even better

```
KILL DRAGON
 AT LDragonsLair
 CARRIED oSword
 ZERO fDragonIsDead
 WRITELN "You kill the dragon with your sword."
 LET fDragonIsDead 1
 DONE
```

Also, if we go now to the castle we can claim the reward, only if we have killed the dragon:

```
CLAIM REWARD
 AT lCastle
 NOTZERO fDragonIsDead
 WRITELN "The sheriff gives you 1000 gold coins."
 DONE
```

In this case we check using NOTZERO, that will only succeed if the ball "0" is NOT in the box (flag) fDragonIsDead.

On the other hand, this sample has a similar problem: as we don't check if the reward has been given to us already, we can claim it again and again.  We can use another flag, #254 for instance, to determine if the reward has been claimed, so if we put this in the definitions section `#define flg 254 fRewardClaimed` we could do this:

```
CLAIM REWARD
 AT lCastle
 NOTZERO fDragonIsDead
 ZERO fRewardClaimed
 WRITELN "The sheriff gives you 1000 gold coins."
 SET fRewardClaimed
 DONE
```

In this case we have used SET instead of LET. SET is an action that puts the "255" ball inside the flag, so it's a shortcut for `LET fRewardClaimed 255`. As we don't really mind what "ball" (value) we put into the box (flag), whereas is not "0", SET is easier to use than LET.

### Counting items

Sometimes we need to know how many of a given item we are carrying (i.e how many gold coins). We can use a flag for that as well:  let's `define flg fCoins 253` and then we can do:

```
COUNT COINS
 WRITE "You're carrying "
 PRINT fCoins
 WRITELN " gold coins."
 DONE
```

and the value(ball) in flag 253 (fCoins) will be printed at the PRINT order. If we have previously done  `LET fCoins 10` somewhere this message will be shown as "You're carrying 10 gold coins."

We can add some value to the value of flag using [PLUS](PLUS) or decrement the value using [MINUS](MINUS), etc. (see [flags actions](Flags actions)). That way we can simulate how the player earns, spends, loses, etc. gold coins. For instance, when claiming the reward we could do: 

```
CLAIM REWARD
 AT lCastle
 NOTZERO fDragonIsDead
 ZERO fRewardClaimed
 WRITELN "The sheriff gives you 1000 gold coins."
 SET fRewardClaimed
 PLUS fCoins 1000
 DONE
```
