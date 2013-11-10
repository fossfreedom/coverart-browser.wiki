# version history

version 0.9.2  Nov 9 2013
 - latest translations from launchpad

version 0.9.1 Sep 13 2013
 - bug fix #214 - non display of album-info on restart of rhythmbox
 - latest translations from launchpad

version 0.9 Aug 27 2013
 - New views as described below: https://github.com/fossfreedom/coverart-browser/wiki/Screenshots
 - Advance options to control the icon-view spacing and selection padding - this can give a very different look to the plugin
 - Added support for compatibility for RB2.99
 - Added support for python3 for the upcoming RB3.0
 - New Coverflow view together with options to display new view in three different ways
 - Toggle buttons to switch view as well as new Properties button
 - Access preferences for both Search and Browswer plugins via Properties button
 - Play random albums from your current playlist & search filters
 - Quick filter track artists via Properties button
 - Track view can be toggled automatically on click as well as configured to manually open
 - Translated into 21 languages and locales
 - for developers - doxygen documentation: http://fossfreedom.github.io/coverart-browser/classes.html

version 0.8.2 June 22 2013
 - updated translations from the launchpad team + fix for issue#188

version 0.8.1 May 22 2013
 - updated translations from the launchpad team

version 0.8 Apr 24 2013

 - Export whole albums and embed coverart in the album tracks so that (where required) phones/tablets can display coverart correctly
 - Drag & Drop CoverArt icons onto playlists and sources (such as a phone) so that all tracks for an album are added

*note* - remember to use the *Portable Players - Ipod* and/or *Portable Players - MTP* plugin if your phone requires these to sync music

 - separated coverart search into separate plugin (this is now a prerequisite) - https://github.com/fossfreedom/coverart-search-providers
 - New light & dark theme buttons to complement light & dark desktop themes
 - optional flat-button toolbar style
 - revised popup menu style genre & playlist windows when number of entries would exceed the desktop height
 - Use album and album-artist sort order tags for sorting if these values are utilised
 - Play from Cover-view and Track view instead of queuing & playing
 - Allow user-defined genre names to be created mapped against default system genre icons
 - Allow user-defined genre icons to be displayed. These can override system genre icons if required
 - Support for other plugins via right-click menu options in a similar manner as the Library Browser - 

 OpenContainingFolder, SendFirst, Send Track, LastFMExtension - Fingerprinter, FileOrganizer, lLyrics, WikipediaSearch

 N.B. if NOT using my PPA then ensure you have the very latest version of the plugins installed.

 - for developers - doxygen documentation: http://fossfreedom.github.io/coverart-browser/classes.html

version 0.7 Jan 27 2013

 - find & display embedded covers in MP3, M4A, FLAC & Ogg files
 - Optional coverart search from Discogs internet service
 - new filter by decade
 - configurable shadow effect behind cover display
 - Iconised filter & sort buttons that change icon depending upon option chosen
 - popup menu selection for filters
 - brand new icons designed explicitly to the coverart browser plugin
 - one click open and close track view for a cover
 - plugin translated into many more languages
 - plugin code refactored - much faster to start and display without any flashing effects
 - code has been completely documented using doxygen: http://fossfreedom.github.com/coverart-browser/classes.html
 - covers displayed using rhythmbox natural sort i.e. ascending numbers
 - search filter matches upper & lower-case as well as ignoring characters such as accents
 - display covers for play-queue/music library & playlists from within the coverart-view
 - column header sort in track view
 - revamped plugin preferences


version 0.6 released Nov 30 2012

 - Playlist support: display coverart from a playlist, queue & main library
 - Playlist support: add albums and selected tracks from the coverart browser to playlists
 - Ratings: update album and track ratings from easy-to-use Star visual object
 - Sort & Search bar: optional display of these options on the left or right side of Rhythmbox panes
 - Sort & Search bar: optional year and rating sort options
 - Sort & Search bar: optional genre filter list
 - Covers pane: simplified view showing album art first hiding initial search options until requested.
 - Plugin Preferences: revamped the preferences dialog to tailor what your see and use.
 - Plugin Preferences: both album and artist text under icons are ellipsized to save space
 - Plugin Preferences: both album and artist text can use a user defined fixed font size

version 0.5 released Oct 27 2012

 - Tracks & Covers pane - display tracks for the selected album and built-in coverart web-search
 - Drag & Drop coverart update support
 - Display Album & Artist name under the cover
 - Support for assigning track-rating and playing/queuing your favourite rated tracks
 - Multiple album selection
 - Double click playing of albums
 - Sort covers by album name and artist, both in ascending and descending order
 - Set the coverart size displayed in the main view
 - Multiple user-configurable options to tailor what you see and use.
 - Examine and change properties for an Album
 - Examine and change properties for a track
 - Optionally start in coverart view when rhythmbox starts

version 0.4 release Sept 29 2012

 - Filter your albums
 - position of status bar text is configurable
 - 32bit support now available
 - icon-tooltip now show all the track artists for multi-artist albums
 - automatic album focus when right-click an album to display album choices.

version 0.3 release Sept 17 2012

 - added language support
 - added status bar

version 0.2.1 release Sept 17 2012

 - bugfix - fix double-click error

version 0.2 release Sept 17 2012

- add search capability
- add right-click cover search

version 0.1 release Sept 08 2012

 - GTK3 port of code.google.com/p/rhythmbox-cover-art-browser
