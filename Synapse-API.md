# Log.

**Info(message)** : Send a Info Message in the ServerConsole

**Warn(message)** : Send a Warn Message in the ServerConsole

**Error(message)** : Send a Error Message in the ServerConsole

# Map.

**WarheadController** : Gives you The WarheadController.

**RoundLock** : Activates/Deactivates the RoundLock (if the Round can end)

**LobbyLock** : Activates/Deactivates the LobbyLock (if the Lobby can continue counting down)

**FriendlyFire** : Activates/Deactivates the FriendlyFire on The Server

**Lifts** : Gives you a List of all Lifts

**Rooms** : Gives you a List of all [Rooms](https://github.com/moelrobi/Synapse/wiki/Synapse-API#room)

**IsNukeDetonated** : Is the Nuke Detonated?

**IsNukeInProgress** : Is the Nuke in Progress?

**ActivatedGenerators** : How many Generators are activated?

**GetDoorPos(doorname)** : Gives the Position of the Door with that name

**GetRidPos(ridname)** : Gives you the Position of the cubes you can see when you write "showrids" in the console

**GetRoomPos(string name)** : Gives the Position of the Room with that name

**GetRandomSpawnPoint(RoleType)** : Gives you a Random Spawnpoint of the Class

**StartNuke()** : Starts the Nuke

**StopNuke()** : Stops the Nuke

**DetonateNuke()** : Detonates the Nuke

**IsGroupAllowed(groupname, permission)** : Has the Group the Permission?

**Broadcast(message,duration)** : Gives all Players a Broadcast

**ClearBroadcasts()** : Clear all Broadcasts from all Players

**TurnOffAllLights(duration,onlyHeavy)** : Deactivates the Lights

# PlayerExtensions.

**RaMessage()** : Gives a Player a Message in the RemoteAdmin

**GetAllPlayers()** : Gives all Players on the Server (or all Players with the Role)

**GetPlayer()** : Gives you the Player

# Room

A Object which represents a Room on the Map

**Name** : The Name of the Room

**Transform** : The Transform of the Room

**Position** : The Position of the Room

**Zone** : The [ZoneType](https://github.com/moelrobi/Synapse/wiki/Synapse-API#enums) in which the Room is

# Player

A Object which represents a Player

**Hub** : Gives the ReferenceHub of the Player

**ClassManager** : Gives the CharacterClassManager of the Player

**Inventory** : Gives the Inventory of the Player

**PlayerStats** : Gives the Playerstats of the Player

**ServerRoles** : Gives the ServerRoles of the Player

TODO: Den rest der Klasse einfügen

# Enums

* ***RaCategory***
  * **None**
  * **PlayerInfo**
  * **ServerEvents**
  * **DoorsManagement**
  * **AdminTools**
  * **ServerConfigs**
  * **PlayersManagement**
* ***ZoneType***
  * **Surface**
  * **Entrance**
  * **HeavyContainment**
  * **LightContainment**
  * **Unspecified**
* ***Effects***
  * **Amnesia**: The Player can't open his inventory and reload his weapons
  * **Asphyxiated**: Quickly drains stamina then health if there is none left
  * **Bleeding**: Damage-over time starting high and getting low. Ticks every 5s.
  * **Blinded**: Applies extreme screen blur
  * **Burned**: Slightly increases all damage taken
  * **Concussed**: Blurs the screen as the Player turns
  * **Corroding**: Teleports to the pocket dimension and drains hp until he escapes
  * **Deafened**: Heavily muffles all sounds
  * **Decontaminating**: Remove 10% of max health each second
  * **Disabled**: Slows all movement
  * **Ensnared**: Prevents all movement
  * **Exhausted**: Laves stamina capacity and regeneration rate
  * **Flashed**: Flash the Player
  * **Hemorrhage**: Sprinting drains 2 hp/s
  * **Invigorated**: Infinite stamina
  * **Panic**: Slightly increases stamina consumption
  * **Poisoned**: Damage-over time starting low and rising high. Ticks every 5s.
  * **Scp207**: The Player will walk faster
  * **Scp268**: The Player cant be seen by other entities. He need do activate Scp268 in his inventory
  * **SinkHole**: Slows down players but not SCP's
  * **Visuals939**: The vision of SCP-939