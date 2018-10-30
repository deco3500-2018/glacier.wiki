# Conference poster & Promotional Material <img src="http://drive.google.com/uc?export=view&id=1HX3RUVslBZLyEeEWlFzFTKgzIFBy4z6u" alt="Campfire Logo" width="10%" align="right">
<p align="justify">
<img src="http://drive.google.com/uc?export=view&id=19vKgVmqNKtGux6D0JhF_jT2BGHfYjtSs" alt="Campfire Booth" width="80%" align="center">
<br /><br />
<img src="http://drive.google.com/uc?export=view&id=1JDTSaOZJWUqBZ03zyhZG6hlGvTPQRT8P" alt="Campfire Poster" width="80%" align="center">
</p>

# Prototype
## Concept
<p align ="justify">
Campfire is a digital music system that senses proximity to curate music playlists from songs submitted by users and plays them at random to make collaborative song playlists fun, engaging and easy. Comprised of a physical music player and connected to partner mobile applications, we hope to one day make Campfire a music tool to assist People with Dementia (PwD) as they connect with their family and friends. 
</p>

## Development
<p align="justify">
Prototypes have been implemented with a focus on the music-sharing experience. This means that proximity and music-library technology has not been focused on, and has instead been supplemented by simpler methods. 

Two software prototypes were developed during this process. One focused on using Spotify APIs and local server controls, while the other focused on using YouTube clips and basic PHP. The YouTube version became the main prototype because it was easier to iterate on and deploy to a public sphere, and the Spotify prototype required more rigorous and time-consuming authentication. 
</p>

