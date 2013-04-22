# How the plugin works (page in preparation for v0.8 release)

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

 - Right click to search for missing covers

![Imgur](http://i.imgur.com/QmHzi.png)

 - Right click to add albums or tracks to Playlists

![Imgur](http://i.imgur.com/gN6Xd.png)

 - Display tracks for an album

![Imgur](http://i.imgur.com/TFzgM.png)

 - Find additional coverart using the power of Google

![Imgur](http://i.imgur.com/swQ7R.png)

Either double-click the picture or drag-and-drop to update the coverart for the selected album

*tip* - https://github.com/fossfreedom/coverart-browser/wiki/How-to-find-great-coverart

Tailor the search for album covers:

![Imgur](http://i.imgur.com/N7cy6.png)

The cover-view accept images dropped from nautilus (for example) or URLs from the web.

 - Display mini-toolbar options in left, main-view or right side of Rhythmbox

![Imgur](http://i.imgur.com/s8R3jOg.png)

 - Various Sort options & Filters (Playlist, Genre & Decade

![Imgur](http://i.imgur.com/lrhWFj4.png)

 - Rate whole albums to play your favourite albums & tracks from albums

![Imgur](http://i.imgur.com/k0rTU.png)

Then use the Favourites Threshold in the plugin preferences...

![Imgur](http://i.imgur.com/XdzXfhc.png)

... to enable you to play your favourite albums and tracks in those albums:

![Imgur](http://i.imgur.com/0fnzv.png)


Lets say you have given some albums a rating - 5 stars, 4 stars, 3 stars etc.

You select lots of albums - right click and choose "add favourites to playlist" - only those albums that have a favourite rating are added to the playlist.

You can adjust this in the preferences - favourites threshold. If you set a threshold of - for example - 3 stars, then only albums rated 3 stars and higher are added.

You can fine-tune this with individual tracks - lets say you have 10 tracks in an album. You like only 5 of them. Give the 5 tracks a rating. Then you can play, queue or add just those "favourite" tracks to a playlist.


 - Define your own preferences - various general options

![Imgur](http://i.imgur.com/Q7xcYbZ.png)

 - Define your own preferences - various cover display options

![Imgur](http://i.imgur.com/wlxY4fu.png)

 - Define your own preferences - various toolbar options

![Imgur](http://i.imgur.com/4TMjuC5.png)

 - Define your own preferences - various coverart search options

![Imgur](http://i.imgur.com/nht5VLR.png)

 - Display the name and artist for covers

![Imgur](http://i.imgur.com/3xDfI.png)

Configure the number of characters to display and whether to ellipsize long artist names/album names via the plugin preferences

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

 *Tip* - https://github.com/fossfreedom/coverart-browser/wiki/How-to-find-great-coverart

 - icon-tooltip shows all the track artists for multi-artist albums
