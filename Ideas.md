Create headlines for idea collections here. You are welcome to expand existing lists.
All possible features and content that might or might not be implemented in the future should be written down here.

# Multiplayer

It would be great to build the game in a way that multiplayer might be added later!

# Gameplay

Ideas for features and game mechanics that might be interesting.

## Possible features

### Stats for elements

The current stats change based on outer conditions (terrain, taking fire, moving fast for long time etc.). They affect how the element behaves. Possible stats:
- Unit count: total, wounded, KIA -> "ready for battle" can be calculated
- Movement speed: Depends on the slowest (unmounted) unit. For example: A mechanized infantry platoon has infantry movement speed when not mounted, but has APC speed, when it has enough APCs to load up all soldiers
- Ammo
- Morale
- Vision and visibility

### Knowledge

Elements collect and report information. The HQ collects all information and builds up the knowledge of a faction. Units moving out from HQ take the current knowledge with them. So when they are out in the field on their own, they must not only rely on their commander but can act independently based on their knowledge of their surroundings.

The knowledge contains mainly the position of other troops. Besides that details like what type of unit and how strong they are (the stats of element) may be helpful.

Every knowledge entry has an age or rather the tick/time it was updated. This makes knowledge less valuable the older it gets and may be discarded after some time.

### Fog of war

You need to send scouting units into new sectors to reveal it. Or you send a normal unit and ask it to reveal parts of it (those it can currently see, transmitting it via radio).
What would make this system more interesting is, that there might be aerial and ground scouting units. And later on enemies might have AA-weapons deployed in unscouted sectors, so there is a risk to lose the aerial units. But it would be much faster to gather intel.

### Main base and that stuff

The player starts out with a main base where some starting units are stationed. From there he sends out his units to defeat the enemy and conquer the world. That is kind of the basic idea of the game and rather certain. But in this part I want to gather ideas of how to improve general gameplay and what the player can do next to sending radio commands.

#### Element management

In the base you can have your elements "stationed" and "ready" (to receive radio commands and move out).

Ready elements might have some penalty for waiting, like decreasing morale, and might not be able to fill up missing soldiers (they can only leave their wounded and move out again for example). And it needs some time to get an element transitioned from stationed state to ready state (some platooncommander needs to gather his soldiers).

Stationed elements may be reorganized, merged, equipped with items and so forth. For example you might buy new squads and put them together to form a platoon. Or have two reduced platoons (2 squads each) and merge them together to form a new platoon with 4 squads.

#### Resources

To have the chance to improve you army and make it bigger there should be some kind of resource. "Supply points" for example. There is a basic income, like a safe airdrop of supplies every week that the enemy never succeeds to intercept. But maybe, when playing it hard, it might actually be a unit flying over the map and in the late game it might cross enemy territory and be shot down by AA...

And then there is a different way of getting supplies. They are scattered throughout the map and you need to find them and transport them back to your base. They might be protected by enemy units so you need to fight over them. And "normal" units have low transportation capabilities so you need to get your logistics platoon in to move the cargo.

### Logistics

As you need to gather supply points there is also the need to transport those to the location they are needed. For example you can only buy units in the main base with the supply points stored there. And building FOBs or other stuff in the field requires supply points to be transported there.

Logistics elements can be composed of land and air units and have much larger supply transport capabilities than normal elements. But of course they are really weak when it comes to fighting so they need to move in safe territory.

### Factions

The player needs to "conquer the world" so there need to be enemies. But how do they look? In the first step there might just be single random elements spawning here and there but more complexity would be good. The player controls an "army". It has a main base and spreads over the map from there. Of course there should be an enemy army controlled by AI (or with multiplayer: by another player). But there might also be "unorganized" factions, like rebels. They are just single (or few) elements wandering around the map or protecting single points of interest (cities, supply caches...).

In the final game there should be at least those factions:
- The player's army
- One or more enemy armies
- Unorganized:
  - Rebels (enemy to everyone)
  - Civilians (neutral, do not attack -> penalty for civilian casualties?)

