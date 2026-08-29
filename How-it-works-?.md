## Mezzmo Artwork Checker Overview

Updated October 12, 2024

[Mezzmo](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible Windows based media server that lets you stream all your media to your devices and web browsers inside your home and [outside your](http://www.mezzmo.com/wiki/doku.php?id=streaming_outside_your_home) home. Install Mezzmo onto your PC or laptop and start streaming all your files in minutes! The Mezzmo Artwork Checker is a tool designed to work with Mezzmo and the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) to enrich your viewing experience and make it much easier to manage Mezzmo actor / actress artwork.  

![actor-checker3_995](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/61e4ac12-00c0-44bb-aa80-7e394263474f)



Managing artwork for a large Mezzmo library can be challenging.  Couple that with ever changing artwork at the scraper sites and without a tool to assist, it can become an impossible task.  You can run maintenance on Mezzmo to fetch updated images but that can be complicated and runs the risk of modifying your other metadata, if not done properly.  Clients such as Kodi have an even more difficult time due to the lack of a real GUI interface and a limited set of built-in library management tools.  The goal of the Mezzmo Artwork Checker is to provide an easy button approach to manage your actor / actress image artwork.  

The Mezzmo Artwork Checker runs on a Windows PC with Python 3.x loaded or beginning with version 1.0.19 it is available in a Windows x64 exe format and doesn't require Python to be installed..  The Mezzmo Artwork Checker database syncs with Mezzmo's database to retrieve and update actor image information.  It also scans the 2 Mezzmo artwork image folders (Poster and UserPoster) to determine if images exist.  The Mezzmo Artwork Checker maintains its own database to track image statuses and more.  The Mezzmo artwork checker can pull images from TMDB with the provided API key and [from IMDB](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki/Configuration-File#imdb-actor-artwork), if you choose to purchase a key.  An IMDB API key is not required for the Mezzmo Artwork Checker to operate.  It only provides a second source of images after checking TMDB.  Up to 1000 actors / images can be checked in a single run.  A help screen is available to help with using the tool.  

![menu1_updated](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/fca8c723-225f-4056-a6c8-ad7da0ca2500)



The Mezzmo Trailer checker is written in Python and does require Python 3 to be loaded on the PC which it runs on unless you are running the Windows x64 version.  The Mezzmo Artwork Checker also need mapping from the PC to your Mezzmo database and artwork folders.  This is to access the database and scan the artwork folders.  As the tool runs it will display a check status for everything it does.  

 
![screen_output1_updated](https://github.com/jbinkley60/MezzmoArtworkChecker/assets/63779136/d304e395-a230-4cce-8023-7b10ab474d98)



When finished it will display a status / statistics screen to provide an update on the image fetch run and overall artwork statistics.


![screen_output4](https://github.com/user-attachments/assets/a120f251-a1f3-4714-b12a-967fe8968c6f)




<br>
<br>
<br>


