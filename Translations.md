# Translations

If you want to add a Translation Option to Your Plugin can Synapse help you with this.
Your Main Plugin class which inheritance from Synapse.Plugin has a Translation Class.
You can create a Translation with it and only need to create a Dictionary with a Key how you want to name the Translation and the Value which are the default translation.
Then you can just use this.Translation.CreateTranslations(dictionary) and the default translation will be written in \Synapse\ServerConfigs\Server-7777\PluginName-translation.txt.
With this.Translation.GetTranslation(Key) can you get the Translation and if the .txt was changed you get the new Translation

Example:
```
using Synapse;
using using System.Collections.Generic;;

namespace Example
{
    public class Example : Plugin
    {
        public override void OnEnable()
        {
            var translations = new Dictionary<string, string>()
            {
                {"commandfailed", "You have no permission to use this command!"},
                {"commandsucces", "Command was executed!"}
            }

            this.Translation.CreateTranslations(translations);

            string commandfailed = this.Translation.GetTranslation("commandfailed"); // if the translation.txt is not changed this will be "You have no permission to use this command!" else it is what is written in the translation.txt
            string commandsucces = this.Translation.GetTranslation("commandsucces");
        }

        public override string GetName => "YourPluginName";
    }
}
```