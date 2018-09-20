Our basic idea is a music player for people with dementia and the people in their lives that focuses on connecting people together. For the prototype we need to follow a few guidelines:

* Clarity of action
* Calm computing
* Can be used alone with low txn cost and be used by different agents 
* Be situation aware
* Be discoverable, physically 

We considering multiple versions of music players, and in common they all have to have a way of playing and searching/curating music. For this we will use the following technology, question mark behind means that we may only need it a version of our music player.

### Hardware
* Raspberry Pi 3
   - SD card
   - Power cable
   - Tablet?
   - Keyboard and mouse?
* Speaker
* Voice-kit? 
   - https://goo.gl/syCe9d
* Webcam?
* Beacons?

### Software
* Stream music from Spotify API or Youtube
   - https://developer.spotify.com/documentation/web-api/
   - Example: https://github.com/SamuelWitke/Partify 
* Website: React.js
* App?: React native
* Server on raspberry pi 3 in node.js

## Use music player as a social gathering


## Prototype 1: Music player options 
### QR code: 
Webcam to read the QR code.
Use QR code on records or disks ← can be album art on the other side  (phone).
Use something like zbar( http://zbar.sourceforge.net/) to scan QR code.
### RFID:
Similar to a QR code, but use a card to play a song.
### Voice enabled:
Use natural language to search for songs, can then for example remind person to listen to music when they haven't in a while and is near by.
### Webapp
Have a web app so that multiple people can share songs, this would be the main functionality in the social music player idea.

##Examples and HOWTO
Examples of already existing things:
https://vimeo.com/240128199 
https://www.kickstarter.com/projects/fon/gramofon-modern-cloud-jukebox 
https://www.mopidy.com/ 
http://www.rpimusicplayer.com/ 
https://github.com/RuneAudio/Docs/blob/master/docs/runeui/runeui.md 
http://www.runeaudio.com/ 
https://www.raspberrypi.org/forums/viewtopic.php?t=33111 

HOWTO:
https://www.cnet.com/how-to/turn-your-raspberry-pi-into-the-ultimate-music-streamer/ 
https://www.youtube.com/watch?v=LclEtDfk9qQ 



