Working on list:
* Nothing special atm.

Stuff I'm thinking about/planning to work on.
* Fix poor performance regarding the new generic defs on the UI (They are REALLY slow).
* Sort list of Loadouts when displayed for users (UI only sort).  Default (Nothing) first.
* Have ammo added via the Gun's hover menu automatically add enough for a clip like how Generic Ammo works atm.
* Add an auto-reload mechanic to Loadout JobGiver.

    Concept is that if a pawn's weapon has ammo that they have a loadout defined for they will automatically reload assuming their inventory contains that ammo.

    If a gun's current ammo doesn't have a loadout but there is ammo for that gun with a loadout the gun will be loaded with the apt ammo automatically.  This will cause the ammo without a loadout to be removed from the gun and dropped.
* Look at having the inventory dictionary cached rather than generated every time pickup/drop runs.

    Since the pickup and drop code are destructive to said Dictionary would need to copy it for each use.  Unknown cost to clone a dictionary vs inventory size enumeration each time... might not be worth it.
* Create new loadout based on a pawn's storage state (equipment, inventory).  Karim had the idea of putting the button that does this in the Gear tab.  Probably on the same vertical level as the word Inventory (right below Apparel).
* Figure out the SK auto ammo pickup by pawns with empty loadouts, try to get it to use Generic Ammo LoadoutSlot which aims to pickup/keep ready x clips worth of ammo for their equipped gun.
