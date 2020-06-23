# Events

We have 4 Types of Events

1. **[MapEvents](https://github.com/moelrobi/Synapse/wiki/EventsList#mapevents)**

2. **[PlayerEvents](https://github.com/moelrobi/Synapse/wiki/EventsList#playerevents)**

3. **[ScpEvents](https://github.com/moelrobi/Synapse/wiki/EventsList#scpevents)**

4. **[ServerEvent](https://github.com/moelrobi/Synapse/wiki/EventsList#serverevent)**

In order to use them add `using Synapse.Events` at the top and hook the Events from the Events class that you need.

Example:

```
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
            //Here can you Execute code that will be activated when a Player join.In ev are all informations about the Event like The Player that joins = ev.Player
        }
    }
}
```