Those factions might be visible on a **world map**.

### World map

A map showing all sectors and their prevailing faction. It should tell the player where the own army has a foothold and where enemy contacts are to be expected. It might also feature different layers/display modes: Either you want to know what factions are active in the sectors or you want to see the terrain/biome in that sector.

### Random events (later even: "quests"/missions)

Units might encounter random events that hinder them or buff them. A soldier might get wounded (breaking a leg or something) or in a motorized element an engine could fail. They might also find something that helps them.
Basically there might be 3 different kinds of events:
- From high command (aka. missions)
- Somethng happens to individual elements
- Something happens in the environment

### Enemy intercepts radio calls

If the enemy is able to also receive radio calls the commander must take this into account for his commands. The enemy might be able to intercept messages or to locate senders. Some countermeasures must be taken, for example the frequency can be changed (what must be announced through the radio) to prevent interception or the proword "DO NOT ANSWER" can be used to prevent localization.

### Operations

The player controls all elements of her army. This makes sense as she is the commander of it but means that no element may do "something on its own" or directly order other elements. But there may be cases where that would be useful, for example:

- Requesting a fire mission: An element would need to request a fire mission from HQ (the player) which has to order the mortar battery to execute that fire mission
- Using a seperate transport element: When an element needs to get to a distant location it might just "walk" (get there by its own means) or, with a bit more AI involved, request a ride from HQ. The player would also need to order the transport element to pick them up, get them to the location and drop them.

To give elements a bit more "intelligence" and autonomy it would be much easier when an element could just request a transport element to pick them up and get them somewhere on their own. Of course this might interfere with HQ's plans. Maybe the player needs that transport element and it is not available for "some platoon leader coming along".

This means there could be a way of saying "this element is available for you, you may directly request its services". The frame containing elements could be an "operation". The player sets up an operation, adds elements and sends them out to complete a specific goal.

An example:

The player has two infantry platoons `Alpha` and `Bravo`, a helicopter transport platoon `Hydra` and a mortar squad `Bear`. She designates a lead element, let's say `Alpha`. This means that `Alpha` may directly command the other three elements (Maybe this isn't nessecary, maybe all elements in an operation can just "talk to each other"). The operation gets an own callsign, i.e. `Black Hammer` and is being deployed out of main base (maybe it also uses its own radio channel to not spam the command net).

After that the player can order the operation to execute tasks and the contained elements do their best to fulfill them. This might be "destroy an enemy FOB located in that sector". The lead element `Alpha` uses "its assets" (`Bravo`, `Hydra` and `Bear`) to move into the sector, approach the FOB and destroy it (move `Alpha` and `Bravo` into a good position using `Hydra`, then bombarding the FOB, then closing in).

Of course the player can always intervene and revoke any orders or micromanage the elements in a different way. Or just call everybody back like "`Black Hammer`, abort operation, RTB!".

This is some mid or even end game stuff but is basically similar to the idea of dispatching elements to FOBs. It would require some "AI magic" but should absolutely be doable.

### Items

There might be items that can be equipped by units/elements. For example you could attach an HMG to a normal infantry platoon to give them more punch (But that might also be a special type of squad (HMG team)). Of course there needs to be personnel to carry and employ those items.
More important are radios to increase radio range. There might be...

#### Radios

