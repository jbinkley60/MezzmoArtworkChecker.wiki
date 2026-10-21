Updated October 21, 2026

**This page will be updated regularly.  Check back often for the latest information.**

### NFO Creator

Beginning with version 1.0.17 of the Mezzmo Artwork Checker additional tools to create NFO files for importing into Mezzmo, scraping files to create NFO files and eventually supporting direct reading and writing of movie metadata to Mezzmo is planned for version 1.0.26.   

The command line to access the NFO, series.xml and episode tools is:

**mezzmo_actor.py meta**  <br>
**mezzmo_actor.exe meta** 

<br>

This will bring you to a menu where you can select various metadata actions:

|     Option    |                            Description                               |
|---------------|----------------------------------------------------------------------|
| 1             | Creation of Movie NFO files                                          |
| 2             | Creation of series.xml file                                          |
| 3             | Creation of TV Show episode NFO files by series, season or episode **New**  |
| 4             | Fetch TMDB movie data and directly write to Mezzmo database **Future** |
| 5             | Fetch TMDB TV Show episode data and directly write to Mezzmo database **New**  |
| 10            | Mezzmo Database Maintenance Utilities **New**                        |

                                  
<img width="950" height="480" alt="meta11" src="https://github.com/user-attachments/assets/1722533d-fd2c-4dae-a203-97c84aead354" />



<br>
<br>

Selecting option 1 will bring you to the ability to search on the movie you for which you want to create an NFO file. 

This will provide a prompt to enter the movie name (and optional release year) for which you you wish to gather NFO metadata.

<img width="950" height="480" alt="nfo1" src="https://github.com/user-attachments/assets/f6f29adc-4002-4d74-aea3-37b7e738923e" />

<br>
<br>

The NFO utility will then query TMDB for movies which match your criteria and provide you a list of which movie you would like to select.

![nfo2](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/5fa010e9-278e-4d45-bd79-f1e7c9ccea18)

<br>


Once you select a movie you will be prompted to enter a custom NFO file name.  You want the NFO file name to match the name of your video file so Mezzmo can match the two and import the metadata.  In this case I used a special naming convention for the Fast and Furious movie set.  In most cases you will just hit enter and leave this blank and the NFO file name will match the movie title.  

**Note:**  You cannot enter invalid file name characters as a custom file name.  These are things like {}:* characters and similar.  Most of the time, if you need a custom file name, you can just cut/paste your video file name and it will work properly.  

![nfo3](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/0873de7d-38ec-44b9-9d6e-6f55cf8b0037)

<br>

Once you select the movie it will generate the NFO file, the poster, the fanart and the extras files and place them in the NFO folder.

The extras file contains metadata which currently isn't supported by the NFO process / standards so these can be cut/pasted into the properties screen in Mezzmo, once the movie and NFO files are discovered by Mezzmo.  

After creating the movie NFO, Extras and image files you will be prompted as to whether you'd like the Mezzmo Artwork Checker to automatically search for new actor / actress images.  
 
![nfo9](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/024a7e09-c129-4c7a-958e-9e505be4a358)

<br>

If you answer Y the Mezzmo Artwork Checker will query to see if the actor / actress doesn't exist already in Mezzmo or if they do exist but don't have an image in either the Mezzmo Poster or UserPoster folders.

![nfo10](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/a1f4bbeb-5857-4c36-b5fc-83899544ea5b)

<br>

If it finds new images on TMDB it will download them and place them in the local Mezzmo Artwork Checker UserPoster folder so that you can review them prior to copying them to the Mezzmo UserPoster folder.

![nfo11](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/1c37f4c3-01e2-47a4-afac-a8944ceb81e8)

<br>

### NFO TV Show Creator

Beginning with version 1.0.23 of the Mezzmo Artwork Checker the NFO creation utility was expanded to support TV Shows.  This new feature will create a series.xml and extras.nfo file along with artwork for the Mezzmo TV Show folder in your library. 

A new menu option 2 was added to allow entering the TV Show series name and optional first year aired  for which you you wish to gather NFO metadata.

<img width="919" height="480" alt="nfo_tv1" src="https://github.com/user-attachments/assets/c34dab8f-1cd9-472d-9045-8c70a89a7474" />



