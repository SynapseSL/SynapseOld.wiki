# Map.

**WarheadController** : Gives you The WarheadController.

**RoundLock** : Activates/Deactivates the RoundLock (if the Round can end)

**LobbyLock** : Activates/Deactivates the LobbyLock (if the Lobby can continue counting down)

# PlayerExtensions.

**RaMessage()** : Gives a Player a Message in the RemoteAdmin

**GetAllPlayers()** : Gives all Players on the Server (or all Players with the Role)

**GetPlayer()** : Gives you the Player

# Room

A Object which represents a Room on the Map

# Player

A Object which represents a Player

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