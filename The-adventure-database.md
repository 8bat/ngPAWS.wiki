To create your own world you will have to define several details about it:

* Which locations will conform your world: a location may be a room, or a zone in he fields, a bank of a river or the top of a mountain. There is no limit in the size of a room, it's up to you to decide what will be a room.

* How those locations are connected. It's common in text adventure to use compass directions to join different locations, but you can redefine that if you want.

* Which objects will the user be able to handle. Please notice that scenery objects such as a table or a sofa are not considered objects in the sense ngPAWS considers objects, as they cannot be taken, drop, etc. You can also define some details about those objects, like where they are when the game start, their weigth, and if they have some features as producing light (a lantern), being wearable (a hat), containers (a chest) or even container/wearables (a backpack).

* Which non player characters will be in your game (if any). ngPAWS consider NPCs as objects, in fact an NPC is just an object with a special attribute set, but NPC-objects are treated in a different way by the standard responses (i.e. default response ofr taking them is "I don't think they would like it.".

* Which words will be understood by ngPAWS: though ngpaws contain a list of most common verbs, it's a up to you to add vocabulary for the rest of the elements of the game, or for speciall actions that are not that common. For instance if you add a sofa to your game, you will need to add the noun "sofa" so the player can refer to it. Also, if you need the player to resurrect dead corpses (cause he/she is some kind of necromancer) you will have to add the verb "resurrect" as it's not included by default.

* Responses: finally, you will have to add responses for all the orders the player may be typing. As in many cases the response will depend on current situation (is not the same response for THROW KNIFE if you have the knife or not) there are a series of what we call [condacts](condacts) that will help you check that and give a different response in each case.

[[Go to next chapter: The start database|The start database]]