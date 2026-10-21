# Welcome to the Mezzmo Artwork Checker wiki!

## A tool designed to help you manage your Mezzmo Actor Artwork

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo Artwork Checker is a tool designed to help you manage the capabilities of Mezzmo.  This tool communicates with your Mezzmo server, maintains a listing of actors / actresses in Mezzmo (along with what movies / TV shows in which they appear), checks to see if Mezzmo has an image for them, tracks the last time the Mezzmo artwork Checker checked the status of the artwork and will fetch an image from TMDB / IMDB if none was found on Mezzmo.  The images are stored in the Mezzmo Artwork Checker IMDB and TMDB folders.  Once reviewed they can be copied to the Mezzmo server UserPoster folder and instantly become available to all Mezzmo clients. The [Mezzmo Kodi Addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will sync the image URLs on Mezzmo to all Kodi clients via the [background sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync) for Kodi [native mode](https://github.com/Conceiva/MezzmoKodiPlugin/wiki#native-kodi-mode) operation. The Mezzmo Artwork Checker has a complete set of statistics to help manage large library, has detailed reporting / logging and many other features to maximize your viewing pleasure. 


***

### Major New Features and Fixes

See the new [Proposed Features](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Proposed-New-Features) page to see features currently under development, being considered and proposed requests.

**October 20, 2026** - version 1.0.25 - A significant number of improvements for the recent direct updating of Mezzmo for TV Shows, introduced in v1.0.24.  Added a [Maintenance Menu](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools/_edit#mezzmo-database-maintenance-utilities) feature menu to allow better control and support of your Mezzmo database. This includes reindexing, backups, table exports and more. 

**August 23, 2026** - version 1.0.24 - Added major new features via the [**"meta" command**](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools#tv-show-episode-nfo-and-mezzmo-direct-updatesl) to support creation of NFO files for TV Show episodes and directly updating the Mezzmo server database.  These new NFO and direct update features were in response to the internal Mezzmo parser for TV Shows no longer working due to the TVDB v3 API shutdown at the end of July 2026.  The Mezzmo Artwork Checker leverages TMDB for TV Show metadata and actor information. 

**May 20, 2026** - version 1.0.23 - Updated the Python libraries for all TMDB API calls to improve compatibility and added [NFO creation for TV Shows](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools#nfo-tv-show-creator) and artwork.  

**March 29, 2025** - Version 1.0.22 fixed IMDB skip reporting and added additional diagnostic logging for troubleshooting. 

**March 19, 2025** - Version 1.0.21 fixes an obscure bug where an actor with a Unicode character in their name that had an image in the IMDB folder that hadn't yet been moved to the userposter folder would cause TMDB fetching failures caused by logfile writing of the Unicode character.

**March 10, 2025** - Version 1.0.20 adds a major new feature which now allows selecting 3 sizes of actor artwork [via the configuration file](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Configuration-File): 300x450, 500x750 or 780x1170 .  It also improves the logging and adds automatic trimming of the logfile at 10,000 lines. 

**October 24, 2025** - Version 1.0.19 provided the Mezzmo artwork Checker now in both native Python and a Windows x64 .exe release format.

***

### Features


* Now available in both native Python and Windows x64 EXE formats
* Pulls an actor listing from Mezzmo and normalizes it for comparison to poster and UserPoster 
* Inserts Mezzmo actor records and normalized records into actorArtwork table
* Pulls UserPoster listing and inserts file into userPosterFile table
* Updates Mezzmo actorArtwork table if there is a UserPoster file match
* Pulls Poster listing and inserts file posterFile table
* Updates Mezzmo actorArtwork table if there is a Poster file match
* CSV export [option](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Mezzmo-Artwork-Checker-Data-Export)
* User selectable actor artwork size 300x450, 500x750 or 780x1170 (WxH) pixels.
* Last checked tracking and status to keep track of your images 
* Option to retrieve missing artwork images from both TMDB and [IMDB](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Configuration-File#imdb-actor-artwork) 
* Command line option to mark images as bad and won't attempt downloading again. 
* Additional Bad Images folder where bad images can be moved and will be marked as bad. 
* Create NFO, artwork and extras information files [for movies](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools#nfo-creator) to import into Mezzmo.  
* Create NFO, series.xml, extras information and artwork [for TV Shows](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools#nfo-tv-show-creator)  
* Create [TV Show Episode NFO files or directly update Mezzmo database ](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools#tv-show-episode-nfo-and-mezzmo-direct-updates) for a series, season or specific episode **(New)**

<br>
<br>
