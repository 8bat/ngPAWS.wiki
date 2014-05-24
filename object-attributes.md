**The standard object attributes (inherited from PAWS) are:**

* aLight (object produces light)
* aWear (object is wearable)
* aContainer (object can contain other objects)

**Superglus introduced the aNPC attribute:**

* aNPC (object is actually an NPC)

**ngPAWS introduces several more attributes**:

* aConcealed (object is hidden, so it won't be listed by LISTAT, LISTOBJ or LISTNPC, but all other condacts as PRESENT or ABSENT will detect it)
* aEdible (object is edible, can be eaten)
* aStatic (object is part of the room and cannot be taken or moved)
* aEnterable (player can enter the object, i.e. entering a big cauldron)
* aFemale (object is female, this will affect start database messages)
* aLockable (object is lockable, used by the english start database but not by the spanish)
* aLocked (object is locked, usually used together with aLockable)
* aMale (object male, this will affect start database messages)
* aNeuter (object is neuter, this will affect start database messages)
* aOpenable (object can be opened/closed, i.e. a box)
* aOpen (object is open, usually used together with aOpenable)
* aPluralName (object is plural, this will affect start database messages)
* aTransparent (player can see through object, if container, contents can be seen)
* aScenery (like aStatic, but the object is not even listed when listing objects in the room)
* aSupporter (object is a supporter, can have other object on top)
* aSwitchable (object is switchable)
* aOn (object is switched on, usually used together with aSwitchable)
* aDrinkable (object is drinkable)


Please notice tha is important to define gender and number of objects, in order to get the proper pronouns used (him/her/it/them) in start database messages. For spanish, it's used to replace the articles properly, so "una antorcha" becomes "la antorcha" when response is "coges la antorcha".


