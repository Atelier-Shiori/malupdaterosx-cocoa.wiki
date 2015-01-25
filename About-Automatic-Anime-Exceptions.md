![how it looks in preferences](http://skitch.chikorita157.com/malupdaterhelp/autoexceptions.jpg)

Since some groups have odd episode numbering schemes, especially with series that has split seasons, it can cause MAL Updater OS problems with certain titles since the detected episode exceeds the total episodes. While 2.2.1 introduces episode offsets to the Anime Exceptions, some people would rather have this process automated. Auto Anime Exceptions is the solution to this.

# How to enable
By default, Auto Anime Exceptions is disabled by default. To enable it, go to Preferences and check "Enable Auto Exceptions." When enabled, it will retrieve an exception list from the internet. Afterwards, this list gets upgraded once a week when you scrobble to ensure you have the latest exceptions data. Disabling it will give you an option to clear that data if you don't want to use this feature.

# How it works
Using the group name from the video file name, it will check if there is any special rules (this includes legal streaming sites). Afterwards, it applies them before doing the update process.

# Will MAL Updater OS X send data if I use this feature?
No. It just retrieves a list from a server and add entries that does not exist.

# How can I contribute to the Auto Exceptions Data?
Auto Exceptions Data relies on data from other people. You can help us out by filling out [this form](https://docs.google.com/forms/d/1Pb-VcfTKenjPzZNo0fP5_fNgJ1G0mCIfcRUmwTnPQXM/viewform?usp=send_form). To generate the JSON data, [download and run this tool](https://github.com/chikorita157/autoexceptionshelper/releases/download/1.0/Auto.Exceptions.Helper.zip).

The latest Auto Exceptions data can be seen [here](https://gist.github.com/chikorita157/c0bd93d061bb4c5fb081/raw/autoexceptions.json) as a raw file or on [gist](https://gist.github.com/chikorita157/c0bd93d061bb4c5fb081). The contents of this file is licensed under the <a href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International license</a>. You may use this JSON file and modify it as you like as long you give attribution.

## Steps
1 Unzip and open the Auto Exceptions Helper.

![screenshot](http://skitch.chikorita157.com/malupdaterhelp/helper1.jpg)

2 Specify where to get the detected title information from. The first button allows you to detect from an existing video file and the second, from an open stream on a legal streaming site such as Crunchyroll. 

![screenshot](http://skitch.chikorita157.com/malupdaterhelp/helper2.jpg)

3 Find the correct title. If you know the title as shown on MyAnimeList, just type it in. Otherwise, you can search for it (it will also fill in the threshold).

![screenshot](http://skitch.chikorita157.com/malupdaterhelp/helper3.jpg)

4 Specify the offset of the episode of the irregularly numbered file. For instance, for the scrobbler to recognize Fate/zero Episode 20 as a part of the second season, you need to find the total episodes for the first season, which is 13. The offset will subtract the detected episode number with the offset to get the correct episode number.

![screenshot](http://skitch.chikorita157.com/malupdaterhelp/helper4.jpg)

5 Specify Threshold, if it's not filled in. Lastly, export the JSON and copy the contents into the form.