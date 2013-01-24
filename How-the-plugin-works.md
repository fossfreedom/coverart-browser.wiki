# How the plugin works

- Click the new CoverArt source button (left hand side of screen)
 - Albums are displayed as clickable buttons containing their album cover
 - Right click menu option to play, queue & search for coverart for an album.

![Imgur](http://i.imgur.com/cGUTr.png)

 - multi-select albums to play, queue, add to playlists, search for covers and edit properties

![Imgur](http://i.imgur.com/Od0Bc.png)

 - Right click to see and edit the properties for an album:

![Imgur](http://i.imgur.com/U1YyX.png)

*hint* - Select multiple albums - change both the album name and album artist and all the tracks for 
  the selected albums will be combined under one album.

 - locale support has been added to display text in your native language.

**HELP WANTED** - We need your help to translate - please help out! (see below)

 - Filter your albums

![Imgur](http://i.imgur.com/1QEfH.png)

 - Open Coverart Browser from playlist, music queue or music library views

![Imgur](http://i.imgur.com/i7rGj.png)

 - Right click to search for missing covers

![Imgur](http://i.imgur.com/QmHzi.png)

 - Right click to add albums or tracks to Playlists

![Imgur](http://i.imgur.com/gN6Xd.png)

 - Display tracks for an album

![Imgur](http://i.imgur.com/TFzgM.png)

 - Find additional coverart

![Imgur](http://i.imgur.com/swQ7R.png)

Either double-click the picture or drag-and-drop to update the coverart for the selected album

Tailor the search for album covers:

![Imgur](http://i.imgur.com/N7cy6.png)

The cover-view accept images dropped from nautilus (for example) or URLs from the web.

 - Display Filter and sort options in left or right side of Rhythmbox

![Imgur](http://i.imgur.com/MDfCP.png)

 - Optional extra genre filter & new sort options by Favourite Rating and Album Year

![Imgur](http://i.imgur.com/xJIN9.png)

 - Rate whole albums & individual tracks to play your favourite albums & tracks from albums

Rate your albums:

![Imgur](http://i.imgur.com/k0rTU.png)

Rate your favourite tracks:

![Imgur](http://i.imgur.com/JWNVH.png)

Then use the Favourites Threshold...

![Imgur](http://i.imgur.com/SMyrL.png)

... to enable you to play your favourite albums and tracks in those albums:

![Imgur](http://i.imgur.com/0fnzv.png)


Lets say you have given some albums a rating - 5 stars, 4 stars, 3 stars etc.

You select lots of albums - right click and chose "add to rated playlist" - only those albums that have a rating are added to the playlist.

You can adjust this in the preferences - favourites threshold. If you set a threshold of - for example - 3 stars, then only albums rated 3 stars and higher are added.

You can fine-tune this with individual tracks - lets say you have 10 tracks in an album. You like only 5 of them. Give the 5 tracks a rating. Then you can play, queue or add just those "favourite" tracks to a playlist.


 - Define your own preferences

![Imgur](http://i.imgur.com/rro0A.png)

 - Display the name and artist for covers

![Imgur](http://i.imgur.com/3xDfI.png)

 - Define your own Genre lookups

By default the plugin will try to match genres in your collection and display the correct genre-icon.  
If you have custom genre names, then you can add them to the file `po/popups.xml`.

You'll see in that file a section

     <alt>
     ...
     </alt>
     
You can define a language specific alternative genre section like this:

     <alt xml:lang='fr'>
     ....
     </alt>
     
Remember to raise an issue on GitHub if you want your custom genres wrapped up in the next release of this plugin

 - Find embedded covers

 New plugin (Edit - Plugins - CoverArt Embedded Cover Search).  When enabled, searches for cover images embedded in tracks within an album.

 *Tip* - untick the default Cover Art Search plugin if you only want to force the search for embedded covers. 

 - icon-tooltip shows all the track artists for multi-artist albums
 - ... and a number of bug-fixes as well.