<br> The NFO utility will then query TMDB for TV Shows which match your criteria and provide you a list of which TV Show you would like to select.

<img width="922" height="480" alt="nfo_tv3" src="https://github.com/user-attachments/assets/58ac32e2-38dd-4282-80cb-1bbf7bd9a5c0" />

<br> Once you select the TV Show it will generate the Series XML file, the poster, the fanart, the folder and the extras files and place them in the NFO folder.

The extras file contains metadata which currently isn't supported by the NFO process / standards so these can be cut/pasted into the properties screen in Mezzmo, once the movie and NFO files are discovered by Mezzmo.  

<img width="921" height="480" alt="nfo_tv4" src="https://github.com/user-attachments/assets/a04ac544-3fe5-4fad-b3a6-3f876204230a" />

<br> Here is what the NFO folder will look like after creating the files.

<img width="927" height="480" alt="nfo_tv5" src="https://github.com/user-attachments/assets/0080087d-4616-4f28-9b50-dfb1f03ab2f0" />

Copy these files over to your TV Show folder in Mezzmo and remove the series name from the file name: <br>

airwolf-series.xml needs to be renamed to series.xml after moving the file   <br>
airwolf-poster.jpg needs to be renamed to poster.jpg after moving the file   <br>
airwolf-folder.jpg needs to be renamed to folder.jpg after moving the file   <br>
airwolf-fanart.jpg needs to be renamed to fanart.jpg after moving the file   <br>

<br>

### Mezzmo NFO Importing

