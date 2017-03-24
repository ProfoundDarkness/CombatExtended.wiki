Meant to be a listing of what aspects of this project I'm looking to work on next...
* Fix poor performance regarding the new generic defs on the UI (They are REALLY slow).
* Sort loadouts when displayed for users (UI only sort).
* Add an auto-reload mechanic to Loadout JobGiver.

    Concept is that if a pawn's weapon has ammo that they have a loadout defined for they will automatically reload assuming their inventory contains that ammo.

    If a gun's current ammo doesn't have a loadout but there is ammo for that gun with a loadout the gun will be loaded with the apt ammo automatically.  This will cause the ammo without a loadout to be removed from the gun and dropped.
* Look at having the inventory dictionary cached rather than generated every time pickup/drop.

    Probably cheaper or equal cost to clone a dictionary than to make it each time... might not be worth it.
* Create new loadout based on a pawn's storage state (equipment, inventory).  Karim had the idea of putting the button that does this in the Gear tab.  Probably on the same vertical level as the word Inventory (right below Apparel).
* Figure out the SK auto ammo pickup by pawns with empty loadouts, try to get it to use Generic Ammo LoadoutSlot.
