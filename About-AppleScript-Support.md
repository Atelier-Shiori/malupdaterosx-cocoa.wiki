Starting in 2.2.7, MAL Updater OS X now have AppleScript scripting support. In short, it's possible to use currently playing information with other applications like IRC clients, twitter clients, and other third party applications.

MAL Updater OS X has three Applescript commands you can use. Here is all of these commands from the AppleScript scripting dictionary for MAL Updater OS X.

## MAL Updater OS X Suite

**getstatus** _v_ : Returns the currently playing status information.

**getstatus**

→ text : Currently playing information in JSON. If there is nothing playing, it will return a blank array.

Example: 
```json
{"id":"dungeon-ni-deai-wo-motomeru-no-wa-machigatteiru-no-darou-ka","scrobbledactualtitle":"Dungeon ni Deai wo Motomeru no wa Machigatteiru no Darou ka","source":"mplayer","scrobbledtitle":"Dungeon ni Deai wo Motomeru no wa Machigatteiru no Darou ka","scrobbledEpisode":"11"}
```

**scrobblenow** _v_ : Tells MAL Updater OS X to perform an on demand scrobble.

**toggleautoscrobble** _v_ : Tells MAL Updater OS X to toggle the auto scrobble state.