Mezzmo has built-in [NFO file importing capabilities](http://www.mezzmo.com/wiki/doku.php?id=metadata_retrieval_settings).   NFO files can be created from the NFO Creator above, [TMM](https://www.tinymediamanager.org/), Kodi and other sources.  

In this example you will see how to import NFO data into Mezzmo using the NFO Creator above but the general process is the same, regardless of the NFO creation source.  

The first thing you will want to do is copy your NFO file, movie video file and artwork files into the Mezzmo folder you wish to have the movie and metadata discovered.  In this case the movie I am using is copied into a folder called Action where I keep action movies. Note that the video file, movie and artwork files must [have matching names](http://www.mezzmo.com/wiki/doku.php?id=metadata_retrieval_settings#get_text_metadata_and_artwork_from_xbmc_nfo_tbn_files). 

![nfo5](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/dd7c63e4-dd56-4382-b9b7-237a7e6f47da)

<br>

Next go to the Mezzmo GUI and browse the folder where you copied the movie, artwork and NFO files.  Mezzmo will then import the metadata.  

![nfo6](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/78488edf-3156-4004-958b-556ff954bc74)

<br>

You can go to the video properties (You may need to refresh first) and see the imported metadata.

![nfo7](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/553070f0-626e-44ae-8ea2-f97149be21c6)

<br>

Mezzmo currently cannot import all NFO metadata due to a lack of standards for some fields.  The NFO creator above creates an extras file which has some additional metadata which you can cut / paste into the Mezzmo properties.


![nfo8](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/dc4c3e67-0397-44b7-b317-32448706365d)

When you are done you can leave the NFO and image files in the folder or copy them out elsewhere for safe keeping.  Mezzmo will not need them again unless you decide to do maintenance with an override or clear your Mezzmo database.  I typically do neither and move the NFO and image files.

<br>

### TV Show Episode NFO and Mezzmo Direct Updates

Version 1.0.24 of the Mezzmo Artwork Checker delivered new features to support creating NFO files for an entire TV Show series, a season or a specific episode (**Menu Option 3**) or directly updating your Mezzmo server database directly (**Menu Option 5**).  These features were developed in response to TVDB shutting down their v3 API which Mezzmo uses internally, thus breaking the internal metadata scraper.  This external scraping meadata from TMDB and directly inserting into Mezzmo is the closest functionality to the internal Mezzmo scraper and the only external tool which can write directly to the Mezzmo server database.

The menu options for either creating episode NFO files or direct updating are the same up until the final creation / update steps. In this example I chose option 5 and entered the word **"Outer"** .  The Mezzmo Artwork Checker searched Mezzmo's database and found 2 TV Show series with the word in the series name.


<img width="984" height="480" alt="meta2" src="https://github.com/user-attachments/assets/e143d09d-a7e1-4ebd-91c5-7bfbfade20bf" />

<br>
<br>

I selected Option 1 and them got prompted for the Season and Episode.  Entering 0 or hitting enter on the season will select the entire series.  In this  case I entered season 4 and chose to do the entire season and 10 episodes were found.  **Important Note:  Episodes must first be discovered by Mezzmo before NFO files or direct Mezzmo updates can occur.** The information in the Mezzmo server is needed for either function.  If you forget to discover the episodes just go back, rediscover them and then restart the process.  

<img width="990" height="480" alt="meta3" src="https://github.com/user-attachments/assets/b5051c89-0831-4d10-8d88-3b9d7fb5e855" />

<br>
<br>

Once you select the Mezzmo TV Show series the Mezzmo Artwork Checker will query TMDB to find the same series.  Note that your existing TV Show Series name from TVDB may not exactly match TMDB.  If so, you may not find the proper series on TMDB.  If this happens update the series names for the episodes on your Mezzmo server and restart the process.  In v1.0.25 you will be given the option the search for the series you want at TMDB and then update Mezzmo to avoid the renaming step.

<img width="991" height="480" alt="meta4" src="https://github.com/user-attachments/assets/36593187-cee7-4414-a9e2-84d80e361a20" />

<br>
<br>

At this point the Mezzmo Artwork Checker will either begin creating your episode NFO files or will prompt you to ensure you have stopped the Mezzmo server and GUI process and ask if you want to do a Mezzmo database file backup before performing the direct updates.  Note that the database backup can take some time depending upon whether you are running the Mezzmo Artwork Checker on your Mezzmo server or on a connected workstation and depending upon the size of your database file.  In this example I am performing direct updates to the Mezzmo server.

<img width="981" height="480" alt="meta5" src="https://github.com/user-attachments/assets/7095b119-bf92-477f-8441-64da1291a26f" />

<br>
<br>

Once either process completes a prompt will occur asking to fetch actor artwork.  This functionality is not as full featured as using the Mezzmo Artwork Checker natively with the "images" command.  Instead it is based upon leveraging the Mezzmo userposter folder.  It will look in the Mezzmo server and local userposter folders.  If it doesn't find the actor image it will fetch a new one.  You can review the downloaded images in the local userposter folder and then move them to your Mezzmo server userposter file when you are satisfied. 

<img width="985" height="480" alt="meta6" src="https://github.com/user-attachments/assets/2635dd11-f92e-46e6-b754-8e6cb4476937" />

<br>
<br>

If you chose Option 3 to create episode NFO files they will be placed in the local NFO folder.  You can the move them to your Mezzmo server folder where your media files are located.

<img width="979" height="480" alt="meta7" src="https://github.com/user-attachments/assets/2fa07778-678c-47b8-9916-f2ee9a886abf" />

<br>
<br>

<img width="989" height="480" alt="meta9" src="https://github.com/user-attachments/assets/751a19ed-a597-4d4e-9573-419620673fd0" />

<br>
<br>
<br>

### Mezzmo Database Maintenance Utilities

Introduced in version 1.0.25 these set of tools allow you more control and better administration of your Mezzzmo database.  When you select Mezzmo Database Maintenance Utilities a check will be performed to ensure your Mezzmo server and GUI are not running since some of these functions require sole access to the database to avoid corruption.

If your Mezzmo server or GUI are running a message will appear asking you to shut them down.  You cannot proceed until they are no longer running.

<img width="953" height="480" alt="maint1" src="https://github.com/user-attachments/assets/e68e4e46-ae7a-4c80-ae3f-7fac87f66182" />

Once you answer Y the maintenance menu will appear.  The menu options are self-explanatory and provide a set of tools which can be very beneficial.  Note that database backups and reindexing can take a few minutes to complete.  They will run faster if your Mezzmo database is on an SSD on the Mezzmo server and this tool is run from the server itself vs. across your network.  Running remotely across a network is supported but will be slower.  Exporting of some tables in the Mezzmo database are provided to help offer additional insight into the database contents.  As well duplicate media reports are provided for movies and TV Episodes.


<img width="950" height="480" alt="maint2" src="https://github.com/user-attachments/assets/09f7dfa1-3f28-4f4d-91b7-8f332c51bc6c" />