- Differend handheld radios
- Manpack radios
  - Either [mobile](https://upload.wikimedia.org/wikipedia/commons/6/62/KY38Manpack.jpg) or [deployable](https://upload.wikimedia.org/wikipedia/commons/thumb/8/89/Defense.gov_News_Photo_100707-A-7584M-002_-_U.S._Army_Pfc._Tahir_Abdelmawla_tests_radio_communications_during_an_air_assault_operation_in_Bak_Afghanistan_on_July_7_2010._Abdelmawla_is_a.jpg/800px-thumbnail.jpg) (unit needs to stop to increase range?)
- Vehicle mounted radios
- stationary radios used in the main base and FOBs
- Radio poles, which are rather buildings/deployables than items

#### Other equipment

This stuff might also be implemented as special [units](#Units), so let's gather ideas for items and later we can see if it will be _equipment_ or _units_
- HMG
- Mortar
- AA Manpad
- Mines/Minefields

### Other long term features

Stuff that may be built in when the game is complete but we still want to squeeze it in ;)

- Weather: A dynamic component to interfere with radio signals
- Wildlife: Might trigger false contact reports or even attack stationary elements

## Radio commands

### Simple orders
- Move to Coordinate (slow/normal/fast)
- Halt!
- Go firm (stop and take defensive position -> defense bonus, but getting ready to move again takes some time)
- Retreat/disengage
- RTB! (return to base)
- mount/disembark and load/unload
- Rules of engagement (fire at will, hold fire)
- Fly low/high (low = terreinHeight+1, hight = max terrainHeight)
- Relay radio call: If you can not reach a unit directly, another one might be in a poistion to reach both, main base and the unit in question so you can ask it to relay a call. When you do not yet have radio antennas up in an area you might need to position (logistics?) units in good positions to relay your commands.
### Complex orders
- Search and destroy: Go to a position/area, find enemies and eleminate them (useful to support an already fighting element), automatically sets RoE to fire at will
- Patrol an area or a sector
- Command chains: Sets a "commander's intent". For example "move into sector x/y, search and destroy enemies, gather supplies, move back"
### Reports
- Position
- SITREP: A report about the current stats the element leader can gather like men count (including wounded/KIA), ammo, current order/state, ...
- Contacts
- Report map (scout, maybe use non-scout unit to reveal bits of a sector (which could include errors))
- Report ETA (especially useful for transport units, maybe only those can calculate their ETA)
  - Maybe PROGREP (progress report)? Reports the progress of the current order, if applicable. When moving, it gives and ETA, when fighting, it reports the status of the encounter etc.

### Delayed commands
- Order a unit to do something at a defined timestamp. For example "Report status at 0800!"
- This could also be handy to coordinate attacks with multiple units

# Units

What units might be in the game? Do they have special abilities? Some units might just be [items](#Items), so write down those things at items.

## Infantry

- Default infantry/soldier
- Scouts [reveal map]
- Sniper team
- MG team (supresses an area) (item?)
- Mortar team [fire mission] (item?)
- Medic (might be part of a default infantry squad)

## Unarmored

- Truck [transport]
- Radio Jeep [carries radio item]
- Ambulance

## Lightly armored

- APC [transport]
- IFV [fire support]
- Artillery [fire mission]
- AA-Tank/Truck

## Heavily armored

- Main battle tank (MBT)

## Flying

- Transport helicopter [transport]
- Scout plane/helicopter [reveal map]
- Attack helicopter [CAS/Airstrike]
- UAVs (late game, expensive) [reveal map, CAS]

## Buildings/Deployables

Logistics elements can load up supply points to construct structures, for example:

- Supply/ammo drops: Logistics elements drop a pack of ammunition in the field that other units can pick up
- FOBs: Work basically like the main base, units can be stationed, resupplied and have a defensive bonus when deployed
  - These bases might be extensible: You might add modules later like a helipad, a vehicle repair station, defensive weapons systems etc.
  - They could also be autonomous. The player allows them to control a set of elements and they secure their sector by themselves (sending out patrols for example).
- Radio antennas: Pick up radio signals and broadcast them. That way you can build a net of antennas to increase your radio range. Of course these must be placed on tactically good positions (hill tops for example) but must also be defended.
- Mortar/artillery position: an emplaced mortar battery with more protection

## Player rank

The player could have a rank depending on the size of the army he controls. He start out as seargent or lieutenant being a platoon commander and as his forces grow promotions are automatically shown.