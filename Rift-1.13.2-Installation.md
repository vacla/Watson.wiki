Rift 1.13.2 installation:

- **Make sure you have Java 8 installed (Java 9 or newer won't work with Rift)**

**Option 1 - Use the MultiMC launcher:**

Get MultiMC from [https://multimc.org](https://multimc.org)
Download this zip: [https://cdn.discordapp.com/attachments/453662800460644354/583233078541942785/mmc_rift_1.13.2_jitpack_aeee80c1fb-1.zip](https://cdn.discordapp.com/attachments/453662800460644354/583233078541942785/mmc_rift_1.13.2_jitpack_aeee80c1fb-1.zip)
In MultiMC, click Add Instance from the top
Select Import from zip on the left, and select that zip file you downloaded from above. Give the instance a name on the top, and click OK to finish and Rift will get installed to that instance.
If you need further help with MultiMC, Masady made a video here: [https://www.youtube.com/watch?v=HzR9oRld08A](https://www.youtube.com/watch?v=HzR9oRld08A)
 

**Option 2 - To install Rift 1.13.2 to the vanilla launcher:**

First download the Rift installer from here: [https://www.jitpack.io/com/github/Chocohead/Rift/ jitpack-aeee80c1fb-1/Rift-jitpack-aeee80c1fb-1.jar](https://www.jitpack.io/com/github/Chocohead/Rift/ jitpack-aeee80c1fb-1/Rift-jitpack-aeee80c1fb-1.jar)
Close the Minecraft launcher if you have it running
Double click the Rift jar it to run it
If it installed successfully, then open the equivalent of the file C:\Users\xxx\AppData\Roaming\.minecraft\versions\1.13.2-rift-1.0.4-SNAPSHOT\1.13.2-rift-1.0.4-SNAPSHOT.json ( depending on your OS and user name etc.) in a text editor
Inside the libraries array, on the com.github.Chocohead:Rift line, replace the SNAPSHOT string with aeee80c1fb-1
Save the file
Done.
The game should now launch with Rift installed when you launch it using the 1.13.2-rift-1.0.4-SNAPSHOT profile in the vanilla launcher.
Image of how the json file should look like after the edit:
![fix rift](https://cdn.discordapp.com/attachments/453662800460644354/583231990652993546/rift.png)