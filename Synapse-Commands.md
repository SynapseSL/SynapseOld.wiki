# Synapse Commands
There are 3 Different Types of Commands:
1. GameConsole: These can only be used by the ServerConsole
2. RemoteAdmin: These can only be used by the Remote Admin (you can use `/` in the Client/ServerConsole to access the Remote Admin from there)
3. Client: These can only be used by the ClientConsole (you can acces them from the Server Console with a `.`)

| Command | Permissions | Aliases | Command Type | Description |
| :-: | :-: | :-: | :-: | :-: |
| ReloadPermissions | sy.reload.permission | rp,reloadp | GameConsole,RemoteAdmin | Reloads the Synapse-Permissions of the permission.yml file. |
| ReloadConfigs | sy.reload.configs | rc,reloadc | GameConsole,RemoteAdmin | Reloads every plugin config, who implemented this feature. |
| plugins | none | pl | All | Shows you all installed Plugins on the Server |
| plugin | none | plugininfo,pi | All | Gives You Informations about a specific Plugin |
| keypress | none | kp,key,keybind | Client | A Command for the KeyPressEvent from Synapse (you will only need .keypress sync) |