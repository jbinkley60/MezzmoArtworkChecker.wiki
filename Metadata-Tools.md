Updated August 18, 2026

**This page will be updated regularly.  Check back often for the latest information.**

### NFO Creator

Beginning with version 1.0.17 of the Mezzmo Artwork Checker additional tools to create NFO files for importing into Mezzmo, scraping files to create NFO files and eventually supporting direct reading and writing of movie metadata to Mezzmo was added.  

The first feature, manual creation of NFO files will be delivered with version 1.0.17.  It will be command line invoked with either:

**mezzmo_actor.py nfo**  <br>
**mezzmo_actor.exe nfo** 

<br>

This will provide a prompt to enter the movie name (and optional release year) for which you you wish to gather NFO metadata.

![nfo1](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/08833262-a960-4436-93de-1e861383bda7)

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
<br>



