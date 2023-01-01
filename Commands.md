# Admin Commands
* `/adm back` Teleports you back to the last known location
* `/adm day` Makes it day
* `/adm fly` Makes you fly
* `/adm givehead` Paste a head behind to get the head
* `/adm hat` Puts the item on you head
* `/adm heal` Heals you
* `/adm night` Makes it night
* `/adm nightvision` Gives you nightvision
* `/adm speed` Changes your speed
* `/adm undress` Takes off all your clothes
* `/adm weatherclear` Cleares the weather
* `/gms /gms /gmsp /gma` Changes gamemode 



# Ingenia Commands


## Area
* `/ig area create <category> <name>`
* `/ig area modify <category> <name> setArea` Sets the area to the currently selected **poly worldedit selection**
* `/ig area modify <category> <name> setDisplayname <display name>` Sets the display name of the area. **Use _ for spaces!**
* `/ig area modify <category> <name> setMusic <ingeniamc.net/music/ link>` Sets the music of the area. Only ingeniamc.net links are allowed.
* `/ig area modify <category> <name> setWeight <weight>` Sets the weight of the area. If two areas overlap, the area with the greatest weight will be chosen.
* `/ig area modify <category> <name> setY <min/max> <amount>` Sets the minimum and maximum Y of an area. min -64 and max 319 is suggested for larger areas. For smaller ones, you can choose your own Y.




## Attraction

### Management
* `/ig attraction create <category> <name> <type>` Creates an attraction with a specific type.
* `/ig attraction delete <category> <name>` Deletes an attraction.


### Types

**Coaster**
Basically all the attractions on rails.

* `/ig attraction coaster <category> <name> row <row> <setStation/setSpawn/setDespawn>` Sets the block you're looking at to the block where a redstone torch will be placed for the station/spawn/destroy sign. The block will be removed afterwards.

***

**Freefall**
This is a free fall tower or some people call it a drop tower attraction.

* `/ig attraction freefall <category> <name> setSpawn` Sets the spawn to the position you're standing at. Keep in mind that this will be the starting point and center of the ride.
* `/ig attraction freefall <category> <name> <spawn/despawn>` Spawn or despawn the carts of a freefall ride.

***

**Slide**
This is an attraction that instantly starts when a player enters the cart. When this happens the gravity of the cart will be enabled what was first disabled. An example is the sled ride at the winter event.

* `/ig attraction slide <category> <name> <setSpawn/setDespawn>` Sets the block you're looking at to the block where a redstone torch will be placed for the spawn/destroy sign. The block will be removed afterwards.


### Systems

**Countdown**
Manages the countdown of the ride.

* `/ig attraction countdown <category> <name> setTime <amount>` Sets the amount of time the player has to wait when entering a ride before it starts.
* `/ig attraction countdown <category> <name> setType <type>` Sets the type of the countdown message that will be displayed to the players.

***

**Operate**
Generates an operating GUI for the given attraction

* `/ig attraction operate <category> <name>`

***

**Ridecount**
Manage the ridecount of the players.

* `/ig attraction ridecount <category> <name> <add/get/remove/set> <player> [amount]` Add, get, set or remove ridecount from/of a player.



### Visuals

**Gates**
Manage the gates of a ride.

* `/ig attraction gates <category> <name> <add/remove>` Adds or removes gates from the given ride.

***

**Leaderboard**
Manage the leaderboard of a ride.

* `/ig attraction leaderboard <category> <name> setLocation` Sets the location of the leaderboard to the item frame you're looking at. This also means that you must look at an item frame. Else the command will not work.
* `/ig attraction leaderboard <category> <name> reload` Reloads the leaderboard for every player.

***

**Start Show**
Manage the show that will start with the ride.

* `/ig attraction show <category> <name> set <show category> <show name>` Sets the show that will start with the ride.
* `/ig attraction show <category> <name> remove` Removes the show.