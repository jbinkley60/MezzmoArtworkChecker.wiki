Last updated August 18, 2026

### Mezzmo Artwork Checker proposed new features

This Wiki page is to present new feature proposals for users to comment and provide feedback.  Features that are adopted will be removed.  Please use either the [Kodi Mezzmo forum](https://forum.kodi.tv/showthread.php?tid=366906), the [Mezzmo Artwork Checker GitHub site](https://github.com/jbinkley60/MezzmoArtworkChecker/issues) or the Mezzmo Discord channel to provide feedback on the proposed features or to recommend others.  Your feedback will guide the development.

Thanks,

Jeff

<br>

### Overview

The Mezzmo Artwork Checker has long been the best way to maintain your Mezzmo server media library artwork.  It provided the ability to track artwork, the artwork status and find missing actor / actress artwork in your Mezzmo libraries.  More recently features were added to support creating of series.xml files for TV Shows, NFO files for episodes, NFO files for movies and stand-alone fetching of actor artwork images.

With the TVDB version 3 API shutting down at the end of July 2026, Mezzmo users were left without an internal tool to scrape metadata and images for TV Shows in their Mezzmo libraries.  While third party tools existed for creating NFO files, they were clunky and often required a bit of tweaking and effort to work with Mezzmo and they leveraged NFO importing vs. directly updating the Mezzmo database.  Development on improving the Mezzmo Artwork Checker began in earnest, starting with version 1.0.24, to help fill this gap and provide a better tool.  This Wiki page highlights current and potential proposed development.  Being outside of Mezzmo and Python based, development time is much reduced and not tied to other software release cycles or dependencies.  

<br>

### Planned Feature Roadmap


**v1.0.27 - Future**
- Mezzmo database browser to provide GUI option in addition to command line
- Tracking of new TV episodes which need metadata fetching.  This will get to a single command for updating new TV episodes.  Similar to artwork images feature for tracking missing actor / actress artwork.


**v1.0.26 - Gathering requests - target release date late-October 2026**
- Add debug option for verbose logging to assist with troubleshooting
- Export Mezzmo database to XLS format for certain key tables
- Additional exception handling to catch errors vs. raw reporting
- New Mezzmo database tools such as manual backups, reindexing and database compacting
- Option to limit number of Mezzmo database backups
- Check for available disk space prior to performing Mezzmo database backup

<br>
    
**v1.0.25 - Being planned - target release date mid-September 2026**
- Add option to allow writing actor image files directly to Mezzmo server userposter folder vs. local userposter
- Additional language support for TV Show episode and serial.xml creation (es, fr and de initially)
- Search TMDB for matching series information when episode search from existing Mezzmo database does not match (i.e. TVDB and TMDB series names do not match)
- Option to support overwriting existing Mezzmo episode series names with new TMDB series names when they do not match
- Display country of origin and/or language for movies and TV Shows when searching TMDB and providing a user selection list in Mezzmo Artwork Checker
- Rewrite movie NFO code to match newer TV Show episode NFO creation code
- Add option to perform direct Mezzmo database updates for movie metadata to match episodes 

<br>

**v1.0.24 - In development  - Planned release date August 24, 2026**

- Added NFO option to create TV Show Episode NFO files
- Improved metadata parsing for episode NFO creation
- Split Episode NFO creating into parsing and writing functions
- Added guest stars for episode NFO parsing
- Added meta command option which adds menu option to directly update Mezzmo DB
- Added ability to overwrite locked media in Mezzmo
- Added option to backup Mezzmo database prior to metadata updates
- Added option to fetch missing artwork userposter files when doing direct Mezzmo updates
- Added option for minimal series.xml file creation (just TMDB series name) which is all that is needed for the Mezzmo NFO / Direct Mezzmo update episode tools.
- Added option for actor artwork fetching with episode NFO file generation.  This aligns it with the episode direct Mezzmo update method.  Both options will fetch the same actor artwork.
- Added detection for duplicate TMDB metadata items within the same episode which could cause data not to be inserted into the Mezzmo database and metadata processing to end prior to finishing all episodes. 
- Detection and skipping of Mezzmo library episodes not found on TMDB



