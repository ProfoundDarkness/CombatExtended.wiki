Done (in Loadouts_AutoReloadJob+ branch):
* Loadouts are sorted for the user with default on top.
* Addressed performance issues due to Generics, mostly in the Manage Loadouts UI.
    * Added an optimization to Ammo LoadoutGenericDef lambda.
    * Modified ManageLoadout UI to only check 1 generic for if an item satisfies it per frame (spread load over time).
    * Modified both Generic and Specific testing to break out of looking for more items if even one item is found which satisfies the request instead of gathering EVERY matching item. 
    * Ammo added via float menu "Add ammo for ..." sets a clip's worth of ammo for that gun.  Should Fall back to defaultAmmoCount if the weapon doesn't use magazines.

* Have ammo added via the Gun's hover menu automatically add enough for a clip like how Generic Ammo works atm.

Working on list:
* Had some thoughts regarding automatic unload.  We do the reload check after all drop and pickup activities.  If the inventory state were completely valid we wouldn't even need to check loadouts but we do need to since guns won't unload their not in loadout ammo automatically.    
    So the rough plan is, after drop/pickup code enumerate all CompAmmoUsers which store ammo internally on the pawn.  If gun's ammo is low look in inventory for matching ammo, if found and is enough to top off the gun's ammo execute reload.  We can do this without checking loadouts because we know the inventory itself is in a valid state, though there could be ammo there that the pawn was forced to pickup, that's OK at this stage.
    (In general)If a gun's ammo isn't in the inventory, check if that ammo has a loadout (not just HoldTracker).  If not but there is ammo in inventory which the gun can fit, perform a reload with ammo that can fill the gun's capacity (which will end up dropping ammo not in Loadout/Holdtracker).

Stuff I'm thinking about/planning to work on.
* Add an auto-reload mechanic to Loadout JobGiver.

    Concept is that if a pawn's weapon has ammo that they have a loadout defined for they will automatically reload assuming their inventory contains that ammo.

    If a gun's current ammo doesn't have a loadout but there is ammo for that gun with a loadout the gun will be loaded with the apt ammo automatically.  This will cause the ammo without a loadout to be removed from the gun and dropped.
* Look at having the inventory dictionary cached rather than generated every time pickup/drop runs.

    Since the pickup and drop code are destructive to said Dictionary would need to copy it for each use.  Unknown cost to clone a dictionary vs inventory size enumeration each time... might not be worth it.
* Create new loadout based on a pawn's storage state (equipment, inventory).  Karim had the idea of putting the button that does this in the Gear tab.  Probably on the same vertical level as the word Inventory (right below Apparel).
* Figure out the SK auto ammo pickup by pawns with empty loadouts, try to get it to use Generic Ammo LoadoutSlot which aims to pickup/keep ready x clips worth of ammo for their equipped gun.
