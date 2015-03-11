This script is responsible for listening on file notification change on the "now_playing" file containing now playing song metadata

This script is basically taken from the tutorial of the PyInotify tutorial here:
https://github.com/seb-m/pyinotify/blob/master/python2/examples/tutorial_notifier.py

The only event we are interested in monitoring is **IN_MODIFY**

The script is basic, once we detect modification on "now_playing" file we execute another script [NowPlayingToLcd](https://github.com/benlec/SendNowPlayingToLcd/blob/master/nowplayingtolcd) which is responsible for both reading now_playing file and send metadata info to LCD screen (Display-O-Tron 3000 Screen or another)