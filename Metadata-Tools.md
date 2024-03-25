Updated March 25, 2024

**This page will be updated regularly.  Check back often for the latest information.**

### NFO Creator

Beginning with version 1.0.17 of the Mezzmo Artwork Checker additional tools to create NFO files for importing into Mezzmo, scraping files to create NFO files and eventually supporting dire4ct reading and writing of movie metadata to Mezzmo will be added.  

The first feature, manual creation of NFO files will be delivered with version 1.0.17.  It will be command line invoked with:

**mezzmo_actor.py nfo** 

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


Once you select the movie it will generate the NFO file, the poster, the fanart and the extras files and place them in the NFO folder.

![nfo4](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/16788503-c5ec-4fd7-9297-58716c51e565)

The extras file contains metadata which currently isn't supported by the NFO process / standards so these can be cut/pasted into the properties screen in Mezzmo, once the movie and NFO files are discovered by Mezzmo.  

<br>
<br>


