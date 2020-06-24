# Log

**`Info(String message)`** : Send an info message in the ServerConsole

**`Warn(String message)`** : Send an warn message in the ServerConsole

**`Error(String message)`** : Send an error message in the ServerConsole

***

# Map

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

A Object which represents a Player.

It Contains almost every component from ReferenceHub.

**NickName** : The Name of the Player

**PlayerID** : The Playerid of the Player (The id you can see in the Remote Admin)

**UserID** : The UserId of the Player(steam64/discord id,etc.)

**CustomUserID** : The Second User ID Stored in the Player

**IpAddress** : The Ip Address of the Player

**Noclip** : Can the User fly and go through walls

**OverWatch** : Should the User stay always in Spectator

**Bypass** : Can the Player open everything without Keycard

**GodMode** : Can the Player take Damage/Die

**Scale** : The Size of the Player

**Position** : The Position of the Player

**RotationVector** : The Rotation Vector of the Player

**Rotation** : The Rotation of the Player

**Health** : The Health of the Player

**MaxHealth** : The max Hearth a Player can get (with medkits etc.)

**ArtificialHealth** : The Extra Health of the Player (adrenaline)

**MaxArtificialHealth** : The max ArtificialHealth a Player can get (with adrenaline)

**Role** : The RoleType of the Player

**Team** : The Team of the Player

**Side** : The Side the Player is in (D-Personnels will get the Team Chaos,Scientist will get the Team MTF)

**CurRoom** : The Room where the player currently is

**Connection** : The NetworkConnection of the Player (often used by vanilla methods)

**Items** : All items the Player has

**Cuffer** : The Person who cuffed the Player (will be null if no one cuffden him and if you set it to null he will be free)

**Ammo5** : How Much Ammo5 has the Player

**Ammo7** : How Much Ammo7 has the Player

**Ammo9** : How Much Ammo9 has the Player

**Rank** : The UserGroup the player is in

**GroupName** : The Name of the Group the User has

**RankColor** : The Color of the Rank (Note: This will not change the Permissions)

**RankName** : The Name which is shown (Note: This will not change the Permissions)

**IsMuted** : Is the Player Muted

**IsIntercomMuted** : Is the Player Muted in the Intercom

**FriendlyFire** : Is FriendlyFire Enabled on this Specific User

**Camera** : The Current Camera the Player use (079)

**RotationFloat** : The Rotation float of the Player

**IsCuffed** : Is the Player cuffed?

**IsReloading** : Is the Player reloading right now his weapons?

**IsZooming** : Is the Player currently zooming with his weapon

**IsDead** : Is the Player Dead

**Kick()** : Kicks the Player

**Ban(duration,reason)** : Bans the Player

**CheckPermission(permission)** : Checks if the user has Permission example : `ev.Player.CheckPermission(ab.command)`

**GiveTextHint(message)** : Gives the Player a Text Hint on his Screen

**ClearBroadcasts()** : Clear all Broadcast the Player has currently

**Broadcast(time,message)** : Gives the Player a Broadcast

**InstantBroadcast()** : Clear all previous Broadcasts and send the broadcast instant to the Player

**SendConsoleMessage(message)** : Send a Message in the Console of the Player

**ShowTag()** : Shows everyone the RankName the Player has

**HideTag()** : Hides for normal player the RankName the Player has

**GiveItem(ItemType)** : Gives the Player a Item

**GiveEffect([Effect](https://github.com/moelrobi/Synapse/wiki/Synapse-API#enums))** : Gives the Player a Effect

**RaLogin()** : Allow the Player to open the RemoteAdmin

**RaLogout()** : Denied the Access to the RemoteAdmin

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