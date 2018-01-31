# Welcome to the music-player wiki!

Hi everyone and thank you for visiting my repository and especially my music-player project!

The music-player was born almost a year and a half ago more or less when I realized that I wanted to start an open source project on my own that both let me have fun and learn something on the way. I didn't want to start with something too difficult so I just started with a kind of software that I and people in general use a lot: a music player.

I chosed to work on Linux since is the Operating System I use by default and because it's much much more powerful and flexible than Windows when it comes to Software Development in my opinion. So the software works on *nix platform so far but I might consider to support Windows as well if the project will grow and will be mature enough.

Following are the main functionalities and a brief explanation of what I developed so far.

## GUI as of 31/01/2018
The software comes with some basic UI widgets that allow a basic usage of the player:
* A list on the left where all the song in the current library are loaded.
* A list on the right where all the playlists are listed in order to let the user choose which playlist to listen.
* Volume control in between the two lists.
* A play/pause and a stop button to control the song.
* A slider showing the elapsed time for the current song being played.

## Functionalities as of 31/01/2018

### Songs list
At start up the software walks through the file system rooted at '~/Music' and populates the songs list (on the left) with the title and the artist for each and every song it finds.
At this point a song can be played by double clicking on it and the duration slider starts to move as the time elapses. 
The user can play another song by just double click on it and when a song ends the next one automatically starts.
The volume can be set by the vertical slider.


### Playlists
The list of the playlist, on the right, is populated at startup as well with all the playlists found in '<project_folder>/playlists/'. Currently the only supported format is **.pls** but **m3u** might be supported too in the future.
The songs list is populated with songs found when parsing a playlist that has been selected. After that the user can control the song to play as above.
_Other functionalities will be added._