## v0.5.0-Beta
```
+ static class Synapse
+ Synapse.Version

* All Functions of MainLoader and SynaspeManager are moved to Synapse
* Player.CurRoom are now Player.Room

- bug that Map.Rooms doesnt contain the Surface as Room
```


## v0.4.0-Beta
```
+ Player.Drop()
+ Player.UnitName
+ Player.GetAllPlayers(this Team[] teams)
+ Player.GetAllPlayers(this RoleType[] roles)
+ static class Decontamination
+ Decontamination.Controller
+ Decontamination.IsDecontaminationDisabled
+ Decontamination.StartDecontamination
+ static class Round
+ Round.RoundLenght
+ Round.StartedTime
+ Round.IsStarted
+ Round.IsLocked
+ Round.Escaped_Ds
+ Round.Escaped_Scientists
+ Round.Kills_by_Scps
+ Round.Changed_into_Zombies
+ Round.IsLobbyLocked
+ Round.Restart()
+ Round.Start()
+ Round.MTFRespawn()
+ static class Warhead
+ Warhead.Controller
+ Warhead.NukesitePanel
+ Warhead.LeverStatus
+ Warhead.DetonationTimer
+ Warhead.IsNukeDetonated
+ Warhead.IsNukeInProgress
+ Warhead.StartNuke()
+ Warhead.StopNuke()
+ Warhead.DetonateNuke()
+ Warhead.Shake()
+ added static class Server
+ Server.Host
+ Server.Name
+ Server.Port
+ Server.SendSpawnMessage
+ Server.Broadcast
+ Server.BanPlayer
+ Server.Console
+ Server.GetMethodHash()
+ PluginDetails (Attribute)
+ Plugin.Details

* namespace Synapse.Permission renamed to Synapse.Configs
* Configs renamed to SynapseConfigs and moved to Synapse.Configs
* Synapse.Plugin/Translation => Synapse.Api.Plugin.Plugin/Translation
* renamed PlayerExtensions to Extensions
* moved Extensions.GetPlayer(string/int) to Player.GetPlayer();
* load informations about dependencies a little changed

- Plugin.GetName
```

## v.0.3.0-Beta
```
+ Player.SendToServer(ushort port)
+ PlayerExtensions.GetAllPlayers(this Team team)
+ Player.Permission
+ PlayerTagEvent

* Optimized PermissionReader a little

- RaLogin() Permission bug
- PlayerSetgroupEvent
- NullException in Player.Rank
```

## v.0.2.0-Beta
```
+ NameTracking Config
+ Startup config to allow changing the Synapse installation location
+ PlayerSetGroup Event

* Removed all refs from all Events
```

## v.0.1.0-Beta:
```
+ Translation now Supports \n
+ Player.Hurt()
+ Speaking Scps Configs
+ ev.Item in UseItemEvent

* Color of Synapse in the ServerName is now invisible

- Pickup bug
- Remote KeyCard bug
- Permission bug
```