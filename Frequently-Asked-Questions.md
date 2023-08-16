
Mezzmo and Kodi together offer a powerful combination of capabilities to maximize your media viewing experience.  This FAQ page is focused on answering questions related to the Mezzmo Artwork Checker which is designed to help you manage your actor / actress images for movies and TV episodes.  For specific questions related to the Mezzmo Kodi addon, please see [the wiki](https://github.com/Conceiva/MezzmoKodiPlugin/wiki). 


**This page is still under development with additional questions being added daily.  Please check back often.**  <br>
Last updated August 16, 2023

### Features and Functionality

**Q.**  There is a lot of mention around the Mezzmo Kodi addon.  Is it required to run the Mezzmo Artwork Checker ? <br>
**A.**  No.  They are separate pieces of software but they are designed to work together with the Mezzmo Kodi addon taking full advantage of the Mezzmo Trailer checker's features and capabilities. If you are running Kodi, it highly suggest that you look at running the [Mezzmo Kodi addon](https://github.com/Conceiva/MezzmoKodiPlugin/wiki) to maximize your Kodi / Mezzmo experience. <br>

**Q.**  The Getting Started page says that Python3 and Microsoft windows are required.  Since this runs on Python can I run it on Linux instead ? <br>
**A.**  Conceptually the Mezzmo Artwork Checker could be run on Linux but it has not been tested and you would need to have SMB mounts from Linux into your Mezzmo database and artwork locations.  While it is technically possible, running on Linux isn't supported. <br>

**Q.**  I want to store my artwork on my NAS. Is that possible ? <br>
**A.**  Yes, it is possible as long as you have assigned drive letters to your NAS artwork location in Microsoft Windows and your Mezzmo server can access the artwork folders on your NAS. using raw share names like:  \\\MyNAS\Mezzmo\Artwork isn't supported. <br>

**Q.**  I am already running Kodi with an artwork tool.  Why do I need the Mezzmo Artwork Checker ? <br>
**A.**  I believe the Mezzmo Artwork Checker is far superior to other solutions with its level of integration with Mezzmo and Kodi, [the features](https://github.com/jbinkley60/MezzmoArtworkChecker/wiki#features) it provides (including automatically downloading artwork, syncing from actor and artwork changes with Mezzmo, centralized artwork hosting vs. managing individual artwork files on each Kodi client and overall automation \ ease of support.  <br> 

**Q.**  Can I run the Mezzmo Artwork Checker with my existing Kodi artwork tool ?  <br>
**A.**  Technically you should be able to since the Mezzmo Artwork Trailer Checker does not integrate with Kodi directly.  That is handled by the Mezzmo Kodi addon.  [See here](https://github.com/jbinkley60/MezzmoTrailerChecker/wiki/How-it-works-%3F) for more information on how the pieces fit together. However it may get very complicated to keep track of which software owns which images and troubleshooting issues.<br>

**Q.**  How much storage space do I need in my Mezzmo artwork folder to store images ? <br>
**A.**  There's no exact answer for this since it is a function of the maximum resolution and the number of actor / actress images. To give some insight my Mezzmo UserPoster folder has 16K images and requires 350MB of space.  <br> 

**Q.**  When I copy new actor / actress images to the UserPosterfolder, how fast do the Kodi clients see the changes ? <br>
**A.**  For clients which access Mezzmo directly, they see the changes immediately.  This includes Kodi clients running in GUI mode.  For Kodi clients running in native mode, this will be dependent upon the [background sync process](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#mezzmo-background-sync) since that is used to replicate Mezzmo database information with the Kodi database. With Kodi you always have the option of doing an immediate sync, after making major changes to Mezzmo.  The process does a complete sync between Mezzmo and Kodi and is quick.<br> 

**Q.**  Will the Mezzmo Artwork Checker be impacted by Kodi upgrades ? Or will it impact my Kodi upgrades ? <br>
**A.**  No, to both.  Since the Mezzmo Artwork checker only reads from Mezzmo and does not interface directly with Kodi.  The Mezzmo Kodi addon runs on Kodi and it has a seamless upgrade process across all Kodi versions.  [See here](https://github.com/Conceiva/MezzmoKodiPlugin/wiki/How-it-works-%3F#managing-kodi-upgrades) for more details. <br>  

**Q.**  What is the resolution for the actor / actress images that the Mezzmo Artwork Checker saves and can it be changed ?  <br>
**A.**  Currently all images are 450x300 and the resolution cannot be changed by the user.  If thee is interest in providing other resolutions please let me know and I'll consider it for a future feature. <br>  

### Running Mezzmo Artwork Checker  

**Q.**  When I run the Mezzmo Artwork Checker with the trailer command, how do I stop it from hanging after downloading the trailers for a movie ? <br>
**A.**  The most likely cause is that the Mezzmo GUI and/or Mezzmo server service are still running causing potential database contention.  I find it happens rarely but it can happen.   <br>

**Q.**  I didn't backup my Mezzmo Artwork Checker database and have lost it.  What do i do now ? <br>
**A.**  While this situation isn't preferred, just run the Mezzmo Artwork Checker as normal and the database will be rebuilt from Mezzmo.  You will lose the prior artwork status history but it will be rebuilt as you continue to run the Mezzmo Artwork Checker.  Losing the Mezzmo Artwork Checker database will not impact any of your artwork files or artwork information in Mezzmo / Kodi<br> 

**Q.**  If I run "mezzmo_actor.py images"  without any numeric value, how many images will the Mezzmo artwork Checker attempt to fetch ? <br>
**A.**  The Mezzmo Artwork Checker will attempt to fetch the number of images based upon your TMDB Query Count and IMDB Query Count values in the  config.txt file if no images value is specified via the command line.  The maximum value for either IMDB count or TMDB count is 1000  <br> 


<br>