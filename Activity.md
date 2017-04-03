Done (in Loadouts_AutoReloadJob+ branch):
* Loadouts are sorted for the user with default on top.
* Addressed performance issues due to Generics, mostly in the Manage Loadouts UI.
    * Added an optimization to Ammo LoadoutGenericDef lambda.
    * Modified ManageLoadout UI to only check 1 generic for if an item satisfies it per frame (spread load over time).
    * Modified both Generic and Specific testing to break out of looking for more items if even one item is found which satisfies the request instead of gathering EVERY matching item. 
    * Ammo added via float menu "Add ammo for ..." sets a clip's worth of ammo for that gun.  Should Fall back to defaultAmmoCount if the weapon doesn't use magazines.
    * Add an auto-reload mechanic via a new JobGiver which has a slightly lower priority than the high priority Jobgiver_UpdateLoadout.
    * Create new loadout based on a pawn's storage state (equipment, inventory).  Karim had the idea of putting the button that does this in the Gear tab.  Probably on the same vertical level as the word Inventory (right below Apparel).

Working on list:
* More work on automatic reloads... mostly cleanup.

Stuff I'm thinking about/planning to work on.

* Look at having the inventory dictionary cached rather than generated every time pickup/drop runs.

    Since the pickup and drop code are destructive to said Dictionary would need to copy it for each use.  Unknown cost to clone a dictionary vs inventory size enumeration each time... might not be worth it.
* Figure out the SK auto ammo pickup by pawns with empty loadouts, try to get it to use Generic Ammo LoadoutSlot which aims to pickup/keep ready x clips worth of ammo for their equipped gun.

Next up list:
Bug hunting related to loadouts.  I've found a handful of bugs that need to be sorted out.
* When deleting a loadout that is assigned to a pawn.
* The top most edit button on the Assignment tab. (Probably because the default loadout is no longer editable.)
* New error when a pawn picks up some ammo...