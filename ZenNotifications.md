_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenNotifications` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

# What Is This?

This mod automatically plays a soundset whenever a specific text notification is detected.

I originally made this to be used with [SurvivorMissions](https://steamcommunity.com/sharedfiles/filedetails/?id=1988925918), but technically it can be used for any notification and for any purpose.

Here is an example config:

I've included a Git repository for an example treasure config - [click here](https://github.com/ZenarchistCode/ZenModPackExamples/tree/ZenNotificationAudioExample) to see it.

Basically all you need to do is include a variable in your soundset's `.cpp` config that looks like this:

`soundKeywords = "This soundset will be played when this exact text is detected in a notification.";`
