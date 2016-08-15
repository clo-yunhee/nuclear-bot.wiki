#How to use NuclearBot?#

##1. Prerequisites##
NuclearBot was written for Java 7 and later versions (Java 8 recommended). It is therefore required to run the bot.
If it isn't installed on your machine, please do install it before proceeding to this tutorial.
NuclearBot reads and writes files from its working directory. It is strongly advised that you move its executable
to a separate folder instead of, for instance, the desktop.

##2. Set up your config.properties file##
To be able to communicate with the Twitch API, the bot needs your username as well as your OAuth token.
More info about the Twitch API [here](http://help.twitch.tv/customer/portal/articles/1302780-twitch-irc).
You can get an OAuth token using [this page](http://www.twitchapps.com/tmi) or on [Twitch Dev](http://dev.twitch.tv).

The bot's configuration happens in the config.properties file. To get a default configuration file, run the program once then close the window.
There should now be a file named "config.properties" in the same folder as the executable.
Open it with an appropriate text editor as default notepad may have problems with line breaks.
Put your Twitch username after twitch_user, and your OAuth token after twitch_oauth_token.
Here is an example configuration file:
![example config.properties file](http://i.imgur.com/TVlYm3r.png)

