## How the plugin works

 - Click the new CoverArt source button (left hand side of screen)
 - Albums are displayed as clickable buttons containing their album cover
 - Right click menu option to play, queue & search for coverart for an album.

![Imgur](http://i.imgur.com/KVpLsua.png)

 - Choose to display using flow-view

![Imgur](http://i.imgur.com/CYF4Xkh.png)

 - Choose to display using Artist-View

![Imgur](http://i.imgur.com/L0C2LW5.png)

 - multi-select albums to play, queue, add to playlists, search for covers and edit properties

![Imgur](http://i.imgur.com/zsGsi9W.png)

 - Play random albums from the current filtered list

![Imgur](http://i.imgur.com/3JeAaq1.png)

 - Use Quick Artist Filter to narrow your albums

![Imgur](http://i.imgur.com/xtAJEJm.png)

 - Right click to see and edit the properties for an album:

![Imgur](http://i.imgur.com/U1YyX.png)

*hint* - Select multiple albums - change both the album name and album artist and all the tracks for 
  the selected albums will be combined under one album.

 - Filter your albums

![Imgur](http://i.imgur.com/1QEfH.png)

 - search for all missing covers

![Imgur](http://i.imgur.com/YQSOU7o.png)

 - Right click to add albums or tracks to Playlists

![Imgur](http://i.imgur.com/KVpLsua.png)

 - Display tracks for an album

![Imgur](http://i.imgur.com/TFzgM.png)

 - Export albums and embed coverart

![embed](http://i.imgur.com/lNsiYo3.png)

![embed2](http://i.imgur.com/v3R54wx.png)

The options shown ... this will save the album tracks in the folder location requested and each track in the album will have the coverart embedded in them. At the same time, the tracks are automatically converted to MP3 format and all embedded coverart is reduced to the given size. 

This is useful for phones where the coverart is not found by an external coverart provider.

 - Drag and drop albums:

Click and drag the album onto your phone/playlist or your favourite file-manager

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

... to enable you to play your favourite albums and tracks in those albums.

![Imgur](http://i.imgur.com/jyZSJ0W.png)

When favourites mode is invoked, all play & queue album menus use the favourite ratings value for the album to decide if the album should be played/queued.

Lets say you have given some albums a rating - 5 stars, 4 stars, 3 stars etc.

You select lots of albums, use favourites mode and then right click and choose "add to playlist" - only those albums that have a favourite rating are added to the playlist.

You can adjust this in the preferences - favourites threshold. If you set a threshold of - for example - 3 stars, then only albums rated 3 stars and higher are added.

You can fine-tune this with individual tracks - lets say you have 10 tracks in an album. You like only 5 of them. Give the 5 tracks a rating. Then you can play, queue or add just those "favourite" tracks to a playlist.

 - Support of other plugins

![Imgur](http://i.imgur.com/yxxjsF4.png)

The plugin supports various third-party plugins if they are installed and enabled.

Plugins supported are:

OpenContainingFolder, SendFirst, Send Track, LastFMExtension - Fingerprinter, FileOrganizer, lLyrics, WikipediaSearch & Repeat One Song

N.B. if NOT using my PPA then ensure you have the very latest version of the plugins installed.

 - Define your own preferences:

![Imgur](http://i.imgur.com/coHCZLR.png)

 - Define your own preferences - various general options

![Imgur](http://i.imgur.com/uSU32TV.png)

 - Define your own preferences - various tile display options

![Imgur](http://i.imgur.com/MPIPBuw.png)

 - Define your own preferences - various flow display options

![Imgur](http://i.imgur.com/JNNfRGw.png)

 - Define your own preferences - various toolbar options

![Imgur](http://i.imgur.com/fgubOnj.png)

**four themes are available**

 - Display the name and artist for covers

![Imgur](http://i.imgur.com/3xDfI.png)

Configure the number of characters to display and whether to ellipsize long artist names/album names via the plugin preferences

 - Find embedded covers

 New plugin (Edit - Plugins - CoverArt Embedded Cover Search).  When enabled, searches for cover images embedded in tracks within an album.

 *Tip* - https://github.com/fossfreedom/coverart-browser/wiki/How-to-find-great-coverart

 - icon-tooltip shows all the track artists for multi-artist albums

 - Define your own Genre lookups 

By default the plugin will try to match genres in your collection and display the correct genre-icon.  There are 35 predefined genres :

<table>
    <tr>
        <td>rock</td><td>country</td><td>pop</td><td>classical</td><td>world</td>
    </tr>
    <tr>
        <td>bluegrass</td><td>oldies</td><td>holiday</td><td>comedy</td><td>spoken</td>
    </tr>
    <tr>
        <td>jazz</td><td>blues</td><td>metal</td><td>karaoke</td><td>rap</td>
    </tr>
    <tr>
        <td>ragtime</td><td>musical</td><td>dance</td><td>reggae</td><td>electronic</td>
    </tr>
    <tr>
        <td>soundtrack</td><td>latin</td><td>alternative</td><td>disco</td><td>folk</td>
    </tr>
    <tr>
        <td>gospel</td><td>experimental</td><td>new age</td><td>opera</td><td>anime</td>
    </tr>
    <tr>
        <td>soul</td><td>workout</td><td>easy listening</td><td>hip-hop</td><td>children</td>           
    </tr>
</table>

When a genre is unknown and unrecognized, the plugin will display an headset as the default icon.

![Imgur](http://i.imgur.com/4N5dYFG.png)

Should you wish to add additional genres or to change the icons associated to them, you can do it with the alternate genre editor feature provided in the toolbar tab of the preference screen.

![Imgur](http://i.imgur.com/XpsybPb.png)

To add a custom icon, click on the “Load New Icon button”. This will bring a screen where you  can select the icon of your choice.  The recommended resolution for the icon is 128 pixels by 128 pixels.

![Imgur](http://i.imgur.com/T6WNm1d.png)

Once the icon is loaded, it is now available for selection in the icon drop down list:

![Imgur](http://i.imgur.com/zTgk5OR.png)

The next step is to define the alternate name for this icon and to select the icon.  Once it is done, click on the “Save Changes” button located to the right of the icon drop down button.

![Imgur](http://i.imgur.com/b1yBgt7.png)

Close and enjoy the new look!

![Imgur](http://i.imgur.com/Wp57kso.png)