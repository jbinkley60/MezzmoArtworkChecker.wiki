Last updated August 21, 2026

The Mezzmo Artwork Checker is totally command line driven.  Below are the current supported commands and what each one does, along with a suggested use process.

**Note that the native Python and Windows x64 exe formats of the Mezzmo Artwork Checker have the exact same command structures. You can use mezzmo_actor.py and mezzmo_actor.exe interchangeably depending upon which version you are running.**


### Command options

The Mezzmo Artwork checker has a small set of commands to operate the tool, download artwork and provide CSV output reports.

|       Command         |                         Function                                                                    |
|-----------------------|-----------------------------------------------------------------------------------------------------|
|                       | Providing no arguments runs the artwork tracker normally to fetch images based upon congig setings  |
| clean                 | Will remove entries from all tables in artwork tracker database. Used to start over.  See notes     |
| csv                   | Will run the actor comparison and provide a csv file for the actorArtwork table and an actor no     |
|                       | match csv file which are Mezzmo actors without a Poster or UserPoster file.                         |
| noactor               | Creates a CSV file with Mezzmo information for actors not found in TMDB or IMDB                     | 
| noactor all           | Same as noactor command but also creates CSV file of all movies / episodes with matching actors.    |
| images ###            | Will fetch missing actor images. TMDB will ge attempted first and if a valid IMDB API Key is found  |
|                       | in the config file, IMDB will then be checked.  You can also enter an optional query count value    |
|                       | Example:   mezzmo_actor.py images 100     (Perform 100 TMDB image queries)                          |
| bad (name)            | Processes bad image folder.  If followed by the image file name will mark an actor as having a bad  |
|                       | and image checking on TMDB and IMDB will be skipped for this actor.                                 |
|                       | Example:   mezzmo_actor.py bad john-doe   (File extension is optional)                              |
| meta                  | Set of [metadata tools](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Metadata-Tools) for creating NFO files, series.xml files and directly updating metadata on your Mezzmo server|


<br>

**Example uses**: 

mezzmo_actor.exe   <br>
mezzmo_actor.exe images 100 <br>
mezzmo_actor.exe csv <br>

or <br>

mezzmo_actor.exe meta

<br>
    
### Recommended Usage Sequence

Open a command window and run the mezzmo_artwork.py command

|    Command                      |         When to use                                                            |
|---------------------------------|--------------------------------------------------------------------------------|
| mezzmo_actor.py images 10       | First time running the Mezzmo artwork Checker to ensure proper operation       |
| mezzmo_actor.py images 500      | Depending upon the size of your library 500 is a good starting value           |
| mezzmo_actor.py bad             | When you've moved a bad image file or set of bad image files to the bad folder |


**Notes**
* The clean command only clears the local Mezzmo artwork checker database and does not impact the Mezzmo database.  Once the clean command is run the database will be repopulated the next time the images command is run.  The Mezzmo Artwork Checker will rebuild the artwork image statuses and last checked times.

<br>


***


### Adding Artwork to Mezzmo

Mezzmo has a feature called UserPoster. Essentially it provides the ability to override actor / actress images which have been scraped by Mezzmo. In the Mezzmo database Artwork folder structure there are two folders called Poster and UserPoster. Poster is managed by Mezzmo and UserPoster is where you can place images which will override Poster images. So, for instance, if an actor image is found in UserPoster and an image for the same actor is found in Poster, Mezzmo will serve the UserPoster image to the clients. In this way you will always be certain which image the clients see even if it changes on the Internet or similar.

When you run the Mezzmo Artwork Checker images it fetches will be placed in subfolders called TMDB and IMDB.  Once you've reviewed the images and are satisfied with them simply copy them to the Mezzmo UserPoster folder.  From there Mezzmo will see them when actor images are requested and serve them up accordingly to the clients.  The [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) will handle background sync when running in native Kodi mode.  If the Mezzmo Artwork Checker downloads  a bad image or one you don't like you can manually find a new image and replace it (keep the file name the same) or move it to the bad folder and run the bad command so that the checker will not download it again in the future.

You can find more details on the Mezzmo Kodi Addon Wiki under [Managing Your Artwork](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Artwork).

<br>

***


### Output 

When you run the Mezzmo Artwork Checker it will output the most important information to the command window so you have a summary of what it is doing.  For example it will show the various checks, download statuses and Mezzmo database updates.  Certain errors, like image fetch failures, scraper sites being down and similar will be reflected in the command window. 

Here's a sample display of running the Mezzmo Artwork Checker running normally:

![screen_output1_updated](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/3a6b5c40-2e1d-4988-8682-e124926924a2)

When the Mezzmo Artwork Checker completes it will provide a set of statistics:

![screen_output4](https://github.com/user-attachments/assets/9df69fd6-2936-4fb0-8a2b-6284e8945b64)


Beginning with version 1.0.18 support for the Mezzmo Kodi Addon feature [Kodi Additional Artwork](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/Managing-Your-Artwork#kodi-additional-artwork) has been added and the number of additional artwork images found in the UserPoster folder will be displayed in the statistics.



<br>
<br>






         

         