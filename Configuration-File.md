Last updated December 13, 2026

<br>

The Mezzmo Artwork Checker comes with a [sample configuration file](https://github.com/jbinkley60/MezzmoArtworkChecker/blob/main/config.txt).  Before using the Mezzmo Artwork Checker, you will need to review the file and modify for your environment.   

<br>


| Setting Option        |                         Definition and proper usage                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------------|
| v:\Mezzmo\            | The is the path to your Mezzmo database file from the PC running the Mezzmo Artwork Checker         |
| v:\mezzmo\artwork\    | This is the local path from the PC running the Mezzmo Artwork Checker to your Mezzmo artwork folder |
| Your-IMDB-API-Key     | IMDB API Key.  **Not required.  See below**                                                         |
| 30                    | IMDB Query Count - Suggest keeping IMDB and TMDB counts the same (1-500 recommended, 1000 Max)      |
| a6898792995042896256585082db0842 | TMDB API key for Mezzmo Artwork Checker. Only modify this line if you want to use your own TMDB key                                  |
| 30			| TMDB Query Count - Suggest keeping IMDB and TMDB counts the same (1-500 recommended, 1000 Max)      |
| 5                     | IMDB retry limit - Maximum value is 10 - Default value is 5                                         |
| w300                  | Actor image size w300, w500, w780. w = image width.  Default is w300                                |
| 1                     | Mezzmo DB Connection Mode 1 = Normal journal mode 2 = WAL mode 1 is default                         |
| Yes                   | Full filtered query when searching for TV show episodes. No is faster but may include albums and moviesets, in addition to TV shows.  Yes is default and slower but will only include TV Shows in the search results. |
| en                    | Language for TV Show, Episode and Movie searches on TMDB.  Options are: en, es, de, and fr          |
| Local                 | Userposter artwork output folder location.  Options are Local or Server.  Local is the default      |
| Local                 | NFO / Series.xml output folder.  Local or specific folder location (i.e. v:\mezzmo\folder\ )        |
| 10                    | Number of Mezzmo database backups to retain.  0 is unlimited.  10 is default                        |
| 50                    | Minimum disk space (GB) to perform Mezzmo database backups.  50GB is default                        |
| Yes                   | Get Guest stars when creating TV show NFO files and updating Mezzmo database.  Yes is default       |
| No                    | Create TV show NFO / artwork subfolders vs. default NFO single folder.  No is default               |
| 20                    | # Number of TMDB TV Show and Movie search results to display (10-50).  20 is default.               |



**Notes**

* Please backup your Mezzmo database before using the Mezzmo Artwork Checker.  The meta option will prompt you when using the Mezzmo direct database updates.
* It is also highly suggested to run this tool with the Mezzmo server service stopped and the Mezzmo GUI shutdown to avoid any potential database contention.  When using the meta option you will be asked prior to direct Mezzmo database updates
* The actor image sizes correspond to: w300 = 300x450, w500 = 500x750 or w780 = 780x1170


<br>

### IMDB Actor artwork

An IMDB key is required to fetch IMDB actor artwork.  **It is not required for the Mezzmo Artwork Checker to operate.** Adding an IMDB API key allows the tool to check TMDB and then IMDB for actor images.  If no IMDB key is found the Mezzmo artwork checker will only check TMDB.  Keys are available [here](https://tv-api.com/pricing) .  A free key will allow downloading up to 100 IMDB actor images per day.  Higher capacity keys are available at a nominal cost.  An IMDB key can be shared between the Mezzmo Artwork Checker and the Mezzmo Trailer Checker.


<br>
<br>
<br>