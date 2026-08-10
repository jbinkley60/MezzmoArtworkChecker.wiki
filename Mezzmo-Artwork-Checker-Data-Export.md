### CSV Data Export

Last updated August 16, 2023

The Mezzmo Artwork Checker Kodi Addon maintains a database of Mezzmo actors / actresses, what movies / TV episodes they starred in, associated artwork in the Mezzmo database, bad images found and a status on when the last time they were checked for new artwork.  The Mezzmo Artwork Checker local database is updated each time the checker is run.  

The Mezzmo Artwork Checker can export this information into 4 files (actorartwork, actor_no_match, no_tmdb_match and all_actor_matches) by running the checker with these options.

<br>

|      Command          |                                             Output                                                           |
|-----------------------|--------------------------------------------------------------------------------------------------------------|
| csv                   | Creates actorartwork and actor_no_match files which are a listing of all current and missing artwork         |
| noactor               | Creates no_tmdb_match file which is a listing of all actors / actresses with no artwork                      |
| noactor all           | Creates no_tmdb_match and all_actor_matches files are are a listing of all actor matches and missing artwork |                       


For example:  **mezzmo_actor.py csv**


<br>

Here are the fields in the four CSV files: <br>

**actorartwork file**  A listing of all actors / actresses with matching artwork <br>

|      Field Name       |                                    Definition                                              |
|-----------------------|--------------------------------------------------------------------------------------------|
| dateAdded             | When the actor / actress was added to the Mezzmo Artwork Checker database                  |
| actor                 | Actor name in Mezzmo database                                                              |
| actorMatch            | Modofied actor name for matching to Poster and UserPoster artwork files                    |
| posterFile            | Mezzmo Poster folder file name for actor                                                   |
| userPosterFile        | Mezzmo UserPoster folder File name for actor                                               |
| lastChecked           | Last time actor was checked for artwork                                                    |
| checkStatus           | Status the last time the actor artwork was checked                                         |
| mezzmoChecked         | Mezzmo checked status.  No if never checked.                                               |
| actorID		| Mezzmo dataabse actorID number for actor                                                   |
                                                                    

<br>

**actor_no_match file** A listing of all actors / actresses with maissing artwork<br>
 
|      Field Name       |                                    Definition                                              |
|-----------------------|--------------------------------------------------------------------------------------------|
| dateAdded             | When the actor / actress was added to the Mezzmo Artwork Checker database                  |
| actor                 | Actor name in Mezzmo database                                                              |
| actorMatch            | Modofied actor name for matching to Poster and UserPoster artwork files                    |
| posterFile            | Mezzmo Poster folder file name for actor                                                   |
| userPosterFile        | Mezzmo UserPoster folder File name for actor                                               |
| lastChecked           | Last time actor was checked for artwork                                                    |
| checkStatus           | Status the last time the actor artwork was checked                                         |
| mezzmoChecked         | Mezzmo checked status.  No if never checked.                                               |
| actorID		| Mezzmo database actorID number for actor                                                   |

<br>

**no_tmdb_match file** A listing of all Mezzmo actors / actresses which cannot be found on TMBD / IMDB <br>
 
|     Field Name        |                                     Definition                                             |
|-----------------------|--------------------------------------------------------------------------------------------|
| Actor   		| Actor name in Mezzmo database                                                              |
| Status                | Actor matching status.  Will indicate whether not found on TMDB or IMDB                    |
| Title                 | Mezzmo title for the actor (may be listed multiple times if starred in multiple titles)    |
| File Name             | Mezzmo file name for corresponding title                                                   |

<br>

**all_actor_matches file** A listing of all Mezzmo actors / actresses and corresponding artwork found in Mezzmo <br>
 
|     Field Name        |                                     Definition                                             |
|-----------------------|--------------------------------------------------------------------------------------------|
| Actor   		| Actor name in Mezzmo database                                                              |
| ActorID               | Mezzmo database actorID number for actor                                                   |
| PosterFile            | Mezzmo Poster folder file name for actor                                                   |
| User Poster           | Mezzmo UserPoster folder File name for actor                                               |
| Title                 | Mezzmo title for the actor (may be listed multiple times if starred in multiple titles)    |
| fileID                | Mezmo database corresponding fileID for artwork image file                                 |
| File Name             | Mezzmo file name for corresponding title                                                   |



<br>
<br>
<br>
<br>

<img width="545" height="974" alt="young_sheldon1" src="https://github.com/user-attachments/assets/28c9aa59-f161-4a05-b64b-6759d082ab6d" />