[Spotify Prototype Overview](https://github.com/deco3500-2018/glacier/wiki/Spotify-Prototype-Overview)

[YouTube-MP3 Prototype Overview](https://github.com/deco3500-2018/glacier/wiki/YouTube-Prototype-Overview) 

### UQ Deployment 
<p align ="justify">
For the purposes of testing, the prototype was placed onto a UQ Zone for public access. These instructions cover the steps required for the process. 

With a UQ account: 

1. A UQ zone/server was created with php enabled. [UQ Zone instructions](https://help.eait.uq.edu.au/smartos/webproject/getting-started.html)
2. The source files were transferred onto the zone. 
3. Enabled public access. [UQ PA Instructions](https://help.eait.uq.edu.au/smartos/webproject/sso.html)
> index.html was moved to the very front of the server (https://glacier.uqcloud.net/index.html) to smooth over the landing process. This is not the default set-up
4. Using phpMyAdmin, or similar, create a database called _campfire_ and a table called _songs_
5. Load _songs_ with data from _songs.csv_ 

For a standard deployment method, visit the [YouTube Web App Quick Deployment Page](https://github.com/deco3500-2018/glacier/wiki/YouTube-Web-App-Quick-Deployment).

## Campfire alpha version 
#### Player
[Link to Player.php web interface](https://glacier.uqcloud.net/campfire-mp3/public/player.php) 

1. Use the link to set up the player device. Make sure the device/browser is able to handle both JS and html5 audio tags. 
1. If you are using the Campfire Box, connect the device to the MakeyMakey and insert into the slot. 
1. If there are songs in the playlist, the first song will play 3 seconds after loading. 
1. Press the campfire in the top-right corner to refresh and check for selected songs
* To change song, or move on to the next song, press skip on the Campfire Box, scroll down, or use the down arrow-key. 
* To go back to a song, press back on the Campfire Box, scroll up, or use the up or left arrow-key. 
* To play and pause music press play/pause on the Campfire Box, press the right arrow-key, or use the on screen controls. 

#### User

| [Live User One Interface](https://glacier.uqcloud.net/campfire-mp3/public/user1.php)  | [Live User Two Interface](https://glacier.uqcloud.net/campfire-mp3/public/user2.php) | [Live User Three Interface](https://glacier.uqcloud.net/campfire-mp3/public/user3.php) | [Live User Four Interface](https://glacier.uqcloud.net/campfire-mp3/public/user4.php)
| ------------- | ------------- | ------------- | ------------- |
| <img src="http://drive.google.com/uc?export=view&id=1s7TQYuH1uYJnbtANaY7CmWWZKz4_uEZV" alt="Campfire User 1" width="100%" align="center">  | <img src="http://drive.google.com/uc?export=view&id=12n70Q88ATKMqMkA6knOYwv7i2MMYbL2O" alt="Campfire User 2" width="100%" align="center">  | <img src="http://drive.google.com/uc?export=view&id=1ZDbIudILkydpTpIpHMoigzWyzC2PQDDc" alt="Campfire User 3" width="100%" align="center">  | <img src="http://drive.google.com/uc?export=view&id=1kc1tZiohRHu0e9RADdPuUL3l88ikkKTC" alt="Campfire User 4" width="100%" align="center">  |

1. Use one of the links to load the user interface. 
1. Follow the prompts to choose your music.
1. Select the songs you want to add to the playlist. Press submit to add the music to the playlist. 
1. Turn attention to the player device. Press ‘not listening anymore’ when you leave or stop listening. 


</p>

# Summary
<em>What is the problem space?</em>

<img src="http://drive.google.com/uc?export=view&id=1lQ60hRT7Y992Yh1DAfPkCL4DPxG4Ha0f" alt="Stakeholder - People living with Dementia and their social sub-system" width="35%" align="right">

<p align="justify">
Dementia is an overarching term for diseases that lead to the decline of mental faculties and that which negatively affects the individual's memory, behaviour, and cognitive abilities. With the shared understanding of perceiving the model of context as an emergent feature of the "everyday, cultural, common-sense understandings of the nature of the social world" (Dourish, 2004), we are focusing our domain research on understanding the <em>implications of dementia</em>, as well as the everyday activities of the social sub-system as "it brings to our attention a set of problems about the ways in which context is conceived of in current design practice" and allows us to appreciate "practice as a dynamic process" (Dourish,
2004).
</p>

<p align="justify">
Whilst dementia progression cannot be stemmed or reversed, the behavioural and psychological symptoms can be alleviated, with greater emphasis placed on dementia care. In Australia, about 1.74% of the population are currently living with dementia, and the disease is said to be the "second leading cause of death" (Dementia Australia, 2018). More than ninety percent of People with Dementia (PwD) receive some form of assistance (The National Centre for Social and Economic Modelling NATSEM, 2017).
</p>

# Process
Our process is outlined in greater detail within our [design portfolio](https://github.com/deco3500-2018/glacier/blob/master/Campfire%20Portfolio.pdf)
1. **Contextual inquiry and domain research** - established a space for positive experiences between carers and PwD.
1. **Early Ideation** - Concluded that our prototype would use music in some form in order to accomplish this goal, with design guidelines set up in relation to our domain to support this.
1. **Technology Probe 1** - A music system was set up in a household and used by the family for a period of days. [Technology Probe I](https://github.com/deco3500-2018/glacier/wiki/Technology-Probe-I)
1. **Ideation 2** - Analysed TP1 results, concluded that a shared-music player, where participants all contribute to the music being played, was a viable design direction.
1. **Technology Probe 2** - Found that there were specific expectations for a music player, and that it can be used to encourage sociability. [Technology Probe II](https://github.com/deco3500-2018/glacier/wiki/Technology-Probe-II)
1. **Development** - started working on two software prototypes, that used Spotify and YouTube libraries respectively. Switched focus to the YouTube prototype.
1. **Prototype Build** - Used a MakeyMakey and laser cut cardboard to create a physical interface
1. **User Testing** - Tested the prototype several times. Tech Probe 3 used the YouTube Prototype and looked at user interactions with a central playlist. Highlighted other ways the system could be used. Tech Probe 4 investigated user interactions with a physical interface. Concluded that a physical interface should enhance the minimum expected features of a music player. It should not detract from them. 

    [Technology Probe III](https://github.com/deco3500-2018/glacier/wiki/Technology-Probe-III). [Technology Probe IV]()

9. **Development** - Iterated the physical interface and structural material from cardboard to wood. Focus on making buttons user-friendly according to our PwD design guidelines.

# User testing

<p align="justify"> Our user testing at the showcase revealed that many users understood the conceptual links between our device and application to people with dementia and their carers. The summary of conversations (semi-structured) are below and analysed in greater detail further on.</p>


## Results

</br></br>
<img src="https://i.imgur.com/HnV4zTC.jpg" alt="User testing of Campfire" align="right" width="40%">

<p align="justify">
P01 (student participant):
* Music player box is reminiscent of an old time music box player, the sort with a ballerina inside.
* Liked the colour coordination.
 
P02 (informed expert):
* Prompts are essential as you get older, things like names and photos can really help.
* Curating photos can be a useful activity.
* Artefacts are better for discussion, reading and naming things can help them last longer in the minds of the person with dementia so labels are very important.
* Questioned whether you needed to know whose song it is in order to truly engage with the activity, as she thought that the most important part was why the person chose the song.
* Factoring in questions to ask conversations and places and spaces in photographs too.
* Overall, said that she really liked the concept and build of the simple music player and told us to look into the example from Bristol for accessibility as their buttons were much bigger.
* Suggested that we discuss with a researcher at The University of Queensland if we wanted to test at Aveo (a retirement village).
 
P03 (industry professional):
* Really liked the concept overall and thought it was a simple, novel approach.
* Thought that it was hard to gauge the success of the product without true user testing with the demographic.
 
P04 (industry professional):
* Thought that the integration with the application and main player was done well and liked the theme and branding ("It ties it all together).
* Thought that user testing would help us moving forward as we might pivot direction with our audience.
* Suggested we more thoroughly test our design guidelines and accessibility for our product before testing with the vulnerable population.

</p>

## Analysis

<p align="justify"> 
Analysis of the testing session overall indicated that most users understood and could appreciate the purpose and concept as created to test with multi-person/generational households and to later potentially apply learnings to a product developed for people with dementia. Many users did however give general feedback that they thought testing with people with dementia would be an essential next step. Most participants enjoyed the novel and tangible elements of the product, reflecting our own observations during testing of the final prototype with a multi-person/generational household, although one expert user did indicate that the button size and functionality would be problematic for our intended true end user or the elderly. Aspects of the digital interface were similarly appreciated, with most participants focusing on the colour coordination and approving of this, however our expert user did also ask whether we needed to list who the song had been chosen by on the screen.</p>

<p align="justify"> In terms of observations, we noted that the nature of the showcase made it difficult at times to properly test the multi-person aspect of the device, with our team often having to fill in as a 'second' account user in order to better demonstrate the functionality of the device. However, other than this minor hiccup it was found that most users were able to quickly understand how to load up the page on their mobile phone application and the overwhelming majority of users found that it was incredibly easy to use the physical product itself which is very promising for our team moving forward if we hope to apply these learnings.</p>

## Iteration/Changes

<p align="justify"> 
From the feedback provided at Showcase and with our final prototype testing with a large family, accounting also for our observations, we would change the following aspects of the product moving forward:

* Investigate whether buttons could be redeveloped so as to allow for easier tangible interactions for the elderly and people with dementia
* Test the removal of user listed on the screen when their song comes up
* Do a heuristic evaluation of our phone application to test for accessibility or usability issues more thoroughly.

This would be in tandem with our other steps moving forward, which include:
* Working more closely with a multi-person/generational household to test the aforementioned steps and develop better functionality and a more closely working product
* Act as 'expert users' using empathy exercises and harnessing the knowledge and consultations with experts in order to have our early prototype 'approved'
* Then finding a way to test with people with dementia and/or the elderly in order to conduct a condensed 'participatory design' style of redesign so as to incorporate as much lived experience or feedback from this demographic

We believe that in following the above steps (or a suitable variation of it) will help us best deliver a meaningful product that truly helps people with dementia connect with their loved ones and extended family and friends networks to create positive emotional connections. </p>

# Team Glacier <img src="http://drive.google.com/uc?export=view&id=12sjlZ6w9ZnHw1xcyiO0GUscfp7qK94o8" height="90" alt="Team Glacier Logo" align="right">
<p align="justify">
<em>Team allocation of tasks</em></p>

* Nate - Digital prototype coding/build, contextual inquiry research, user testing, writing & proofing
* India - Cardboard build, contextual inquiry research, user research protocols, user testing, writing & proofing
* Gladys - Physical wood build, user research protocols, contextual inquiry research, user testing, writing & proofing
* Tiril - Spotify research, digital prototype coding/build

</p>