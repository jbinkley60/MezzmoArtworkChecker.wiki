Updated March 20, 2024


Beginning with version 0.0.17 of the Mezzmo Artwork Checker additional tools to create NFO files for importing into Mezzmo, scraping files to create NFO files and eventually supporting dire4ct reading and writing of movie metadata to Mezzmo will be added.  

The first feature, manual creation of NFO files will be delivered with version 0.0.17.  It will be command line invoked with:

**mezzmo.artwork.py nfo** 

<br>

This will provide a prompt to enter the movie name (and optional release year) for which you you wish to gather NFO metadata.

![nfo1](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/08833262-a960-4436-93de-1e861383bda7)

<br>

The NFO utility will then query TMDB for movies which match your criteria and provide you a list of which movie you would like to select.

![nfo2](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/a76c7a65-e581-4373-a3ab-5e5e6a92cafd)

<br>

Once you select the movie it will generate the NFO file, the poster and fanart files and place them in the NFO folder.

![nfo3](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/03d3ac32-49ba-4a93-8582-a49564b8cbea)



