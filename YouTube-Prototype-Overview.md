# Summary: 
This prototype uses YouTube for it's music library. It stores song data, such as name, artist and YouTube URL, in a central database. Each song is assigned to a user, and only that user is able to add or remove it from the playlist. The player takes data from the database and uses it to add playlist songs to page. 
 
**Branch Location:** currently located on the master branch. 

Go to: [Database](#database) 
 | [Player.php](#playerphp) 
 | [User#.php](#userphp) 
 | [Design Changes](#design-Changes)

# Functional Overview (Current)

The main goal of this prototype is to investigate how user's share music with each other. It is not a technology prototype for testing search functions or proximity technology. 

Therefore, this prototype provides users with a predetermined list of songs, selected from top hits of the last four decades, as well songs taken from prior Technology Probes. [Music List](https://github.com/deco3500-2018/glacier/wiki/Music-sources). Additionally, users are provided a "not listening" button instead of a proximity sensor. 

## Database
The database manages song data. _player.php_ and _user#.php_ connect to this database in order to pull and send data to it. Users can only change the selected value of songs through their corresponding user interface. 

### Structure
* **id** – key value
* **songname** – name of the song
* **artist** – name of the singer 
* **url** – originally the YouTube URL, but now the name of its corresponding mp3 in public/videos/...
* **selected** – Boolean value indicating if a user wants it in a playlist or not
* **user** – which user the song belongs to (one, two, three, four) 
* **color** – user color 

## Player.php
On loading the page, the player.php immediately queries the database for any "selected" songs.  It indicates if users are present, or if there are no songs. If there is at least one song present, the player will change to the first song after 3 seconds. 

_No Users_

![No Users](https://i.imgur.com/hjDNp2s.png) 


_With Users_

![Users](https://i.imgur.com/3DmjXiO.png)

 
A php loop uses the results of the initial query to write songs onto the page. The order is randomised each time. If the selected songs change, the page needs to be refreshed in order to rewrite the songs. 

    SELECT * FROM `songs`
    WHERE selected = 1
    ORDER by RAND()

Each song is given their own screen. The main colour indicates which user the song belongs to. 

![Fullscreen song](https://i.imgur.com/5aXXM3v.png)

### Controls
* **Next Song**- Space, Down-arrow, Scroll down
* **Previous Song**- Up-arrow, Scroll Up, Left-arrow
* **Play/Pause**- On-screen controls, Right-arrow
* **Refresh** - Standard refresh methods, Campfire symbol in the top right 

### Plugins 
The fullPage.js plugin is used in this file. It uses css and js to style the page so that individual divs of the specific class (section?) each take up a full screen. In player.php, the plugin is used to assign each song its own 'screen' as well as managing standard HTML auto-play functionality with its own js codebase.

fullPage.js uses the Spacebar and Down-arrow to scroll down, and the Up-arrow to scroll up. 

[fullPage.js site](https://alvarotrigo.com/fullPage/)

[fullPage.js documentation](https://github.com/alvarotrigo/fullPage.js/#fullpagejs)


## User#.php

While testing, users should be given one of four URLs (.../user1.php to .../user4.php). 

<img alt = "user 1" src = "https://i.imgur.com/Ga9g1EE.png" height= "415" width="auto" >
<img alt = "user 2" src = "https://i.imgur.com/TGTWPTk.png" height= "415" width="auto" >
<img alt = "user 3" src = "https://i.imgur.com/eSLK7eJ.png" height= "415" width="auto" >
<img alt = "user 4" src = "https://i.imgur.com/AqcM5Gu.png" height= "415" width="auto" >

***

There are four user#.php pages. They make extensive use of php templates to minimise repetition. The major difference between them is the initial sql query, where user1 queries for songs where user=one, user2 for user=two, etc.

    SELECT * FROM songs
    WHERE user = 'one' 

>The line: user=one changes depending on the user. 

#### mobileContent2.php
This template uses a loop to write the results of the initial query into a checkbox list. Users are then able to go through the list and choose what songs they want. 

![choices](https://i.imgur.com/gbV7HAn.png)

Once completed, the users press submit, and the database is updated to change the selected value from 0 to 1. Their chosen songs are also displayed. 

    UPDATE songs
    SET selected=1 
    WHERE songname='$selectedsid'

>This is query is run in a loop for every checked value, $selectedsid

The only way for a user to make selected=0 is to press "Not anymore". This sets the value to 0 for all the user's selected songs. 

![not anymore](https://i.imgur.com/yD8bxW5.png)

    UPDATE `songs` 
    SET selected = 0 
    WHERE user = 'one'

# Design Changes 

This section details the reasoning behind design changes to the prototype back-end. 

### YouTube to mp3 files

The most significant change for this prototype was moving away from YouTube clips to mp3 files. Not only did this remove a visual element from the design, it also changed and increased back-end processing. There were two main reasons for this: 

1. Music videos from YouTube cannot be properly embedded on a server and then accessed remotely. This may be due to copyright protection or some other form of encryption specific to music videos. In practical terms, this means that the server machine can display embedded music videos, but other devices cannot do the same. 
1. User feedback and Team discussion suggested that the music videos should either be the focus of each "screen" or should not be displayed at all. The team decided Campfire should focus on the music and less on the visual aspect of a song. 

For these reasons, _player.php_ was changed from using embedded YouTube clips to mp3 files. 