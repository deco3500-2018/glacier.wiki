## Summary

This prototype makes use of Spotify's broad API and Spotify song urls through a server and a personal Spotify account. Particular commands, such as adding or removing a song from a playlist, or playing such a song, can be sent to the server and then relayed to the player device. The server refreshes with every few songs, so changes to the playlist are kept up to date.

## Description

The server acts like a gateway between clients and the Spotify Connect api. Due to having to use a premium Spotify user with the Connect api, we are required to handle api secrets provided by Spotify in order to authenticate. Since we do not want to distribute these to the clients, we expose a few api endpoints in our server using Express.js instead. 

The server can play, pause, skip, add and remove songs from the playlist, which can happen through the api endpoints form client, the server the calls the Spotify api endpoints to make this happen. We could use a Raspberry Pi to act like a Spotify device using "Raspotify", which we provide as the playing device in the api payload to Spotify.To authorize with Spotify, we use Spotify's oAuth 2.0 "authorization code" protocol using generated secrets from their developer website. This makes us able to fetch a time-limited token for all successive api calls to Spotify like playing songs – until we have to re-fetch a new token.

[Spotify Web API](https://developer.spotify.com/documentation/web-api/)

## Design Changes

This prototype was abandoned when it became clear authentication for Spotify accounts via a remote server (such as a UQ zone) would become slow and difficult to iterate on. Additionally, connecting the server side controls with a front-end user interface was also proving difficult and unfeasible for the short iteration phases we wanted to go through. 

However, this prototype does give direction and considerations for future development. A more robust server that connects to a music library, such as Spotify, is more feasible than the YouTube HTML/PHP prototype. It does raise questions concerning user accounts and how those accounts would access the music library. 