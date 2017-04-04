Done (in -- branch):
N/A

Working on list:
N/A

Stuff I'm thinking about/planning to work on.
* Figure out the SK auto ammo pickup by pawns with empty loadouts, try to get it to use Generic Ammo LoadoutSlot which aims to pickup/keep ready x clips worth of ammo for their equipped gun.
    * Probably some sort of super generic (initially not exposed to the end user but eventually?) which finds all ammo using weapons in the pawn's inventory and picking up x clips (or in the case of bows, x amount of ammo).
* Look at having the inventory dictionary cached rather than generated every time pickup/drop runs.

    Since the pickup and drop code are destructive to said Dictionary would need to copy it for each use.  Unknown cost to clone a dictionary vs inventory size enumeration each time... might not be worth it.

Next up list:
N/A