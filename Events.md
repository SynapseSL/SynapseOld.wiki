# Events

We have 4 types of events

1. **[MapEvents](https://github.com/moelrobi/Synapse/wiki/EventList#mapevents)**
2. **[PlayerEvents](https://github.com/moelrobi/Synapse/wiki/EventList#playerevents)**
3. **[ScpEvents](https://github.com/moelrobi/Synapse/wiki/EventList#scpevents)**
4. **[ServerEvent](https://github.com/moelrobi/Synapse/wiki/EventList#serverevent)**

In order to use them add a Refrence `using Synapse.Events` at the top and hook the Events from the Events class that you need.

Basic Example:

```csharp
using Synapse;
using Synapse.Events

namespace Example
{
    public class Example : Plugin
    {
        public override void OnEnable()
        {
            Log.Info("Hello")
            Events.PlayerJoinEvent += this.OnJoin;
        }

        public override string GetName => "YourPluginName";

        private void OnJoin(ref PlayerJoinEvent ev)
        {
            //Here can you Execute code that will be activated when a Player join. In ev are all informations about the Event like The Player that joins = ev.Player

            Log.Info($"{ev.Player.Nickname} joined the server!");
        }
    }
}
```