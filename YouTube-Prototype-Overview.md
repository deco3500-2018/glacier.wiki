## Summary: 
This prototype uses YouTube for it's music library. It stores song data, such as name, artist and YouTube URL, in a central database. Each song is assigned to a user, and only that user is able to add or remove it from the playlist. The player takes data from the database and uses it to add playlist songs to page. 
 
**Branch Location:** currently located on the master branch. 

## Functional Overview (Current)

### Database
The database manages song data. _player.php_ and _user#.php_ connect to this database in order to pull and send data to it. Users can only change the selected value of songs through their corresponding user interface. 

#### Structure
* **id** – key value
* **songname** – name of the song
* **artist** – name of the singer 
* **url** – originally the YouTube URL, but now the name of its corresponding mp3 in public/videos/...
* **selected** – Boolean value indicating if a user wants it in a playlist or not
* **user** – which user the song belongs to (one, two, three, four) 
* **color** – user color 

### Player.php
On loading the page, the player.php immediately queries the database for any "selected" songs.  It indicates if users are present, or if there are no songs. If there is at least one song present, the player will change to the first song after 3 seconds. 

_No Users_

![No Users](https://i.imgur.com/hjDNp2s.png) 


_With Users_

![Users](https://i.imgur.com/3DmjXiO.png)

The colours indicate which users have contributed to the playlist. 



***
A php loop uses the results of the initial query to write songs onto the page. The order is randomised each time. If the selected songs change, the page needs to be refreshed in order to rewrite the songs. 

    QUERY 1

Each song is given their own screen. The main colour indicates which user the song belongs to. 

![Fullscreen song](https://i.imgur.com/5aXXM3v.png)

#### Controls
* **Next Song**- Space, Down-arrow, Scroll down
* **Previous Song**- Up-arrow, Scroll Up, Left-arrow
* **Play/Pause**- On-screen controls, Right-arrow
* **Refresh** - Standard refresh methods, Campfire symbol in the top right 

#### Plugins 
The fullPage.js plugin is used in this file. It uses css and js to style the page so that individual divs of the specific class (section?) each take up a full screen. In player.php, the plugin is used to assign each song its own 'screen' as well as managing standard HTML auto-play functionality with its own js codebase.

fullPage.js uses the Spacebar and Down-arrow to scroll down, and the Up-arrow to scroll up. 

[fullPage.js site](https://alvarotrigo.com/fullPage/)

[fullPage.js documentation](https://github.com/alvarotrigo/fullPage.js/#fullpagejs)


### User#.php

While testing, users should be given one of four URLs (.../user1.php to .../user4.php). 
![very good|512x397](https://i.imgur.com/Ga9g1EE.png) ![user 2](https://i.imgur.com/TGTWPTk.png) ![user 3](https://i.imgur.com/eSLK7eJ.png) ![user 4](https://i.imgur.com/AqcM5Gu.png)

There are four user#.php pages. They make extensive use of php templates to minimise repetition. The major difference between them is the initial sql query, where user1 queries for songs where user=one, user2 for user=two, etc.

    QUERY 2

The line: user=one changes depending on the user. 

#### mobileContent2.php
This template uses a loop to write the results of the initial query into a checkbox list. Users are then able to go through the list and choose what songs they want. Once completed, the users press submit, and the database is updated to change the selected value from 0 to 1. 

    QUERY 3

The only way for a user to make selected=0 is to press "Not anymore". This sets the value to 0 for all the user's selected songs. 

    QUERY 4
