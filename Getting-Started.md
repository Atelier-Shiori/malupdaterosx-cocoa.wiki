You have downloaded MAL Updater OS X and you don't know what to do. Here are some simple steps to get it working.

You must right click > Open the application before running this program if Gatekeeper is enabled. When I have a job, I will add a Developer ID to this program so that people with Gatekeeper enabled won't have to do this step.

Note that if you running MAL Updater OS X 2.2.1, it's no longer possible to go back to the older version as the database structure will be upgraded when you update. Attempting to launch a message will show an error stating that the persistent storage cannot be loaded. If you want to revert, you should backup the database that is contained in ~/Library/Application Support/MAL Updater OS X. If you don't mind losing your Scrobble history, just remove that folder.

Yes, the API functions uses [HTTPS](http://en.wikipedia.org/wiki/HTTPS) by default, meaning that any Unofficial MAL API requests will be encrypted.

# 1. Set your User name and Password
In 2.2, MAL Updater OS X will prompt you to open the Preference Window. If you choose to do so, it will take you to the Login Preferences.

You should see a notification stating that you should save your account information first. To do this, click the Fox icon on the Menu bar, Click Preferences and then click Login. Then type your MyAnimeList Username and Password and then click Save Login.
![](http://skitch.chikorita157.com/step1.jpg)

If you changed your password, just press the reauthorize button to verify your login and create a new token.

# 2. Start the Scrobbler
To do this, click on the Fox icon and then click "Start Scrobbling." The program will start checking for playing files every 5 minutes and if a video file is playing, it will do its magic. Once updated, if the same video file is playing or an earlier episode, it will not update the list.

Also, you can scrobble on demand by choosing the Update Now option on the menu

Here are the supported players:
* mplayer (for MPlayer OS X Extended, MPlayerX or any variant)
* mpv (fork of Mplayer 2 and Mplayer)
* qtkitserver/Quicktime Player (for Quicktime Player if you playing only mp4 files)
* VLC (for Video Lan Player)
* Kodi (For Kodi, formerly XBMC, only supports local file detection unless you enable Kodi/Plex Theater JSON RPC Support in Advanced Preferences)
* Plex Theater (2.2.5 or later) via JSON-RPC API.
* Other Movie Players for the Mac that is also supported: SMPlayerX, Squire and Movist along with programs that stream to Airplay/Chromecast that use ffmpeg such as Beamer (2.2.10 or later).

For stream detection, only Crunchyroll, Daisuki, AnimeNewsNetwork, Viz, Animelab, Funimation, Netflix, Viewster, MyAnimeList and Plex.tv (locally and through plex.tv/web/app) is supported under Safari (including Webkit), OmniWeb, Roccat and Chrome. If you want your favorite streaming site supported, add a issue and include the URL and exact page title for the show you are watching on that site and I will add it.

Below is a streaming site compatibility list.

**Site** |**Safari (including Webkit)**|**Chrome (including Chromium)**|**Omniweb**|**Roccat**
:-----:|:-----:|:-----:|:-----:|:-----:
Crunchyroll|Y|Y|Y|Y
Daisuki|Y|Y|Y|Y
Anilab|Y|Y|Y|Y
Anime News Network|Y|Y|Y|Y
Viz|Y|Y|Y|Y
Funimation|Y|Y|Y|Y
MyAnimeList|Y|Y|Y|Y
Wakanim|Y|Y|Y|Y
Netflix|Y|Y|Y|Y
Viewster|Y (1)|Y|N|N
Plex (2)|Y|Y|Y|Y

1. Recent versions of Safari has Javascript execution disabled for Apple Events. You need to enable this in the "Developer" Menu. This option can be enabled in Preferences in the Advanced options
2. Plex Stream detection do not support Plex agents. This is because it obscures the title and episode number. You must set the library to use Personal Media agent so the scrobbler can recognize the title properly.

Hint: You can have scrobbling start automatically by enabling the "Start Scrobbling at Startup" option in General Preferences.

# MAL Updater OS X was unable to find the title to update? Help!
Sometimes, MAL Updater OS X can't find some titles due to the Unofficial MAL API limitations. To update this title, you will have to manually find it. To do this, click on the MAL Updater OS X icon and then click Find Unrecognized Title. From there, use the search box to find the correct title on MyAnimeList, select it and click OK. This will create an exception/override rule and the title should now update properly.

In 2.2.10, you can use the Hummingbird.me Search API, which will give accurate matches.

# Other Things
Once a title is updated, you can update the status or rating by clicking the Edit Status button on the toolbar in the Status Window or going to Last Scrobbled > Edit Status from the menu.
# Other Preference Options
## API Settings
Allow you to set a new Atarashii-API or Unofficial MAL API URL required for this program. You can test the API using the Test API button. This option is for advanced users only and you should use the default URL. Change this if you have a Atarashii-API endpoint running on your local machine.

Once MAL Updater OS X uses any of the functions of version 2.0 of the API from Atarashii-API, Unofficial MAL API will be unsupported.
## Scrobbler
* Start MAL Updater OS X at Startup: As the name suggests, if enabled, MAL Updater OS X will start when your Mac starts up.
* Confirm new titles before adding/Confirm before updating title - If any of these options are enabled, MAL Updater OS X will ask you if you want to add a new title or update an existing one before applying the update. This can be helpful if you want to check if the scrobbler is detecting the right title before applying it. If not, you can always correct it. Correcting will automatically confirm the update with the correct title.
* Start Scrobbling at Startup: As the name implies, it will start the scrobbler up automatically at program startup
* Cache Found Show IDs: (Enabled by default) MAL Updater OS X will cache the found show ID with the detected title to reduce the time needed to update your list. This program will only record the title MAL Updater OS X detects from the video player and won't save any file names. If you don't want this, just uncheck this.
* Use Hummingbird.me Search API - MAL Updater OS X will search for the title using the Hummingbird.me search API, which also provides alternate titles and such to improve recognition accuracy along with providing the MAL ID. Not enabled by default. (2.2.10 or later)
* Clear Search Cache: While it's unlikely, if you experiencing problems with the program updating the wrong title or any other issues, you can clear the search cache.
* Enable Auto Exceptions: Read more about it on [this page](https://github.com/chikorita157/malupdaterosx-cocoa/wiki/About-Automatic-Anime-Exceptions)

## UI Settings

If changed, MAL Updater OS X must be restarted to take effect.
* Disable Yosemite Titlebar - If enabled, the old style window titlebar.
* Disable Vibrance - If enabled, Yosemite Vibrance transparency effect will be disabled.

# Hotkeys
This allows you to specify four different hotkeys for common functions such as toggling automatic scrobbling, on demand updating, confirming a title and showing the status window.

# License
MAL Updater OS X is licensed under the New BSD License. You may make modifications to the program or release your own versions as long the copyright remains in tact on the About Screen and the Source Code. Note that other libraries and helper tools may have different licenses. Refer to them by looking at the Credits page of this wiki.

Copyright © 2009-2015, Atelier Shiori.
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met: 

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer. 

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution. 

3. Neither the name of the Atelier Shiori nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.


THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.