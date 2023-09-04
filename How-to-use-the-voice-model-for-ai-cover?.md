In this wiki I will teach you how to use this voice model and make cover ai.  
All step-by-step steps will be described below.  

## How to separate the vocals from the music.
As an example, we'll take the music [Mustard - Ballin](https://www.youtube.com/watch?v=Ni92kRoMNiA&ab_channel=LostPanda).
1. On third-party sites, we download videos in .mp4/.mp3 format.
2. Go to the website https://vocalremover.org/.
3. Click on "Select File" and select the music file.
4. Expect the file to be queued and compiled.
5. Once the compilation is complete, we click on the button on the bottom right and save the vocals and music separately.
## How to make cover ai.
1. Download the [RVC GUI](https://github.com/Tiger14n/RVC-GUI) application.
2. We open this application and we see.  

![app](https://media.discordapp.net/attachments/639792159469469698/1147927311430209597/image.png)

3. Download the archive with the voice model [latest version](https://github.com/YT-Narin/RVC-Model-Hans-D1/releases).
4. Without unpacking the archive, we click on the red button "Import model from .zip" in this application on the top right, then look for the downloaded archive with the voice model.
5. Further down in the parameter "Feature retrieval rate:" set it to "1.0".
6. Wait and then in "Speaker ID" on the right side of "Select a model" select the model.
7. In the "Input audio file" parameter, click "Browse" and select the .mp3 file with vocals.
8. In "F0 method", select "harvest", then set the pitch no higher than `-12`.
9. Click on "Convert" and wait. After you finish creating cover ai, you will see a button at the bottom of the screen for the location of the .mp3 file. And you can combine music and vocals in any video editor. For example Adobe Premiere Pro.