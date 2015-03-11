The shairport script provided in my repository is simply the modified original shairport daemon script provided by the shairport product here : https://github.com/abrasive/shairport

The changes made on this script are all marked with the **#NOWPLAYINGTOLCD** comment so you'll easily find what you need to change/control in order to make it work for you.

Here are the modifications

**1. Set Airplay Receiver Device Name (your Rpi)**

You need to change this line

`AP_NAME=HifiBerry #NOWPLAYINGTOLCD`

This is where you'll setup the name of your raspberry Airplay receiver as you want it to appear when you want to send audio Stream to it.

It's the name you see here on your source device

![Airplay Receiver Device Select](http://i.kinja-img.com/gawker-media/image/upload/s--jgQsa6Xg--/c_fit,fl_progressive,q_80,w_320/18ixink5u53c1png.png)

**2. Configure ShairPort Daemon to Output Metadata to a given directory**

You need to change/add these two lines

`METADIR=/home/pi/Airplay/shairport/metadata #NOWPLAYINGTOLCD` <- Directory Name (var)

`DAEMON_ARGS="--daemon --pidfile $PIDFILE --log $LOGFILE --meta-dir=$METADIR" #NOWPLAYINGTOLCD` <- Command line to add Metadata Output

**3. Modify the do_start() method so that Shairport will clean up the lingering metadata info on startup (song info and covers) and start monitoring metadata change**

you need to add this block of code

`# Delete Now_Playing File Contente on Shutdown`
`truncate /home/pi/Airplay/shairport/metadata/now_playing --size 0 ##NOWPLAYINGTOLCD`
`# Delete all Cover files too`
`rm /home/pi/Airplay/shairport/metadata/*.jpg ##NOWPLAYINGTOLCD`
`# Start monitoring metadata change and send info to LCD`
`sudo python /home/pi/Airplay/shairport/metadata/checkmetachange.py #NOWPLAYINGTOLCD`



