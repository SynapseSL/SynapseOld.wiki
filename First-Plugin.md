# First Steps

Install an [SCP:SL Dedicated Server](https://steamdb.info/app/996560/) with Synapse so you can test your plugins and have all required files.

Follow the guide in the wiki [how to create the required Assemblies](https://github.com/moelrobi/Synapse/wiki/Synapse-ModLoader-Patcher) or just [download](https://github.com/moelrobi/Synapse/releases/download/v.1.0-beta/SynapseModLoader.zip) the already publicised Assemblie

Add the `Synapse.dll` to your project. (Please note that it is recomended to include the `Assembly-CSharp-Synapse-publicized.dll` for most Applications and allow unsafe code in your project.)

Create a Class which inherit from Synapse.Plugin and override `void OnEnable()` and `string GetName` to the Class.

Doing that should resolve in a Plugin that is looking like this:
```csharp
using Synapse;

namespace Example
{
    public class Example : Plugin
    {
        public override void OnEnable()
        {
            
        }

        public override string GetName => "YourPluginName";
    }
}
```

The Method `OnEnable` will be called by Synapse when your plugin gets loaded. For example: You can add `Log.Info("Hello World");` to log a `Hello World` message inside your Server Console.

Next-Step is to look into the [Events](https://github.com/moelrobi/Synapse/wiki/Events) to hook them and create your real first plugin. :)