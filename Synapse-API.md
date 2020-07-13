# Log

**`Info(String message)`** : Send an info message in the ServerConsole

**`Warn(String message)`** : Send an warn message in the ServerConsole

**`Error(String message)`** : Send an error message in the ServerConsole

***

# Map

**`WarheadController`** : Gives you the WarheadController.

**`RoundLock`** : Activates/Deactivates the RoundLock (if the Round can end)

**`LobbyLock`** : Activates/Deactivates the LobbyLock (if the Lobby can continue counting down)

**`FriendlyFire`** : Activates/Deactivates the FriendlyFire on the server

**`Lifts`** : Gives you a list of all lifts

**`Rooms`** : Gives you a list of all [rooms](https://github.com/moelrobi/Synapse/wiki/Synapse-API#room)

**`IsNukeDetonated`** : Is the nuke detonated?

**`IsNukeInProgress`** : Is the nuke in progress?

**`ActivatedGenerators`** : How many generators are activated?

**`GetDoorPos(String doorname)`** : Gives the position of the door with that name

**`GetRidPos(String ridname)`** : Gives you the position of the cubes you can see when you write "showrids" in the console

**`GetRoomPos(string name)`** : Gives the position of the room with that name

**`GetRandomSpawnPoint(RoleType roleType)`** : Gives you a random spawnpoint of the Role

**`SpawnItem(ItemType itemType, float durability, Vector3 position, Quaternion rotation = default, int sight = 0, int barrel = 0, int other = 0))`** : Spawns a Item on the Map

**`CassieMessage(string msg, bool makeHold, bool makeNoise)`** : Sends a Cassie Message

**`StartDecontamination()`** : Starts the Decontamination

**`StartNuke()`** : Starts the nuke

**`StopNuke()`** : Stops the nuke

**`DetonateNuke()`** : Detonates the nuke

**`IsGroupAllowed(String groupname, String permission)`** : Has the group the permission?

**`Broadcast(String message, int duration)`** : Gives all players a broadcast

**`ClearBroadcasts()`** : Clear all broadcasts from all players

**`TurnOffAllLights(int duration, bool onlyHeavy = false)`** : Deactivates the lights

# PlayerExtensions.

**`RaMessage(CommandSender sender, string message, bool success = true, RaCategory type = RaCategory.None)`** : Gives a player a message in the RemoteAdmin

**`GetAllPlayers()`** : Gives all players on the server (or all players with the role)

**`GetPlayer()`** : Gives you the player object

# Jail
An object which contains Information about the Jail State of a Player

**`IsJailed`** : Is the Player currently in Jail?

**`Player`** : The [Player object](https://github.com/moelrobi/Synapse/wiki/Synapse-API#player) which are Jailed (or not Jailed)

**`Admin`** : The [Player object](https://github.com/moelrobi/Synapse/wiki/Synapse-API#player) of the Admin which Jailed the Player

**`Role`** : The Role the Player will get after he gets Unjailed

**`Position`** : The Position the Player will get after he gets Unjailed

**`Items`** : The Items the Player will get after he gets Unjailed

**`Health`** : The Health the Player will get after he gets Unjailed

**`DoJail`** : Jails the Player

**`UnJail`** : Unjails the Player

# Room
An object which represents a room on the map

**`Name`** : The name of the room

**`Transform`** : The transform of the room

**`Position`** : The position of the room

**`Zone`** : The [ZoneType](https://github.com/moelrobi/Synapse/wiki/Synapse-API#enums) in which the room is

# Player

A object which represents a player.

It contains almost every component from `ReferenceHub`.

**`CommandSender`** : The CommandSender object of the Player

**`NickName`** : The name of the player

**`PlayerId`** : The PlayerId of the player (The Id you can see in RemoteAdmin)

**`UserId`** : The UserId of the player (@steam, @discord, etc.)

**`CustomUserId`** : A possible second id.

**`IpAddress`** : The Ip address of the player

**`NoClip`** : Get / Set the user into noclip

**`OverWatch`** : Get / Set the Overwatch Status

**`Bypass`** : Get / Set the Players Bypassmode.

**`GodMode`** : Get / Set the Players GodMode

**`Scale`** : Modify the size of the Player

**`Position`** : The position of the player

**`RotationVector`** : The rotation vector of the player

**`Rotation`** : The rotation of the player

**`Health`** : The health of the player

**`MaxHealth`** : The maximum health a player can get

**`ArtificialHealth`** : The extra health of the Player (AP)

**`MaxArtificialHealth`** : The maximum ArtificialHealth a player can get 

**`Role`** : The RoleType of the player

**`Team`** : The team of the player

**`Side`** : The "Side" the player is on (ClassDs are on TeamChaos, Scientists are on Team MTF)

**`CurRoom`** : The Room where the player currently is

**`Connection`** : The NetworkConnection of the player (often used by vanilla methods)

**`Items`** : All items the player has

**`Cuffer`** : The person who cuffed the player (maybe be null, if set to null, uncuffed)

**`Ammo5`** : How much Ammo5 has the player

**`Ammo7`** : How much Ammo7 has the player

**`Ammo9`** : How much Ammo9 has the player

**`Rank`** : The UserGroup the player is in

**`Permission`** : The Permission of the User

**`GroupName`** : The name of the group the user has

**`RankColor`** : The color of the rank (**Note:** This will not change the permissions)

**`RankName`** : The name which is shown (**Note:** This will not change the permissions)

**`IsMuted`** : Is the player muted

**`IsIntercomMuted`** : Is the player muted in the intercom

**`Camera`** : The current camera the player uses (Scp079 only, if not null)

**`RotationFloat`** : The rotation float of the player

**`IsCuffed`** : Is the player cuffed?

**`IsReloading`** : Is the player reloading right now?

**`IsZooming`** : Is the player currently scoping

**`IsDead`** : Is the player dead

**`Jail`** : The [Jail object](https://github.com/moelrobi/Synapse/wiki/Synapse-API#jail) of the Player

**`Kick(string message)`** : Kicks the player

**`Ban(int duration, string reason)`** : Bans the player

**`Kill(DamageTypes.DamageType damageType = default)`** : Kills a player

**`CheckPermission(string permission)`** : Checks if the user has permission _Example:_ `ev.Player.CheckPermission(ab.command)`

**`GiveTextHint(string message, float duration = 5f)`** : Gives the player a text hint on his screen

**`ClearBroadcasts()`** : Clear all Broadcast the Player has currently

**`Broadcast(ushort time, string message)`** : Sends a broadcast to the player

**`InstantBroadcast(ushort time, string message)`** : Clear all previous broadcasts and send the broadcast instant to the player

**`SendConsoleMessage(string message, string color)`** : Send a message in the console of the player

**`SendRAConsoleMessage(string message, bool success = true, RaCategory type = RaCategory.None)`** : Sends a message in the Text based Remote Admin of the Player

**`ShowTag(bool global = false)`** : Shows everyone the RankName the player has

**`HideTag()`** : Hides for normal player the RankName the player has

**`GiveItem(ItemType itemType, float duration = float.NegativeInfinity, int sight = 0, int barrel = 0, int other = 0)`** : Gives the player a item

**`ClearInventory()`** : Clears the players Inventory

**`GiveEffect(Synapse.Api.Effects effect, byte intensity = 1, float duaration = -1f)`** : Gives the player an effect

**`RaLogin()`** : Allow the player to open the RemoteAdmin-Interface

**`RaLogout()`** : Denies the access to the RemoteAdmin-Interface

**`Hurt(int amount, DamageTypes.DamageType damagetype = default,Player attacker = null)`** : Hurts the Player

**`SendToServer(ushort port)`** : Sends the Player to a server in the same Network with this port(if such a server not exist he will be disconnected)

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