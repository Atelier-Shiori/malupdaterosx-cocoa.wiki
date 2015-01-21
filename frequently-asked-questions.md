## Why did you made this program?
I finally decided that I wanted to make a scrobbler program similar to MAL Updater for Windows. While there is a version that was made in Ruby and launched every 10 minutes with Launchd, I wanted to make a more user friendly version that everyone can use. Thus, I learned some Objective-C (I ditched Realbasic since it's a bloated language and only used Carbon) and with some trial and error, I released the first 2.0 version in August of 2010. While the program was put in hiatus in 2012, development was resumed in 2014 as I started hosting the Unofficial MAL API on my own server with SSL encryption enabled.

## What happened to MAL Client OS X?
Considering that Realbasic is a mess to program with without buying plugins, I decided to discontinue development for it. A replacement done in Objective C will be made whenever I feel like it (shouldn't be overly difficult), but it will be renamed to MAL Updater OS X Library. It will only do library management functions.

## How does it work?
MAL Updater OS X will check for playing media every five minutes as long Auto-Scrobble is turned on or on demand. When it starts checking, it will use a unix command lsof to find if there are playing media files in a media player. If so, it will parse the filename of the media file that is playing and use it to update your MyAnimeList. 

MAL Updater OS X also works with legal stream sites. It will check all the tabs open in Chrome or Safari (via the Scripting Bridge) and check if a user is watching a show on a site like Crunchyroll. It will parse that information to update your list. Stream support only supports the English version of the site.

## How lightweight it is?
The program is currently 2.8 MB and will use around 13-25 MB of memory in most cases. It's reasonably light on memory resources. Average memory usage is around 20 MB, but more optimizations will be done in the future.

## Will there be multi language support?
Soon, I need to make the strings localizable, which shouldn't be difficult.

## What players you support?
mplayer (all variants), mpv, SPlayerX, VLC and Quicktime.

2.2 adds support for Kodi (formerly XBMC). I will add more players by request.

## Will be torrent support?
Not in the foreseeable future as the trend is shifting towards legal streaming (which MAL Updater OS X supports)

## About Streaming Support?
Yes, MAL Updater OS X supports Crunchyroll, Daisuki, AnimeNewsNetwork video player, Viz and Animelab in Safari, Webkit and Chrome (other OS X browsers will be added if needed). Netflix detection only works in Safari or Webkit. Please note that legal stream detection only works when the site is set to English.

The detectstream helper tool is open sourced and licensed under the GNU Public License version 3, so you can use it in any of your OS X projects, as long the client you are releasing is also open source and licensed under a GPL compatible license. If you are developing an extension for legal stream detection and decide to borrow some of my work (as in the Regular Expressions), you must open source that extension or you will be violating the GPL.

Want your favorite streaming site supported? I want to get Funimation supported (will only work in Safari though since it requires HTML scraping), so if anyone has a subscription and want to provide the page source code and URL to an episode stream, please share on the MAL Updater OS X club forum or file an issue for this repo.

## Why my video file is not being detected properly?
Due to variances in fansub groups naming their files, there is a possibility that some files won't detect the title and episode properly. Furthermore, MAL Updater OS X might not be able to find the detected title. If it's a title issue, try adding the detected title to the Anime Exceptions List and find the correct title to override it. If it cannot detect the episode number properly, it's an issue with how the file is named. Rename it and try again. Refer to the suggested naming conventions as seen [here](https://github.com/erengy/anitomy/blob/master/README.md).

Do not report file name recognition problems! I cannot fix them since MAL Updater OS X now uses Anitomy for file name parsing and I do not maintain that project.  

## Why MAL Updater OS X gives me a message "Unofficial MAL API is unaviliable. Contact the Unofficial MAL API Developers?"
That means the host is down as we are now hosting our own Unofficial MAL API. If you have problems using the app, update to 2.1.3 and reset the API URL.

However, if you find that the API URL is dead, you may host your own Unofficial API and it will still work with the application providing you have a Virtual Private Server or a virtual machine with Apache and PHP (You will need to apply for your own user agent with MyAnimeList). "More infomation here":https://bitbucket.org/ratan12/atarashii-api

Also note that even if the unofficial MAL API might be up, you may not be able to update in an event that MyAnimeList goes under maintenance. If so, try performing the update later.

## Why MAL Updater OS X doesn't support Lion or Snow Leopard?
MAL Updater OS X uses some APIs such as Sharing Services that is not supported under Lion. Also, this program has fully transitioned to Automatic Reference Counting and Snow Leopard has poor support for that. Therefore, you need to upgrade. However, you should be able to upgrade to the latest OS X version (Mavericks and Yosemite) for free.

2.1.4 is still available if you need it, but for the best experience and better detection of titles (plus legal stream detection), please upgrade to the latest OS.

## About Hummingbird.me Support?
Use Hachidori instead, which is the same program like MAL Updater OS X, but made just for that service.

## Why Hachidori contains more features than MAL Updater OS X?
As of 2.2, both programs have about the same features, except for site-specific features such as notes and privacy support.

## How do I build?
* Install Xcode (XCode 6.1 or later required)
* Get the source by typing `git clone https://github.com/chikorita157/malupdaterosx-cocoa.git` in the terminal
* Open the directory in the terminal and type `xcodebuild`. The built application is in build/Release