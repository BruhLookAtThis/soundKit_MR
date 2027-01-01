----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1

- Initial Release

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1b

For CVS
- Added CVS_v6b
- This update fixes language mixups (like English voice files showing up in the Chinese folders, etc)
- Tested on a known problem batch of like 25 sounds, checked out on all of them
- Potentially can still be more issue files so let me know

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1c

For soundMod
- Added soundMod_v5c
- This update auto-replaces spaces or periods in wem file names with underscores
- Having either of those two in the name may have caused your file(s) to not be properly processed

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1c-1

For soundMod
- Removed `(N/A)` from Human Torch and The Thing in the Character ID list for the Transcriber

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2

For soundMod
- Bank_Stream .wem files are now all converted to decimal instead of remaining hexadecimals. 
- This change is in preparation for planned methods of finding/mapping SFX .wems. 
- If you log SFX on the Spreadsheet, log BOTH the decimal and the hexadecimal number for the wem ID. 
- All the hexadecimal numbers should be 8-digits long, btw. You can go to this website if you need a number converted:
https://www.rapidtables.com/convert/number/hex-to-decimal.html

- Added ability to detect duplicate/overlapping .wem IDs
- These files will now be moved to a `4-Dupe-ID-Wems-Are-Here` folder
- Pick one of these files to install, then place the file you pick back into `2-Put-Custom-Wems-In-Here` and run the script again

- Added ability to detect ID-less .wem files
- These files will now be moved to a `5-Invalid-Name-Wems-Are-Here` folder
- Place a decimal/hexadecimal number to the front of the files name, separated from the rest of the by a hyphen or underscore if need be
- Then place the file back into `2-Put-Custom-Wems-In-Here` and run the script again (if youre still gonna use that wem at all)

- Added ability to detect .bnk-less .wem files
- These files will now be moved to a `6-Wems-With-No-Bnk-Match-Here` folder
- Place a .bnk file that uses that .wem ID into 1-Put-Vanilla-Bnks-In-Here
- Then place the file back into `2-Put-Custom-Wems-In-Here` and run the script again (if youre still gonna use that wem at all)

For CVS
- Added Transcribed subtitles for the latest update (3-13-2025)

For Extras
- Added multiple tools I use in my own workflow
- This includes a Wem Silencer (for easy Shut Up! mods), Folder Path Maker, Duplicate Name Deleter, and more
- Will probably add the rest of my tools when I have the time to make them more public use-friendly

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2b

For CVS
- Added latest Transcriber script
- Transcribed subtitles are now separated into their own folders based on the language
- Subtitles within these folders are now separated into their own .json files per-character
- Instructions updated. (Importantly, added expanded Character ID list)
- Added Pre-transcribed jsons using this latest method

For soundMod
- Slight update to instructions

General
- Renamed some stray .bat files back to .txt, in hopes virus warnings wont be incurred
- You might still get the warning tho, idk. Stupid Windows Defender lol

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2b (Phantom)

General
- Name change from soundKit to soundKit_MR
- Working on a soundKit for Tekken 8, so I dont wanna get these mixed up lol

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2c

For soundFinder
- Added more wems so 1000 files can be tested at a time
- Added subfolder compatibility
- Combined Test Number and Silence functionality into one script
- Updated instructions
- Added Changelog

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.0.0

General
- Refreshed Version number for every tool to `1.0.0`

For CVS
- Combined all functions into a single script
- Increased the processing speed for Option 1 (Renaming Base Game Files)
- Changed folder structures for all processed files to be more idiotproof
- Changed folder structures for renamed Voice files to contain character names alongside ID numbers and language
- Changed folder structures for renamed Display files to contain character names alongside ID numbers and costume
- Updated all instructions

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
Update 1.0.1

For soundFinder v1.0.1
- Updated script to no longer give errors when processing

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.0.2

For CVS v1.0.1
- Added text to Option 3 to clarify that it will execute Option 1, as that is necessary to fully complete Option 3 itself

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.0.3

General
- Created a `_Premade-Audio-Mod-Folder` folder inside of the 0_Extras folder
- This contains the folder structure for paking audio mods, so you dont need to create it manually

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.0

For soundMod
- Integrated soundFinders abilities into soundMods script.
- Added New soundFinder ability to soundMods script. Allows quick finding of similar-use sound effects for a character
 (i.e. `All` footstep SFX wem IDs, `all` jump SFX wem IDs, etc)
 (Keep in mind some characters use the same sfx with the same wem ID)
 (Because these sounds get injected into the characters individual .bnk files, this is not an issue)
 (This function is not foolproof. Some irrelevant (possibly dummy?) sounds MAY be snagged in the net)
- With those last two points, two folders were added to soundMods directory that specifically say IGNORE THEM. So DONT DELETE THEM. 
- Added `Info` selections to explain how each Option of the script works
 (These descriptions are not particularly fleshed out currently, Ill get around to making them more detailed later)
- Written Instructions in the .txt are NOT updated. Will get to this later.
- Added a 0_Extras folder, which currently contains the rest of the .txtp files for SFX stuff. 
 (Currently only have the bnk_sfx txtps for each character inside of `z0-(IGNORE-THIS)-TXTPs-Folder`)
 (This is to save a little bit of time on processing when using Option 2 of soundMod)

General
- Removed soundFinder
- Removed `NOTES.txt` out of the OLD TOOLS folder, added its contents to the zz_READ_THIS_FIRST.txt file.
- Added instructions for creating your own TXTP files in the zz_READ_THIS_FIRST.txt file. 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.1

For CVS
- Added Emma Frost to Character ID list

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.2

For Extras
- Updated File-In-Folder-Lister tool.
- It now ignores files that dont have a number in the front of their name (instead of throwing an error, preventing processing)

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.3

For CVS
- Added Option 100 & 101. These are just timesavers for logging to the MR Google Spreadsheet (https://docs.google.com/spreadsheets/d/14gbnE0TD2O4e8zrn2jSJm9HsNl5vWxFYWm4ZsndQJlA/edit?gid=281487991#gid=281487991)
- Updated script to resolve issues regarding invalid characters in folder names when Transcribing subtitles
- Updated script to resolve an issue with the `DELETE-delete` error
- Added `Info` selections to explain how each Option of the script works
 (These descriptions are not particularly fleshed out currently, Ill get around to making them more detailed later)
- Updated Written Instructions
- Updated 1_Character_IDs.txt file with the latest Characters and Costumes
- Changed `Punisher` to `ThePunisher` in the 1_Character_IDs.txt file

For soundMod
- REMINDER: Written instructions are NOT yet updated. Will update when I have time, kinda in a pinch rn

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.4

For General
- Will now be adding tool version # to subheader

For soundMod_MR 1.1.4
- Changed `x1-(OPTIONAL)-Put-Wems-To-TEST-Here` to `x1-Put-Wems-To-TEST-Here-(OPTIONAL)`
- Changed `x3-(OPTIONAL)-Put-Wems-To-SILENCE-Here` to `x3-Put-Wems-To-SILENCE-Here-(OPTIONAL)`
- Changed `z0-(IGNORE-THIS)-TESTs-Folder` to `0-Ignore-This-Folder-(TESTs)`
- Changed `z0-(IGNORE-THIS)-TXTPs-Folder` to `0-Ignore-This-Folder-(TXTPs)`
- Updated Info for Option 1
- Tweaks to automatic folder creation

- REMINDER: Written instructions are NOT yet updated. Will update when I have time, kinda in a pinch rn

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta

For soundMod_MR 1.1.9-beta
- Added Option 0. This lets you convert wav files to wem files without the need for AudioKinetic Launcher
  (In beta right now because I cant test it yet since mods dont work in Season 2 atm)
  (With that said, the previous versions download link will still be up)
- Added a 0-Put-Custom-Wavs-In-Here folder to go with this new Option 0
- Added a 0-Ignore-This-Folder-(TOOLs) folder to go with this new Option 0
- Added `z` Info option to go with this new Option 0
- Moved 0-Ignore-This-Folder-(TESTs) and 0-Ignore-This-Folder-(TXTPs) into the 0_Extras folder
  (This was done to clear up space in the main directory)
  (Their functionality/purpose remains the same, so, again, you can Ignore them)
- Renamed z1_RunMeInPowershell_SoundMod.ps1 to z1_RunMeInPowershell_SoundMod_MR.ps1 
- Renamed z2_DoubleClickMe_SoundMod.txt to z2_DoubleClickMe_SoundMod_MR.txt

- NOTE: This will come out of beta once Option 0 is confirmed working
- REMINDER: Written instructions are NOT yet updated. Will update when I...well, when I feel like it tbh

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta2

For General
- Changed CHANGELOG file format from txt to json just because I can

For CVS 1.1.9-beta2
- Updated Subtitles (5-5-2025)
- Updated Character ID List (5-5-2025)

For soundMod 1.1.9-beta2
- Updated TXTPs (5-5-2025)

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta3

For General
- Changed (almost) all .txts (except those that should be changed to .bat) to .json just because I can
- Removing `0-Ignore-This-Folder-(TOOLs)` folders in any .OLD-TOOLS-ONLY-USE-IF-NECESSARY from 1.1.9 forward
  (Doing this cause the ffmpeg.exe file takes up unnecessary space)

For soundMod 1.1.9-beta3
- DRASTICALLY increased speed on wav to wem conversion
  (Please note that it is still far slower than using the AudioKinetic Launcher for conversion)
- Changed 0-Put-Custom-Wavs-In-Here folder to 0-Put-Custom-Wavs-For-SFX-And-Voices-In-Here
  (This is in anticipation for Music wem integration, which requires separate processing)
  (Uhh...dont take `anticipation` as Im working on it, cause Im not lol Screw the music modding process, honestly)
- Moved SoundFileEditor.exe and its required files into the 0_Extras folder
- Script adjusted for this movement
  (This was just done to declutter the main directory)
- Fixed script to allow returning to main menu after selecting Option 2
- Custom wems with 8-digit > hexadecimal names can now be processed, assuming the beginning number(s) are supposed to be zeros
- Duplicate Wem Error Folder placement now works properly
- Added an Error Wem Log at the end of Option 1s completion so users know why and where their custom wems were moved (to)

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta4

For General
- Changed `soundMod` name to `SMT`
  (This was done to reduce confusion between `soundKit` and `soundMod`)

For SMT 1.1.9-beta4
- Restructured the layout for the scripts main menu
- Added Option 5. This option allows users to replace multiple files with a single source wem
  (This is useful if you want to replace multiple sounds with a single time, instead of manually copying and renaming the source wem)
- Drastically increased processing time for Option 0
- Adjusted Option 0, now outputs wems with a similar volume level as the source wav files
  (Previously it just outright converted everything to mono, resulting in stereo source wavs sounding quieter in their mono wem form)
  (Now applies a 2.0 volume boost to stereo wavs that are converted to mono wem files)
  (This is a band-aid fix until I can get stereo conversion working correctly, if I can)
- Added ffprobe.exe `0-Ignore-This-Folder-(TOOLs)`
  (This is necessary for the change in the previous point to work)
- Moved all OPTIONAL function outputs to their own folders inside of a `x0-OPTIONAL-Stuff-Is-In-Here` folder
  (This was just done to declutter the main directory)
- Changed Option 2 to fall under this Optional umbrella
- Renamed and Added folders for these Optional functions
  (This was done for clarity)
- Added Quick Instructions to the Optional functions, presented upon selecting them
  (This is just reinforcing what needs to be done for the option to work, some people need this lol)    
- Rewrote Instructions to just include how to run the script, troubleshooting, credits, etc
- Rewrote the Info options of the script to include proper instructions and notes for each option
- Added Option with a link to the Marvel Rivals Sound Documentation
- Changed `1-Put-Vanilla-Bnks-In-Here` to `1-Put-Original-Bnks-In-Here`
  (This was done because Modded .bnks can be placed here as well, for certain scenarios)

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta5

For SMT 1.1.9-beta5
- Option 0 Stereo/Mono wav-to-wem conversion fixed.
  Stereo wavs will now be converted to proper stereo wems, same for mono wavs
- SoundFileEditor.exe (and its dependcies) were moved to the `0-Ignore-This-Folder-(TOOLs)` folder
  Script functions adjusted for this change
- Option 2 leftover folders are now deleted upon script completion
- Fixed various Return To Menu issues where if no assets were placed in the appropriate folders for various functions, the script would close

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta6

For General 1.1.9-beta6
- Shifted to Github, will adjust files, layouts, etc accordingly
- Changed remaining note files to .json
- Added Github-required .json files
- Changed .txt files to .bat
  (Hopefully antivirus is not triggered in the Github download)
  (Will continue uploading to G Drive for a bit as well with this new change)
- Placed CHARACTER-ID-LIST.json file in the main directory
- Removed Character ID entries from CVS Instructions file
- Removed .OLD-TOOLS-ONLY-USE-IF-NECESSARY folder, not needed with Github integration

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta7

For CVS 1.1.9-beta7
- Added ability for script to split multi-person characters voices into separate folders
  Namely Hulk/Banner and Cloak/Dagger
- Combined Asset folders into one folder, `1-Put-Media-Local-And-WWise-Folders-Here`
- Changed WWise asset file format to .json

  MAKE SURE TO EXTRACT JSONS FROM THE WWISE FOLDER FROM NOW ON

- Changed `1_Character_IDs.txt` to `CHARACTER-ID-LIST.txt`
- Remade terminal UI
  Some option selects were shifted around

- KEEP IN MIND, NEITHER THE INSTRUCTIONS FILE NOR THE INFO OPTIONS HAVE BEEN MANUALLY/FULLY UPDATED
- I CHANGED SOME STUFF IN THE INSTRUCTIONS TO REFLECT THE NEW FOLDER AND JSON FILES FOR THE WWISE EXTRACT
- LEFTOVER ODDITIES MAY STILL BE LINGERING THO. THIS IS A BETA LOL

- WARNING AUTO-FOLDER CREATION BROKE FOR CVS. TOO TIRED TO FIX IT ATM
- JUST MANUALLY MAKE THE `1-Put-Media-Local-And-WWise-Folders-Here` FOLDER IF YOU ACCIDENTALLY DELETE IT

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta8

For CVS `1.1.9-beta8`
- Moved to `0_Extras\0-Be-Careful-In-This-Folder-(CVS)` inside of SMT
- Will no longer recieve its own version numbering
  (Will continue to be updated tho, if need be)

For SMT 1.1.9-beta8
- Integrated the renamed wem outputs from Option 1 of CVS into Option 1 of SMT
  THERE ARE NOW TWO SUB-OPTIONS INSIDE OF OPTION 1

  IF YOU CHOOSE SUB-OPTION 1:
  MOST wem files in the bnk folders bank_streams folder will be RENAMED to their CVS counterparts
  This means the majority of the `split-second` audio clips that we used to find in the bank_streams folder will be renamed now
  They will also be organized into folders, like they are in CVS

  IF YOU CHOOSE SUB-OPTION 2:
  Now, when extracting a bnk file, MOST wem files in the bnk folders bank_streams folder will be renamed AND replaced with their CVS counterparts
  This means the majority of the `split-second` audio clips that we used to find in the bank_streams folder will be the full clip now
  They will also be renamed just like they are in CVS and organized into folders, like they are in CVS

  NOTE: If you have not performed Option 1 of CVS, then this new feature will do nothing for you
        Obviously, thats because the script will have nothing to reference when trying to replace bank_streams wems
  
  NOTE 2: NEITHER THE INSTRUCTIONS FILE NOR THE INFO OPTIONS HAVE BEEN MANUALLY/FULLY UPDATED
          I CHANGED SOME STUFF IN THE INSTRUCTIONS TO REFLECT THE NEW FOLDER AND JSON FILES FOR THE WWISE EXTRACT
          LEFTOVER ODDITIES MAY STILL BE LINGERING THO. THIS IS A BETA LOL

  NOTE 3: WARNING AUTO-FOLDER CREATION BROKE FOR CVS. TOO TIRED TO FIX IT ATM
          JUST MANUALLY MAKE THE `1-Put-Media-Local-And-WWise-Folders-Here` FOLDER IF YOU ACCIDENTALLY DELETE IT

  NOTE 4: Crap, just thought of something lol. Welp, theres a reason this is a beta! Will update with some adjustments soon

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta9

For CVS
- Updated Instructions Json

For SMT 1.1.9-beta9
- Swapped Option 1 Sub-Options 1 and 2
  So Sub-Option 1 is now for modding bnk files
  Sub-Option 2 is now for extracting/renaming *MODDED* bnk files
  You will be able to hear the modded audio files in the bank_streams folder now
- Added Sub-Option 3 
  This Sub-Option will rename and replace wems in bnk files
  This is for extracting/replacing *VANILLA* bnk files
  You will be able to hear the vanilla audio files in the bank_streams folder now

  NOTE: If you have not performed Option 1 of CVS, then these new features in the Sub-Options will do nothing for you
        Obviously, thats because the script will have nothing to reference when trying to replace bank_streams wems
        So the Sub-Options will just perform their tasks like in previous versions of SMT, keeping all split-second, unnamed wems

  NOTE 2: WARNING AUTO-FOLDER CREATION BROKE FOR CVS. TOO TIRED TO FIX IT ATM
          JUST MANUALLY MAKE THE `1-Put-Media-Local-And-WWise-Folders-Here` FOLDER IF YOU ACCIDENTALLY DELETE IT

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta10

For General
- Removed Character ID List Json from main directory to avoid confusion
  The Character ID List txt in the `1_Extras` is what you should be editing if you want to add character/costume entries

For CVS
- Updated Character Costume List
- Script now auto-generates `1-Put-Media-Local-And-WWise-Folders-Here` folder upon startup

For SMT 1.1.9-beta10
- Added Option 6
  This option is for isolating modded .wem files from voice/sfx mods
  It compares and contrasts modded .bnk files against vanilla .bnk files
  It then deletes any .wem files between the two (or more) that have BOTH a matching name & a matching file size
  This leaves behind only the modded .wem files (assuming they are a different size than the vanilla .wem files, which is almost guaranteed to be the case)

- Added a `x6-ISOLATED-Wem-Stuff-Is-In-Here-(OPTIONAL)` folder (with `A-Put-Modded-Bnk-Here` and a `B-Put-Vanilla-Bnk-Here` subfolders) to accomodate this new Option 6
- Renamed `x0-OPTIONAL-Stuff-Is-In-Here` to `x1-OPTIONAL-Stuff-Is-In-Here`
- Removed Option 1s old Sub-Option 2 (because it is largely useless now that Option 6 is added)
- Renamed Option 1s Sub-Option 3 (which was for extracting/replacing *VANILLA* bnk files) to Sub-Option 2
- Changed Option 1s now-Sub-Option 2 so that it exports extracted .bnks to a `x0-EXTRACTED-Bnk-Folders-Are-Here` folder
  (This was just done to declutter the main directory)

### I AM JUST NOW BECOMING AWARE OF WEMS CONVERTED FROM WAVS NOT BEING PLAYABLE IN FOOBAR. THIS DOES NOT AFFECT INGAME PERFORMANCE, BUT ITS KINDA LAME, SO I WILL SEE IF I CAN FIX IT IN A FUTURE UPDATE!
### FOR NOW, YOU CAN PLAY THE WHOLE .BNK FILE IN FOOBAR AND HEAR THE WEM CORRECTLY, OR RE-EXTRACT THE WEM OUT OF THE BNK, AND IT WILL PLAY CORRECTLY. DUMB, I KNOW, BUT IT THAT WILL HAVE TO DO IN THE 
MEANTIME (OR YOU CAN JUST LISTEN TO THE ORIGINAL WAV, ITS THE SAME SOUND LOL)

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta11

For SMT 1.1.9-beta11
- Fix Option 0s converted WEMs. Stereo WEMs will now properly play in foobar
- Adjusted wording order for Option 1s Main Menu description to reflect the order in which the Sub-Options are placed
- Adjusted titling in the Info Options to reflect the main menu wording

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta12

For General
- Just gonna leave the version number for the update, no need to add it to SMT logs as well

For SMT
- Updated TXTPs for Ultron Update
  (For some reason, there are less TXTPs this time around. Hmmm...)

For CVS
- Updated Character ID List for Ultron Update
- Updated script to fix Percent Error
- Added Ultron Update subtitles HOWEVER Ultrons lines are not included atm

- NOTE: Long file path issue is present. Please dont try to run CVS in some long, complex directory
        Ill try to fix this, or at least alleviate it, in future updates
- NOTE: Some subtitle lines dont seem to be fully processed. I checked in FModel, and their corresponding audio files dont exist
        Ill assume the subs are just placeholders for now

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta12b

For CVS
- Added COMPLETE Ultron Update subtitles

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta12c

For General
- Changed `WWiseAudio` in the _Premade-Audio-Mod-Folder folder to `WwiseAudio`

For SMT
- Added `q` Option for exiting the terminal

- NOTE: Long file path issue is present. Please dont try to run CVS in some long, complex directory
        Ill try to fix this, or at least alleviate it, in future updates
- NOTE: Some subtitle lines dont seem to be fully processed. I checked in FModel, and their corresponding audio files dont exist
        Ill assume the subs are just placeholders for now

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 1.1.9-beta12d

For SMT
- Updated TXTPs

For CVS
- Updated Character ID List for Phoenix

- NOTE: Long file path issue is present. Please dont try to run CVS in some long, complex directory
        Ill try to fix this, or at least alleviate it, in future updates
- NOTE: (Still extracting the latest subtitles, so idk if this is still an issue) Some subtitle lines dont seem to be fully processed. I checked in      FModel,           and their corresponding audio files dont exist
        Ill assume the subs are just placeholders for now

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.0

Kinda...forgot everything I changed LOL
Ill list what I remember, might be a little vague tho

For General 
- Changed Instruction files from .json to .txt format for SMT and CVS
- Various folder names have been changed. Ill list what I remember below, forgot every single one I changed tho
- Updated terminal main menus for SMT and CVS scripts
- Updated Info sections for SMT and CVS scripts
- Added the respective Info sections material to the INSTRUCTIONS .txt for SMT and CVS

For SMT
- Changed how Option 106 works (VERY EXPERIMENTAL update):
  1. Modded .bnk is placed into `A-Put-Modded-Bnk-Here`
  2. Vanilla .bnk with the same name is placed into `B-Put-Vanilla-Bnk-Here`
  3. Option 106 is ran
  4. Modded .wem files are separated into a folder (named after the .bnk) in `C-Modded-Wems-Here`
     - If the Modded .bnk is from an older season, the wem IDs for its .wem files will be updated
  6. Corresponding Vanilla .wem files are separated into a folder (named after the .bnk) in `D-Vanilla-Wems-Here`
  7. Both Modded and Vanilla .wems are renamed to the full CVS format, if applicable
  8. However, Vanilla wems are also replaced with the full-sized CVS variant as well, if applicable
  9. Any files between these same-named folders that isnt present in BOTH folders is deleted

     This way, users will be able to hear the vanilla line that has been replaced by the modded .wem file

  10. Folders in `C-Modded-Wems-Here` or `D-Vanilla-Wems-Here` that have a 7-digit number in their name
      - matching an entry in the CHARACTER-ID-LIST.txt will have the costume name prepended to the folder name

     i.e. If `bnk_vo_1011001` is the folder name, it will become `Hulk (Default)-bnk_vo_1011001`

  NOTE: Some unused files may be left over will be leftover after processing. Its usually a very minimal amount of these.

- Changed how Option 102 works (VERY EXPERIMENTAL update):
  1. Firstly, `x102-SEARCH-Wem-Stuff-Is-Here` is changed to `x102-RENAMED-File-Stuff`
  2. This option now acts as a renamer/organizer for exported `special` sfx/display .wems from FModel
  3. The user exports these files, and places them into `A-Put-Files-To-Rename-Here`
  4. Option 102 is ran, and the wems are renamed into a state that can be used for creating modded bnks
  5. Too much to explain here, so just read the Info about this Option in the script or in the instructions file
     - Since the old Option 102 is largely irrelevant, it has been completely overwritten
     - In addition, the TXTP files have been deleted since they are now wasted space
  
- Changed how Option 1s Sub-Option 2 outputs folders
  1. Firstly, `x0-EXTRACTED-Bnk-Folders-Are-Here` is changed to `4-Your-EXTRACTED-BNKs-Are-Here`
  2. Secondly, folders output to `4-Your-EXTRACTED-BNKs-Are-Here` that have a 7-digit number in their name
     - matching an entry in the CHARACTER-ID-LIST.txt will have the costume name prepended to the folder name
  3. If the same .bnk file is processed multiple times without the user clearing out the `4-Your-EXTRACTED-BNKs-Are-Here` folder,
     - the script will append `_Old#` to the older bnk folder(s)

- Added ability for Sub-Option 2 to replace wems in display_breath files with their full counterparts

- Added Sub-Option 3 to Option 1 (VERY EXPERIMENTAL)
  1. In Season 3, NetEase changed some ID numbers for certain files, namely character Ults
  2. This led to people getting errors when attempting to rebuild their voice mods using outdated wem IDs
  3. So this Sub-Option cross references Season 2.5 subtitle information and Season 3 subtitle information
  4. If it discovers that a file has changed wem IDs between seasons, it changes the ID on your file to the new one
  5. From there, it can properly create a modded .bnk file for the current season
  6. Goes without saying that, because this update is achieved by referencing subtitle info, it does NOT work for sfx
     - That is because sfx do not have any subtitles, of course.
  7. That said, using this option will automatically convert any hexadecimal IDs on your files to decimal
     - This will happen regardless of if it finds a match to update or not
     - Im doing this to phase out the use of hexadecimals, as they are the least useful of the two formats when it comes to Rivals   

  NOTE: This relies on the contents of `0_XTRA\0-CVS\1_XTRA\SUBs-NEW-*` and `0_XTRA\0-CVS\1_XTRA\SUBs-OLD-*`
        Do not remove or modify these folders unless you *KNOW* what you are doing (Chances are, you dont. So Dont touch em.)
        Read the Info for Option 1 for more details about updating your subtitle folders for future seasons

- Changed how Option 102 outputs folders
  1. Folders output to `x102-SEARCH-Wem-Stuff` that have a 7-digit number in their name
     matching an entry in the CHARACTER-ID-LIST.txt will have the costume name prepended to the folder name

- Changed how Option 103 functions
  1. Previously, test file creation was limited to the amount of test wems available in the Tests folder
  2. Now, the script will reuse Test wems if there are more source wems than test wems
  3. `_test#` was changed to `-test#`

- Changed various folder names
  1. `4-Dupe-ID-Wems-Are-Here` changed to `x202-DUPE-ID-Wems-Here`
  2. `5-Invalid-Name-Wems-Are-Here` changed to `x203-INVALID-NAME-Wems-Here`
  3. `6-Wems-With-No-Bnk-Match-Here` changed to `x204-Wems-With-NO-BNK-MATCH-Here`
     
- All error files are now placed into a `x200-ERROR-FILEs-Are-Here` folder instead of the main directory
  - This was done to declutter the space

For CVS
- Changed Option names
- Changed some folder names
  1. `1-Put-Media-Local-And-WWise-Folders-Here` changed to `1-Put-MEDIA-LOCAL-WWISE-Here`
  2. `3-Transcribed-Jsons-Will-Be-Here` changed to `3-SUBTITLEs-Are-Here`
  3. `5-ENG-Voices-Are-Now-JPN-Here` changed to `5-ENG-FILES-With-JPN-AUDIO-Here`
  4. `5-ENG-Voices-Are-Now-CHN-Here` changed to `5-ENG-FILES-With-CHN-AUDIO-Here`

- Changed subtitles folder in 1_XTRA to `SUBs-NEW`. It contains subtitle .jsons from Season 3
- Added `SUBs-OLD` in 1_XTRA to accomodate Options of the SMT script
  This `SUBs-OLD` folder contains the subtitle .jsons from Season 2.5
- Moved non-English folders from both of these folders into `.ALL-LANGS-FOR-SUBS-OLD-*` and `.ALL-LANGS-FOR-SUBS-NEW-*` folders
  (EDIT: Also moved these two folders into an `.Unused` folder to declutter a bit)
  This was done to decrease workload on the SMT Options
  You can add a language back if you need to. I believe only `ja` and `Hans`/`zH-Hans` will be of any use
- Deleted Filename/Subtitles .jsons from this folder, leaving only the full .jsons behind (these contain both Filenames AND Subtitles)
- Changed Option 2 and Option 101 to create .json files for each NPCs voicelines
  - Their .json filenames will begin with `NPC_`
  - Certain NPCs like `Galacta` and `UltronDrone` do not follow this namescheme
  - I will try to iron this out at a later date, but its no big issue at the moment
  
- NOTE: Long file path issue has been alleviated a bit, but still, I advise you dont try to run CVS or SMT in some long, complex directory.

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.0b

For CVS
- Changed `8031: NPC_SpiderZero_VoiceID` to `8031: NPC_SpiderZeroAndMasterWeaver` in the CHARACTER-ID-LIST.txt file

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.1

For SMT
- Re-applied/added wem filename sanitization function for Options 1s Sub-Option 1 and Sub-Option 3
  - As with folder paths, spaces in filenames cause issues that prevent the script from functioning properly
  - In the video, I instructed users to refrain from using spaces, special characters, etc in their wem filenames
  - However, older versions of the script were able to bypass these issues using sanitization
  - I forgot about that for 2.0.0, so now it is added back
  - Any wem file with a space, special character, underscore, etc will have those characters replaced with a hyphen before processing
  - This should only be an issue-and-fix for SubOpt 1/3, but if other cases show up Ill look into it (Dont got time to dig around atm)
 
----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.2

For General
- Updated `SUBs-NEW` folder for Season 3.5
- Updated .usmap file for Season 3.5
- Updated `CHARACTER-ID-LIST.txt` file for Season 3.5
- Updated `.ALL-LANGS-FOR-SUBS-NEW-S3` with Season 3.5 files, renamed to `.ALL-LANGS-FOR-SUBS-NEW-S3.5`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.3

For SMT
- Re-implemented ability to process a custom wem ID for multiple bnk files that may all reference it

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.3b

For SMT
- Adjusted Option 1s file name sanitization to `only` replace spaces in the file name with hyphens
  - This should allow you to keep apostrophes, exclamation marks, @s, etc in the name if you so wish
 
NOTE: NOT EXTENSIVELY TESTED

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.4

For SMT
- It has recently been discovered that trying to process more than 580MB of wems in the `2-Put-CUSTOM-WEMs-Here` folder does not work
- Adjusted Option 1s Sub-Options 1 & 3 to throw an error if more than 580MB of wems detected in that folder, cancelling any operations
  - Users must now reduce the amount of files in that folder until it is under 580MB before they can proceed
  - Realistically, nobody should come close to hitting this limit unless they are processing a metric f**kton of wems for MULTIPLE .bnk files
- Updated relevant Info Option and Instructions file

- Updated Option 106 to remove hardcoded path requirement that was accidentally left in
  - Function should now work in more dynamic folder paths leading up to the tools main folder  
 
NOTE: NOT EXTENSIVELY TESTED

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.5

For General
- Updated `.usmap` file for Season 4

For SMT
- Changed Sanitization logs from Red to Green to reduce confusion
- Changed `Summary of Files Moved to Error Folders` to `Summary of Files Moved to Error Folders -> OR <- Files That Were Sanitized` to reduce confusion

For CVS
- Updated `CHARACTER-ID-LIST.txt` file
- Updated `SUBS-NEW` folder
- Updated `.ALL-LANGS-FOR-SUBS-NEW-S4` folder

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.6

For CVS
- Added DEV Option 201
  This option is intended to be used AFTER executing Option 2 or 101 to generate subtitles
  Once that is done, you can use this option to further separate subtitles/filenames
  It will split it up characters that have multiple voices under the same 4-digit ID
  It accomplishes this by utitlizing 5 digits of the ID instead
  This is because the 5th digit (typically) separates these different entities
  For instance, Cloak & Dagger are `1025`, but Dagger is `10250` and Cloak is `10251`
- Updated `CHARACTER-ID-LIST.txt` file to included these 5-Digit ID numbers
  Future dual-voice characters should have their 5-digit IDs listed here for compatibility with Option 201

NOTE: This is NOT heavily tested AT ALL! Like, WHATSOEVER! Ill get to that later, way too tired rn 
      Also, this does not fix Doctor Stranges issue with the Madness costume voice

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.7

For SMT
- Adjusted Option 1s Sub-Options to ignore underscores during sanitization
  Now wems with the default CVS formatting will remain untouched

- Added Option 1 Sub-Option 5
- This option will update outdated wem IDs without creating a bnk file

For CVS
- Removed `-Filenames.json` and `-Subtitles.json` files out of the `SUBS-NEW` folder

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.7b

For General
- Updated .usmap file

For CVS
- Updated subtitle jsons in the `SUBS-NEW` & `.ALL-LANGS-FOR-SUBS-NEW-S4` folders
- Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.8

For SMT
- Updated Option 102 to handle any file structured like `NAME_HERE (######)`
  Previously this was too restrictive, but now it can work with files like `bnk_ui_share (236255246).wem`
- Updated Option 102 to handle any file type, so long as the name is structured like `NAME_HERE (######)`
  Sometimes, files can be exported as wavs instead of wems. Now the script can handle those wav files too.

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.8b

For SMT
- Updated Option 0 to support subfolders
  Now you can place .wavs in separate subfolders, and they will be converted to .wems in subfolders of the same name.

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.8c

For General
- Updated .usmap file

For SMT (Accidentally deleted the logs for the Phantom updates in 2.0.8b, so writing this here, or at least what I remember)
- Fixed Option 102 to work with any file formatted like so: `Base_Name (#####)`
- This allows for a much wider range of extracted files to be rewritten properly
- Adjusted Option 105 to handle files with any extension, not just .wem files.

For CVS
- Updated subtitle jsons in the `SUBS-NEW` & `.ALL-LANGS-FOR-SUBS-NEW-S4` folders
- Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.8e

For General
- Updated .usmap file
- Added version number to script(s) main menu

For CVS
- Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!
  
----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.9

For General
- Updated Mapping File
- Updated CHARACTER-ID-LIST.txt
  Added 5-digit codes for all playable characters
  Added more characters/a LOT of costumes (thanks to SFX organizing being a thing now)
    
For SMT
- Integrated SFX Renaming for Option 1 Sub-Option 2 (EXPERIMENTAL)
- Added .mp3, .m4a, .flac, and .ogg support to Option 0 (EXPERIMENTAL)
- Added volume amplification options to Option 0 (as low as x0.1 or high as x5.0) (EXPERIMENTAL)
- Fixed Wem ID Updating for Sub-Option 5 (EXPERIMENTAL)
  NOTE: Wem ID Updating functions were reworked as a whole
        With that said, not much testing has been done yet.
- Added Log files for updated Wem IDS. (EXPERIMENTAL)
  These can be found in 0_XTRA\0-LOGS\ when processed.
  File name structure is as follows: Updated_Wem_IDs_5-DIGITCHARAID_CHARANAME
  Inside will be a list of old filenames followed by their new, updated names

For CVS
- Integrated SFX Renaming & Organization for Option 1 (EXPERIMENTAL)
  NOTE: THIS NOW REQUIRES YOU TO DO THE FOLLOWING:
  - In Fmodel, Navigate to `Marvel/Content/Marvel/`
  - Select the Wwise folder, then Export it as `.json`
  - Select the Wwise folder again, right click it, then choose `Save Folder`s Packages Audio`
  - This will export into a `WwiseAudio` folder, just like you got when exporting the
  - `Media` folder.
  - You can do both of these exports and then move that whole WwiseAudio folder into
    the `1-Put-MEDIA-LOCAL-WWISE-Here` folder.
  NOTE: I have added a `0-DELETE-LIST.txt` file in `1_XTRA\0-DATA\` specifically for this new function
        You can ignore this file, but for anyone curious, this file contains a list of
        text strings that are present in some filenames that are saved after you do
       `Save Folder`s Packages Audio`
        Files with these text strings in their name are essentially worthless, therefore I have them auto-deleted to save you some space.
       At the time of writing, those entries are:
       - (Chinese(CN))
       - (SFX)
       - (English(US))
       - (Japanese(JP))
       - vo_

       The first 4 are absolutely worthless, as those files do not contain ID numbers that we can utilize.
       From the little testing I`ve done, `vo_` is also worthless, tho I may potentially find a use for those files in the futue. BIG maybe tho.
   
- Integrated Dev Option 201 into Option 2 and Option 101
  Removed Dev Option 201 from the menu selection
- Tweaked `CHARACTER-ID-LIST.txt` contents to specify 5-digit outputs being `ONLY` for the parenthesied character (Wait...WTF Was This? Lol I Forgot)

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.9b

For General
- Updated .usmap file

For CVS
- Updated `CHARACTER-ID-LIST.txt` file
- Updated `SUBS-NEW` and `ALL-LANGS-FOR-SUBS-NEW` to Season 5.5
- Updated `SUBS-OLD` and `ALL-LANGS-FOR-SUBS-OLD` to Season 5

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.9c-2.0.9g (PRE-RELEASE VERSION, THIS INCLUDES SFX SORTING FOR THOSE WHO HAVE WATCHED BOTH THE MAIN TUTORIAL VID AND THE 2.0.9 UPDATE VIDEO IN ITS DESCRIPTION)

UPDATE 2.0.8g (`SAFE` VERSION, THIS DOES NOT INCLUDE SFX SORTING, FOR THOSE WHO ONLY WATCHED THE MAIN TUTORIAL VID)

For General
- Updated `.usmap` file

For CVS
- Updated `CHARACTER-ID-LIST.txt` file
- Updated Subtitles

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.9h

For SMT
- Enabled wem file name replacement (based on contents inside of `2-RENAMED-WEMs-Are-Here`) for Option 1 Sub-Option 4.
- Reworked Option 1 Sub-Option 2 to ALWAYS replace files with matching counterpart from `2-RENAMED-WEMs-Are-Here`, removing larger source file size exception.
- Option 1 Sub-Options 2 & 4 now automatically clear leftover files in the 0-TOOLS folder, fixing an earlier oversight.
- Fixed incorrect output folder renaming when using Sub-Option 2 and 4 multiple times on the same .bnk file(s)
- Fixed Option 1 Sub-Option 3 & 5 adding files that did not have a decimal change to the Update Log file.

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.9i

For SMT
- Fixed Option 106 not renaming files in the `C-Modded-Wems-Here` folder.

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.0.9j

For SMT
- Updated all relevant options to accommodate change from .json files to .txt files for updating wem IDs
- Rearranged Option 1s Sub-Options into relevant groupings

For CVS
- DRASTICALLY increased the time it takes to complete Option 2/101 (literally a 90%+ speed increase)
- Script now outputs the subtitle files as .txt instead of .jsons
- Fixed Option 2/101 not properly outputting NPC subtitles
- Swapped `SUBS-NEW` and `.ALL-LANGS-FOR-SUBS-NEW-S6` files with the new .txt files. (Check NOTE below)

NOTE: This is NOT heavily tested!
NOTE: Written instructions not updated yet. Im lazy lol
NOTE: Because of the switch to .txt from .jsons, Wem ID updating will be pretty much defunct until Season 6.5
      This feature shouldnt really be important anyway, as the SUBS-OLD folder was reset to Season 5.5 anyway
      And as far as I know, no wem IDs were changed since then.

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.0

For CVS
- Fixed an issue where characters who had different voice files/lines for a DLC costume would not get separate subtitle files for those lines.
- Updated Subtitles
 
NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.1

For General
- Updated `.usmap` file
- 
For SMT
- Adjusted Option 1s Sub-Option 2 to prioritize replacing the content of extracted audio files with the larger of any multiple matching files
- Additionally, if extracted files have multiple matches, the longest name is used for the renaming process (This aspect also affects Sub-Option 3)
- Adjusted Option 1s Sub-Options 2 and 3 to rename overlapping extracted folders that dont contain 7-digit numbers
- NOTE: For folders that dont contain a 7-digit number, they are appended with `_Old#` even on the very first run.
        If I can find a way around this logically, Ill do it in another update, but for the moment, I dont really care too much

For CVS
- Adjusted Option 1/100 to move the Media folder into the 2-RENAMED-WEMs-Are-Here folder at the end of operations to accommodate the SMT changes (well, its the other away around but yeah)
- Adjusted Option 1 to ignore missing SFX folders/files instead of giving a crazy amount of errors, which scared some people lol
- Updated `CHARACTER-ID-LIST.txt` file



NOTE: This is ABSOLUTELY NOT heavily tested! Like moreso than other releases, Im too tired to run my typical checklist :p
NOTE 2: This fix was implemented in order to get the `expected` results when using Sub-Option 2 on the `bnk_amb_timesquare.bnk` file
        (I was looking for the full disco room soundtrack file). If you have already ran CVS AFTER the addition of the disco update files, then 
        all you need to do to take advantage of this update is move the `Media` folder out of `1-Put-MEDIA-LOCAL-WWISE-Here` and into `2-RENAMED-WEMs-Are-Here`.
        If you havent run CVS after the disco update, then...well, go do that first lol
        
----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.2

For SMT
- Changed `0-Put-CUSTOM-WAVS-Here` to `0-Put-SOURCE-AUDIO-Here`
- Fixed issue where Option 0 would not retain source audio channel count
- Adjusted Option 0 to support .wem files. Useful for quickly amplifying their volume levels
  Added `vgmstream-cli.exe` to a `0_XTRA\0-TOOLS\0-VGCLI\` to enable this new feature

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.2b

For SMT
- Fixed issue where using Option 1s Sub-Options would remove files crucial for Option 0 wem adjustment
- Adjusted issue where audio files longer than 18 minutes would not work with Option 1s Sub-Options
  NOTE: Currently, audio length is limited to 18 minutes when making modded bnks with this tool
        A fix is being planned, but there are no guarantees it will come to fruition

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.3

For SMT
- Reverted `fix` for 18+ minute audio files, kept getting soundTool crashes.
  NOTE: In my tests, 11 minutes is the longest an audio file can be without crashing anything
        I have placed a note at the top of the scripts main menu about this
- Added a new Option 107 (EXPERIMENTAL). This Option auto-renames your audio files to the wem IDs of key sounds.
- These key sounds will be listed in in an `AUDIO-ID-LIST.txt` file inside of the `0_XTRA` folder
- It is completely user-editable. A community-contributed list will be available on the Rivals Audio Spreadsheet
- Users will place their audio file(s) into `x100-XTRAs-Are-Here\x107-ASSIGN-Wem-Stuff\A-Put-Audio-Files-To-ASSIGN-Here`
- Then they will ensure whatever audio file they intend to replace is listed in the `AUDIO-ID-LIST.txt` file
- Then they will choose Option 107 from the main menu
- Here, the script will show basic instructions, and below this, the current audio file that is being processed
- Below that will be a list of entries from the `AUDIO-ID-LIST.txt` file with a corresponding selection number
  NOTE: All of these entries (should) be listed alphabetically, even if the `AUDIO-ID-LIST.txt` file doesnt have them listed like so.
- Upon choosing a number for their entry, the user will be taken to the Option 0 menu, where they can amplify the audio, if need be
- After finishing there, the output wem file will be place into a folder in 2-Put-CUSTOM-WEMs-Here
- This folder will be named after the `AUDIO-ID-LIST.txt` entry, with the original name of the audio file appended
  For example: If you placed `MyStupidSong.wav` into A-Put-Audio-Files-To-ASSIGN-Here
               And you selected `Luna Snow (Default-P13) Ult (VO)-bnk_vo_1031001` in Option 107
               Then your output wem will be inside of `Luna Snow (Default-P13) Ult (VO)-bnk_vo_1031001-MyStupidSong`
- This makes it extremely easy to determine what file is what song, for what character, and for what audio file
- The namescheme of the entries also includes which .bnk file you should be using to compile your mod too  

NOTE: Info Option for 107 is not made yet. I`m lazy lol.

For CVS
- Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.3b

For General
- Updated .usmap file

For SMT
- Slightly changed namescheme layout for `AUDIO-ID-LIST.txt` file
- Added note that Option 102 no longer exists on the main menu
- Added link to new SFX Sorting Video Guide at the top of the main menu
- Removed leftover 0-Put-CUSTOM-WAVS-Here folder from the download

For CVS
- Updated `CHARACTER-ID-LIST.txt` file
- Updated `AUDIO-ID-LIST.txt` file
- Replaced `.ALL-LANGS-FOR-SUBS-NEW-S5.5` .jsons with .txt versions
- Added Season 2.5, Season 4, and Season 5.5 txts to `SUBS-OLD`
  Theoretically, this should allow updating old mods again, but it will take much longer (again, in theory)

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.3c

For General
NOTE: Previous versions of scripts can be found within `3_XTRA/.OLD-STUFF`

For SMT
- Adjusted Option 0 to auto-sanitize files that have invalid characters in their name
  Spaces, brackets, parenthesis, and other special characters that could cause errors will be removed
  Hyphens and Underscores will not be affected

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.3d

For SMT
- Added Developer Option 200. This just amplifies the volume level of audio files, like Option 0 does,
  but does not convert them to wem, and instead outputs those files to a `0_XTRA/0-DEV` folder
- Adjusted Option 0 and Option 200 to display amplification level at the end of processing
  I kept forgetting what level I chose so this is mainly just for my dumbass
- Added `Press Q to return to main menu` options for Option 0 and Option 200

For CVS
- Updated `SUBS-NEW` and `.ALL-LANGS-FOR-SUBS-NEW-S6` with the proper latest subtitle files
  
NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.3e

For General
- Updated .usmap file
  
For SMT
- Updated Main Menu layout

For CVS
- Updated Main Menu layout
- Updated `CHARACTER-ID-LIST.txt` file
- Updated `AUDIO-ID-LIST.txt` file
- Updated Subtitles

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.4

For General
  
For SMT
- Adjusted Main Menu
- Added Info Option x (Largely empty for now)
- Updated AUDIO-ID-LIST.txt file
- Adjusted DEVELOPER Option 200 to output into `0_XTRA/0-DEV/DEV-200-AMPED-AUDIO` folder
- Adjusted DEVELOPER Option 200 to show processed file count at end of operations
- Added DEV Option 203. This allows converting .wem files in `0-Put-CUSTOM-AUDIO-Here`
  to .wav files, output into `0_XTRA\0-DEV\DEV-203-CONVERTED-WEMS`

 (LARGELY IRRELEVANT FOR ANYONE BUT ME)
- Adjusted aspects of code, mostly pertaining to folder references
- Added DEV Option 201. Allows removing a user-specified appendage from all files in the
  `2-Put-CUSTOM-WEMs-Here`. Mainly for those of us using the Wwise AudioKinetic App to clean
  up the filenames quickly
- Added DEV Option 202. This option copies bnks from `3-Your-MODDED-BNK-Is-Here` into
  `0_XTRA\0-DEV\DEV-202-REPAKED-BNKS\1-PUT-BNK-FILES-HERE`, then automatically runs the z2_DoubleClickMe_RPK_AUTO_MR.bat
  file located there. Practically an auto-repaker, renamer, and organizer cause I`m lazy. Will eventually try
  to get this combined with Option 1 Sub-Option 1 so I can one-click create bnks and repak/organize

For CVS
- Fixed Option 101s Filename and Subtitles txts having mismatched amount of lines

NOTE: This is NOT heavily tested! Im tired af rn tryna upgrade this crap,
      so if it explodes and nukes your neighborhood...RIP! You died never hitting Diamond III!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.5

For General
- Updated `.usmap` file

For SMT
- Replaced backend SoundFileEditor with BNKTool, courtesy of JohnnYoru and auri thedarkdame
- With this change, the 580MB limit is now removed, as well as the 11 minute duration limit
  If you are still creating mods with Vorbis wems, I still recommend doing that just to save space
- Updated Main Menu
- Moving Warnings/Notes from Option 1 to Option Z

For CVS
- Updated `CHARACTER-ID-LIST.txt` file
- Updated Main Menu
- Moving Warnings/Notes from Main Menu to Option Z

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.6

For SMT
- Changed how Main Menu Info Options are accessed: Users now type `i` and then the number of the Option to access the Info page
  For example: To see the info for Option 0, type `i0` and hit Enter
- With that, cleared out the Info options list from the Main Menu
    
- Added Option 199. This option clears all work folders of all files and folders. These work folders include (as of the time of writing):
1-Put-ORIGINAL-BNKs-Here
2-Put-CUSTOM-WEMs-Here
3-Your-MODDED-BNK-Is-Here
A-Put-Files-To-Rename-Here
B-RENAMED-FILES-Are-Here
A-Put-Wems-To-TEST-Here
B-Your-New-TEST-Wems-Are-Here
A-Put-Wems-To-SILENCE-Here
B-Your-New-SILENCED-Wems-Are-Here
A-Put-Wems-To-REPLACE-Here
B-Put-The-REPLACEMENT-Wem-Here
C-Your-New-REPLACED-Wems-Are-Here
A-Put-Modded-Bnk-Here
B-Put-Vanilla-Bnk-Here
C-Modded-Wems-Here
D-Vanilla-Wems-Here
A-Put-Audio-Files-To-ASSIGN-Here
1-PUT-BNK-FILES-HERE
2-FINAL-PAK-FILES-ARE-HERE
DEV-200-AMPED-AUDIO

- Replaced 0-Silent.wem with a smaller file size version
- Removed Option 203, added functionality to Option 200. If wem files are detected in
  `0-Put-CUSTOM-AUDIO-Here`, script now asks user if they want to convert any .wems to .wav.
- Adjusted script to only generate `Option107-Temp` when needed, and delete afterwards
- Fixed Option 106 not renaming output wem files (how many times I gotta teach you this lesson old man???)

(LARGELY IRRELEVANT FOR ANYONE BUT ME)
- Adjusted Option 202 to automatically execute Option 1 Sub-Option 1, automatically proceed to repak & rename, then automatically move to Paks folder

For CVS
- Changed how Main Menu Info Options are accessed: Users now type `i` and then the number of the Option to access the Info page
  For example: To see the info for Option 100, type `i100` and hit Enter
- With that, cleared out the Info options list from the Main Menu

- Updated `CHARACTER-ID-LIST.txt` file
- Fixed Option 101 Filenames/Subtitles txt files mismatch entry count  (how many times I gotta teach you this lesson old man???)
- Added Option 200. This executes both Option 1 & 2 automatically 
- Added Option 201. This executes both Option 100 & 101 automatically 

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.6b-e

For General
-Placed the now-old 2.1.6 SMT/CVS scripts in the 3_XTRA/.OLD-STUFF folder
-Added Season 7 .usmap file

For SMT
-Fixed an error with the correct Error folders not properly generating
-Fixed Error folders being automatically created when executing Option 1 Sub-Option 1 even though there were no error files available to place into them
-Replaced PCM Silent/Test wems with Vorbis versions (Basically just reduced their total size from 100MB to 14MB)
-Updated version number in main menu

For CVS
-Fixed an issue where Option 2 was matching the wrong subtitles to filenames.
-Updated `CHARACTER-ID-LIST.txt` file for Season 7
-Updated Subtitle Folders
-Updated version number in main menu

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.7

For General
-Updated .usmap file

For CVS
-Fixed an issue with Option 1/100/200/201 where SFX folder output would always be empty
-Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.7b-c

For General
-Updated .usmap file for Season 7 (Manhattan Update)
-Updated .usmap file for Season 7.5 (Black Cat Update)

For SMT
-Updated Option 202 to clear `3-Your-MODDED-BNK-Is-Here` folder before processing.

For CVS
-Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.8

For General

For SMT

For CVS
-Fixed Option 1/100 not organizing character voice folders into action-type subfolders
-Fixed Option 1/100 not organizing character SFX/Display folders into a general folder for that character
-Fixed Option 1/100 not organizing non-character SFX files into sound-type subfolders
-Fixed Option 1/100 not renaming the `TEMP_ORG` folder to `_OtherSFX`
-Fixed Option 2/101 outputting subtitles as a `\` instead of the actual subtitle its supposed to be
 NOTE: This is a little wonky, might contain extra quotation marks, but we in a much better spot than before

-Updated `CHARACTER-ID-LIST.txt` file (A DareDevil outfit was missing)
-Updated SUBS folders

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UUPDATE 2.1.8b

For General
-Updated usmap file

For SMT
-Fixed Option 1s Sub-Option 3 not organizing wems into action type subfolders
-Fixed Option 1s Sub-Option 3 not moving action type subfolders out of the bank_streams folder
 (and subsequently deleting the bank_streams folder and data.txt file)

(LARGELY IRRELEVANT FOR ANYONE BUT ME)
-Adjusted DEV Option 202, it now moves folder-less pak files into ~mod-AUDIO
-Adjusted DEV Option 202 to use a 3-point organization system that works like so:

 BnkFileName:FolderName:PakFileName

 -This is backwards compatible with the previous formatting
 -If there is no 3rd element, then the second will be used as both the folder and the pak file name

For CVS
-Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.1.9

For General

For SMT
-Added logs. Every executed Option now has its terminal logs output to a .txt file, placed in 0_XTRA/0-LOGS-SMT
-Fixed Option 107 appending wem file names onto the output folders instead of the wem itself 

For CVS

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.0

For General
- Added Updater .bat file. Double clicking this will download the latest release .zip of SoundKit_MR

For SMT

For CVS
-Added logs. Every executed Option now has its terminal logs output to a .txt file, placed in 1_XTRA/0-LOGS-CVS

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.0b

For General
- Updated .usmap file

For SMT
- (Mostly) fixed Option 1s Sub-Options 2 & 3 matching full name wem IDs with files that were technically for diff characters
  - FOR EXAMPLE: If working with bnk_sfx_1029001, a wem ID like `257406618` could be matched with `257406618-sfx_1057001_trans1_right_impact_play.wem`
  - Now, the script will try its best to match the new wem name with the corresponding bnk
  - So if working with bnk_sfx_1029001, 257406618 will be matched to a name that also contains Magiks ID in it, like `257406618-sfx_1029001_trans1_e_impact_play`
  - This also (mostly or somewhat) works with bnks that dont have any ID number in their name, like `bnk_impact_general.bnk`
  - `48277740` will be matched with something like `48277740-impact_general_burst_projectile_play` instead of `48277740-sfx_1044001_left_shot_impact_play`

For CVS

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.1 (IF SOMETHING DOESNT WORK, TRY USING v2.2.0b)

For General

For SMT
- Option 199 now displays how many files are within the folders that are going to be cleared
- Option 1s Sub-Option 2 now has progress logs
- Internal improvements (NOT HEAVILY TESTED)

For CVS

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.1b-f

For General
- Updated .usmap file

For SMT
- Fixed issues in AUDIO-ID-LIST.txt listings
- Adjusted Option 107 UI a little
- Adjusted Main Menu
 
For CVS
- Updated `CHARACTER-ID-LIST.txt` file
- Updated Subtitle Stuff
- Added some files and folders to the DEV-202-REPAKED-BNKS folder
- Adjusted Main Menu

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.2

For General
- Zipped the Misc-Tools folder in `3_XTRA\`
  - Preparing for the next major update, so dont mind this

For SMT
- Added `i` (individual) and `a` (all) modes to Option 0/Option 200
  - `i` mode allows users to individually amplify the volume of certain audio files
  - `a` mode switches back to the mass amplification mode, where all remaining files will get the same amp level
    - Users will choose Option 0/100, then press `i` and hit enter
    - The script will then list every audio file available to amplify in a numbered order
    - The user selects the number next to the file they want to individually amplify
    - They then select the amp level and hit enter
    - The script amplifies this file, then refreshes the list with the remaining files
    - When the user is done with individual amplifications, they can type `a` to switch back to `all` mode
    - This will allow them to apply a blanket amp level to the remaining audio files
 
For CVS

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.3

For General

For SMT
 
For CVS
- Adjusted Options 1/100/200/201 to automatically move the Media folder out of `2-RENAMED-WEMs-Are-Here` and into `1-Put-MEDIA-LOCAL-WWISE-Here` IF:
  - There is no Media folder in `1-Put-MEDIA-LOCAL-WWISE-Here`
- If `1-Put-MEDIA-LOCAL-WWISE-Here` already has a Media folder, then `2-RENAMED-WEMs-Are-Here` is deleted before Options 1/100/200/201 begin processing
- Options 1/100/200/201 now warn the user if they do not have a Media folder available to use
  - They are given the option to proceed (NOT RECOMMENDED UNLESS YOU KNOW WHAT YOU ARE DOING)
    - Subtitles and SFX may still be organized if you decide to proceed and have the necessary files within `1-Put-MEDIA-LOCAL-WWISE-Here`

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.3b-d

For General
- Updated .usmap file

For SMT
 
For CVS
- Adjusted Options 1/100/200/201 to (hopefully) solve the "Cannot find path 'blah\blah\blah (SFX) .wem' because it does not exist" error

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-1 
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General
- Updated .usmap file
- Moved/Renamed `3_XTRA` to `0_XTRA\1-MISC-STUFF`
- Renamed `Audio-Mod-Folder` to `2-MOD-Paking-Folder`
- Renamed `Example-Mod-Files` to `1-EXAMPLE-Mod-Files`
- Renamed `Misc-Tools` to `3-RANDOM-Tools`
- Renamed `File-In-Folder-Lister_v1.1.0` to `2-FILE-IN-FOLDER-Lister_v1.1.0`
- Renamed `Folder-Path-Maker_v1` to `3-FOLDER-PATH-Maker_v1`
- Added `1-WORK-BNK-Updater` to `1-MISC-STUFF`
  - To use this tool, extract the `WwiseAudio` folder from FModel as `uassets` (this will give you latest .bnk files)
  - Place the English .bnk files in `0_XTRA\1-MISC-STUFF\3-RANDOM-Tools\1-WORK-BNK-Updater\0-PUT-ALL-NEW-BNKS-HERE\English(US)`
    - You can delete the Chinese and Japanese .bnks
  - Place the remaining .bnk files in `0_XTRA\1-MISC-STUFF\3-RANDOM-Tools\1-WORK-BNK-Updater\0-PUT-ALL-NEW-BNKS-HERE\`
  - Place all vanilla .bnks that you use for your mod making in `1-PUT-ALL-WORK-BNKS-HERE`
    - (You can use subfolders if you wanna put things in groups. Some example folders are included, you can rename these if you want)
  - Run the `z1_RunMeInPowershell_BNK_MR.ps1` or `z2_DoubleClickMe_BNK_MR.bat` file
  - Press 1 in the terminal window
  - The script will update all of your .bnks to the latest versions (that you placed in `0-PUT-ALL-NEW-BNKS-HERE`), outputting them into `2-NEW-WORK-BNKS-ARE-HERE(\YourSubfoldersIfAny)`
  - Useful for quickly grabbing the latest .bnks for when you need to recompile mods after a game update
    - (I use 76 bnks myself. I am NOT going to manually pick those out every game update lol)

For SMT  (Now `SDKT` after SMT-CVS merge)
- MERGED CVS INTO SMT
- THIS MERGED SCRIPT WILL NOW BE CALLED `SDKT`
- MIGRATED Option S (Formerly known as Option 201) FROM THE OLD CVS SCRIPT INTO THE SDKT SCRIPT 
- THIS IS NOW THE ONLY `CVS` OPTION AVAILABLE, FOR LOGISTICS REASONS. RIP OPTION 1, 2, 100, 101, AND 200 OF THE OLD CVS SCRIPT
- THIS OPTION S COVERS EVERYTHING THAT CVS WAS ABLE TO DO, SO YOU WILL NOT BE MISSING OUT ON ANYTHING
- Merged + Updated `zz_INSTRUCTIONS_SMT_MR.txt` and `zz_INSTRUCTIONS_CVS_MR.txt` into `zz_INSTRUCTIONS_SDKT_MR.txt` file*
  - *INSTRUCTIONS FILE ISNT UPDATED WITH THE v2.9.9-beta-1 ADJUSTMENTS YET

- Renamed `CHARACTER-ID-LIST.txt` to `0-CHARACTER-ID-LIST.txt`
- Moved `0-CHARACTER-ID-LIST.txt` to `0_XTRA\0-TXTs\`
- Moved `0-DELETE-LIST.txt` to `0_XTRA\0-TXTs\` 
- Moved/Renamed `1-Put-MEDIA-LOCAL-WWISE-Here` to `0_XTRA\0-CVS-INPUT`
- Moved/Renamed `2-RENAMED-WEMs-Are-Here` to `0_XTRA\0-CVS-OUTPUT`
- Moved/Renamed `3-SUBTITLEs-Are-Here` to `0_XTRA\0-CVS-OUTPUT`
- Moved/Renamed `5-ENG-FILES-With-JPN-AUDIO-Here` to `0_XTRA\0-CVS-XTRA\0-JPN-To-ENG`
- Moved/Renamed `5-ENG-FILES-With-CHN-AUDIO-Here` to `0_XTRA\0-CVS-XTRA\0-CHN-To-ENG`
- Moved/Renamed `0-LOGS-CVS` to `0_XTRA\0-LOGS`
- Renamed `0-LOGS-SMT` to `0-LOGS`

- Updated Main Menu
- Updated Info Options (STILL NEEDS WORK)

- Moved/Renamed `DEV-200-AMPED-AUDIO` to `x100-XTRAs-Are-Here\x100-AMPED-AUDIO-Stuff`
  - Changed its Option # from 200 to 100
- Moved/Renamed `DEV-202-REPAKED-BNKS` to `x100-XTRAs-Are-Here\x101-REPAKED-BNKS-Stuff`
  - Changed its Option # from 202 to Option 1s Sub-Options 6 (More on this below)
- Moved/Renamed `0_XTRA_202` to ``x100-XTRAs-Are-Here\x101-REPAKED-BNKS-Stuff\0_XTRA_101`  
- Changed `Option 199` to `Option c` (c = clear)

- Moved/Renamed `0-TOOLS` to `0-TOOLS-ALL\0-BNKR`
- Moved `0-VGCLI` to `0-TOOLS-ALL\0-VGCLI`
- Moved `0-TESTS` to `0-TOOLS-ALL\0-TESTS`
- Moved `0-TEMP` to `0-TOOLS-ALL\0-TEMP` (generated on demand)
- Moved/Renamed/Updated `AUDIO-ID-LIST.txt` to `0_XTRA\0-TXTs\0-AUDIO-ID-LIST.txt`
- Moved/Renamed `SUB-ID-LIST.txt` to `0_XTRA\0-TXTs\0-PAK-NAME-LIST.txt`
- Moved `0-KEY.txt` to `0_XTRA\0-TXTs\`
- Moved `0-CONFIG.txt` to `0_XTRA\0-TXTs\`
- Moved `SUBS-NEW` to `0_XTRA\0-TXTs\`
- Moved `SUBS-OLD` to `0_XTRA\0-TXTs\`
- Moved `list.txt` generation to `0_XTRA\0-TXTs\`

- Adjusted script to automatically download these files from various Github pages IF they do not already exist
  - 0-AUDIO-ID-LIST.txt (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-AUDIO-ID-LIST.txt)
  - 0-CHARACTER-ID-LIST.txt (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-CHARACTER-ID-LIST.txt)
  - 0-DELETE-LIST.txt (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-DELETE-LIST.txt)
  - 0-KEY.txt (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-KEY.txt)
  - 0-PAK-NAME-LIST.txt (and three numbered variants*) (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-PAK-NAME-LIST.txt)
    - *If files whose names start with `0-PAK-NAME-LIST-1`, `0-PAK-NAME-LIST-2`, or `0-PAK-NAME-LIST-3`
    - already exist in the `0-TXTs` folder, then their variant is skipped
    - For Example: If `0-PAK-NAME-LIST-1-MyCustom.txt` already exists, then `0-PAK-NAME-LIST-1.txt` will not be generated
  - 0-SUBS.zip (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-SUBS.zip)  
  - 0-TESTS.zip (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-TESTS.zip)
  - 1-MISC-STUFF (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/1-MISC-STUFF.zip)
  - BNKTool (https://github.com/JohnnYoru/BNKTool/releases/download/v1.0.0/Windows.zip)
  - ffmpeg.exe/ffprobe.exe (https://github.com/GyanD/codexffmpeg/releases/download/7.1.1/ffmpeg-7.1.1-essentials_build.zip)
  - UassetTool (https://github.com/XzantGaming/UAssetToolRivals/releases/tag/v1.5)
  - vgmstream-cli (https://github.com/vgmstream/vgmstream/releases/download/r2083/vgmstream-win64.zip)
  - z2_DoubleClickMe_SDKT_MR.bat (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/z2_DoubleClickMe_SDKT_MR.bat)
  - zz_INSTRUCTIONS_SDKT_MR.txt (https://github.com/BruhLookAtThis/soundKit_MR/blob/main/zz_INSTRUCTIONS_SDKT_MR.txt)  
    
- Created Option `u`
  - This option lets users manually start a download of the above listed files
    - NOTE: The 0-PAK-NAME-LIST.txt files will require a confirmation from the user
  - This is for when the script startup auto-download does not trigger because the (potentially-outdated) files already existed
  - The files downloaded with this option will OVERWRITE the above listed .txts
  - This option can also rename `un-named` character folders in `0_XTRA\0-CVS-OUTPUT\Display\` and `0_XTRA\0-CVS-OUTPUT\SFX\`* 
    - This will only happen if the information for them available in `0-CHARACTER-ID-LIST.txt`
  - This option can also download the latest soundKits .ps1 file, placing it into `0_XTRA\1-MISC-STUFF\`
    - NOTE: This will require a confirmation from the user
    - If this is done, the script will also download the latest `CHANGELOG.md` file into `0_XTRA\1-MISC-STUFF\`
  - This option also downloads the latest .usmap file, placing it into `0_XTRA\1-MISC-STUFF\`

- Option 1 Sub-Option 3 now properly adds `_OLD#` appendage to existing folders that will overlap with a new output folder

- Renamed Option 202 to Option 1s Sub-Option 6
  - This functions the same as before
  - If a Paks folder path is not configured, the script will ask if you want to configure one
    - If you select `y` (yes), it will let you do one of two things (if auto-detection of the `Paks` folder doesnt work):
      1. Either you can paste the path address:
         - In Steam: right-click Marvel Rivals -> Manage -> Browse local files.
         - Copy the path from Explorer`s address bar, then paste it below.
    - OR
      2. If you leave the space blank and press Enter, a file explorer window will open:
         - In Steam: right-click Marvel Rivals -> Manage -> Browse local files.
         - Copy the path from Explorers address bar, then paste it into the popup File Explorers address bar
         - Or you can just navigate to your games install location in the popup file explorer
    - Your games `Paks` folder location will be saved to `0_XTRA\0-TXTs\0-CONFIG.txt`     
    - If you select `N` (No), it will output the paks/folders to the same directory that the .ps1 script itself is located  
  - When processing is finished, the script will ask the user if they want to open the output folder

- Added Sub-Option 7 to Option 1
  - This option is a cyclic/group processing version of Option 1s Sub-Option 6 (formerly SMTs Option 202)
  - Users will place wems in numbered folders inside  of `2-Put-CUSTOM-WEMs-Here`
    - For Example: `2-Put-CUSTOM-WEMs-Here\1\WEMFILES.wem`, `2-Put-CUSTOM-WEMs-Here\2\WEMFILES.wem`,
  - Then they will create 0-PAK-NAME-LIST-#.txt file(s) (if not already generated by the script) in `0_XTRA\0-TXTs\`
  - The `#` in this .txt file name will correspond to the # of the folder in `2-Put-CUSTOM-WEMs-Here`
  - So if I have a `2-Put-CUSTOM-WEMs-Here\1\` folder, then I will also have a 0-PAK-NAME-LIST-1.txt file
    - You can add another hyphen after the number to add notes to your file
    - For Example: `0-PAK-NAME-LIST-1-ForLowVolumeMods.txt`
  - Anyway, inside of this `0-PAK-NAME-LIST-#.txt` file will be a list of parameters that the user can edit
  - These parameters will determine how files/folders of pakd sound mods will be named
  - There is more details inside of the `0-PAK-NAME-LIST-#.txt` provided in the download, so just read that
  - Continuing, when selecting this sub-option in the script, users will be taken to a new menu
  - Here, the script will match numbered folders to numbered `0-PAK-NAME-LIST-#.txt` files
    - For Example: `2-Put-CUSTOM-WEMs-Here\1\` will be matched to `0-PAK-NAME-LIST-1.txt` (they both have `1`)
  - Press Enter again, and the script will process each numbered folder/.txt pair, one at a time
  - So the wems in folder 1 will be processed and pakd according to the parameters in the `0-PAK-NAME-LIST-1.txt` file
  - This is useful for people (aka ME) who create multiple variants of mods that use the same wem file IDs
  - Just as with Sub-Option 6, the script will ask the user about output location (script directory or Paks folder)
  - In either choice, the script will ask the user if they want to open the output folder

- Added Sub-Option 8 to Option 1
  - This option allows paking any .bnk files in the `3-Your-MODDED-BNK-Is-Here`
  - Users will also be prompted to move these pakd bnks into the `~mods-AUDIO` folder in their games Paks folder
  - If they choose not to, the paks will be left in `3-Your-MODDED-BNK-Is-Here\Packed-Bnks-Here`
  - In either choice, the script will ask the user if they want to open the output folder

- Changed Option 106 (Wem Isolation) to Option 102
  - Renamed `A-Put-Modded-Bnk-Here` to `A-Put-Modded-Files-Here`
  - Renamed `B-Put-Vanilla-Bnk-Here` to `B-Put-Vanilla-Bnks-Here`
  - Added `A-Put-Modded-Bnks-Here\For-MERGING-Put-PRIORITY-File-Here` (Ignored by Isolation Sub-Option)
  - Added `A-Put-Modded-Bnks-Here\For-MERGING-Put-SECONDARY-File-Here` (Ignored by Isolation Sub-Option)
  - Added `B-Put-Vanilla-Bnks-Here\For-MERGING-Put-VANILLA-BNKs-Here` (Ignored by Isolation Sub-Option)
  - Added `E-Your-Merged-Files-Are-Here`

- Added Sub-Option 1 (handles Wem ISOLATION, like before)
  - For this ISOLATION process:
    - Now allows .pak files as input, just like the MERGE option does
    - Simply place them directly in `A-Put-Modded-Bnks-Here`, just like with the .bnk files

- Added Sub-Option 2 (handles .bnk file MERGING) to Option 102  
  - For this MERGING process, users will:
    - Place a modded .bnk OR .pak file that they want to take PRIORITY in `For-MERGING-Put-PRIORITY-File-Here`
    - Place a modded .bnk (of the same name as the above .bnk) OR .pak file (containing the same .bnk as the above .pak) that they want to be SECONDARY in `For-MERGING-Put-SECONDARY-File-Here`
    - Place a vanilla .bnk (of the same name(s)) in `For-MERGING-Put-VANILLA-BNKs-Here`
      - The script will tell you exactly which vanilla .bnks will be needed for the operation
    - Press enter once the vanilla bnk(s) is placed
    - The script will output merged .bnk(s) into `E-Your-Merged-Files-Are-Here`
    - The script will ask the user if they want to pak the merged bnk(s)
    - If yes, the script will also ask the user if they want to open the output folder
    - The modded .wems from the PRIORITY/SECONDARY .bnk(s)/.pak(s) will be output into folders named after their characters in `C-Modded-Wems-Here`
      - These folders will have `Priority-` and `Secondary-` prefixed so you know they are from the Merge sub-option output

- Merged Option 103 (Test Wems) and Option 104 (Silent Wems) into Option 103 (Now handles both functions)
  - Test wems are now created with Sub-Option 1
  - Silent wems are now created with Sub-Option 2
  - Both Sub-Options now ask the user if they would like to move the output into the `2-Put-CUSTOM-WEMs-Here` folder
  - Renamed `x103-TEST-Wem-Stuff` to `x103-TEST-And-SILENT-Wem-Stuff`
  - Moved/Renamed `x104-SILENT-Wem-Stuff\A-Put-Wems-To-SILENCE-Here` to `x103-TEST-And-SILENT-Wem-Stuff\C-Put-Wems-To-SILENCE-Here`
  - Moved/Renamed `x104-SILENT-Wem-Stuff\B-Your-New-SILENCED-Wems-Are-Here` to `x103-TEST-And-SILENT-Wem-Stuff\D-Your-New-SILENCED-Wems-Are-Here`
  - Removed `x104-SILENT-Wem-Stuff`

- Changed Option 107 to Option 104
  - Renamed `x107-ASSIGN-Wem-Stuff` to `x104-ASSIGN-Wem-Stuff`
  - Now shows summaries of all changes/skips throughout the process

- Option 105 now offers to move output files into the `2-Put-CUSTOM-WEMs-Here` folder

For CVS (Now `SDKT` after SMT-CVS merge)

- NO LONGER EXISTS AS A SEPARATE SCRIPT

NOTE: This is NOT heavily tested! MEANT FOR BETA TESTING. 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-2 
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Adjusted Option U to place all optional download prompts at the very beginning of processed
- Adjusted Option S to auto-delete existing 0-CVS-XTRA folders upon process start

NOTE: This is NOT heavily tested! MEANT FOR BETA TESTING.

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-3
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Fixed a peculiar issue with certain .wavs not being able to get converted to .wem
- Changed all y/N output relocation prompts to MOVE files instead of copying them
- All Options that handle audio conversion now force 48KHz

NOTE: This is NOT heavily tested! MEANT FOR BETA TESTING.

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-4 (6-10-2026)
- (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Moved\Renamed `x100-XTRAs-Are-Here\x101-REPAKED-BNKS-Stuff` to `0_XTRA\0-TOOLS-ALL\0-PAKR`
- Added Option 101
- This is an integrated version of the `1-WORK-BNK-Updater` tool from `0_XTRA\1-MISC-STUFF\3-RANDOM-Tools\`
  - All of its relevant folders are now in `x100-XTRAs-Are-Here\x101-BNK-UPDATER`
    - To use this Option, first, freshly extracted .bnk file(s) will be placed into `0-PUT-ALL-NEW-BNKS-HERE` (Subfolders are supported)
    - Then the users' work .bnks will be placed into `1-PUT-ALL-WORK-BNKS-HERE` (Subfolders are supported)
    - Then the user will select Option 101, and press Enter to process
    - Once done, fresh copies of their work .bnk files, copied from `0-PUT-ALL-NEW-BNKS-HERE`, will be in `2-NEW-WORK-BNKS-ARE-HERE`
      
- Added a `d` Option that takes users to the Developer Options menu
- Moved DEV Option 201 from the main menu to the Developer Options menu
- Added Option 202
  - This option is for easily unpaking .pak files
  - Users will place their .pak file(s) in `x100-XTRAs-Are-Here\x202-UNPAKER\0-Place-Pak-Files-Here`
  - Then the user will select Option `d` from the main menu to be taken to the Developer Options menu
  - There, they will select DEV Option 202, and press Enter to process
  - Their extracted files will be in folders named after the .pak file `1-UnPaked-Files-Here`

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-5 (06-25-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Added Option 1 Sub-Option 9
  - This option allows the processing of Media wem files
  - To use this option, users place their VORBIS .wems into `2-Put-CUSTOM-WEMs-Here`
    - IMPORTANT: Your Media .wems MUST be Vorbis! Check [here](<https://discord.com/channels/1419106202511609958/1419106204512424000/1489047502182289429>) for instructions on how to do that, I haven't updated the Option 1 info page with the steps yet
  - Then they select the sub-option and it will sanitize copies of their wems and pak them
  - The .pak will be output into `5-Your-MEDIA-PAK-Is-Here`, with the option to move it to ~mods-AUDIO
    
- Added `variant` (`v`) processing to Option 0 and Option 100
  - This allows amplifying all input files multiple times at different levels
  - To use this option, users will select Option 0/100, then type `v` and hit enter
  - Next, they will type multiple amplification levels, separated by a comma
    - For Example: `0.6, 0.8, 1.0`
  - The script will then amplify all source files at each level
  - They will be output into a folder named `#.#-variant`

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.4 (6-26-2026)

For General

For SMT
- (Hopefully) Enabled SMT to work "in" paths that have spaces and special characters in them
  - The fix works by copying all relevant the SMT work files/folders to a temporary path (on the same drive) first
  - There, all processing is done, then the results are copied back to the main tool folder
  - The temp folder is deleted once all processing is done

For CVS

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-6 (06-26-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- (Hopefully) Enabled SDKT to work "in" paths that have spaces and special characters in them
  - The fix works by copying all relevant the SDKT work files/folders to a temporary path (on the same drive) first
  - There, all processing is done, then the results are copied back to the main tool folder
  - The temp folder is deleted once all processing is done

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-7 (06-29-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Added Vorbis .wem creation to Option 0 via integration with AudioKinetic WWise Launcher
 - By default, the script creates 'PCM' .wems
 - However, 'Vorbis' .wems are not only much smaller in file size, but can handle longer audio for mods too
 - To use this new feature, users must
  
 1. Go to https://www.audiokinetic.com/en/download/
 2. Log in/create an account
 3. Download the Audio Kinetic Launcher
 4. Open the AudioKineticLauncher .exe that you just downloaded
 5. Agree with the Terms, and let it install
 6. Once done, it will open the AudioKineticLauncher app
 7. On the left side bar, go to 'Wwise'
 8. At the bottom under 'INSTALL A NEW VERSION', click the 'Latest' box and change it to 'All'
 9. Next to this in the 'Major' box, select '2023.1'
 10. Next to this in the 'Version' box, select '2023.1.0'
 11. Click 'Install' (it's possible you may need to log in again, do that, then continue)
 12. Under 'Packages', only have 'Authoring' checked
 13. Under 'Platform', have 'Microsoft/Windows' checked
 14. Under 'Target Directory', pick a destination for the install

- NOTE: I HIGHLY RECOMMEND YOU CHOOSE A DESTINATION THAT WON'T BE MOVED/DELETED/RENAMED, etc

 15. Click 'Next'
 16. On the top right, click 'Select None'
 17. Click 'Install'
 18. When it's done and say 'Install Operation Completed Successfully', you can close this app

- NOW: Open SoundKit

 19. In the main menu, type '0' to go to Option 0
 20. At the Option 0 menu, type 's' and press Enter to begin setup for Vorbis .wems
 21. Follow the on-screen prompts to point the script to your WwiseConsole.exe
 22. Once finished, your output wems will now be Vorbis instead of PCM
 23. Set paths will be saved in `\0_DATA\0-TXTs\0-CONFIG.txt`

- Updated several Info Options and general menu UI

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-8 (07-02-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Removed the `Display` folder output from Option S
  - Now ALL sorted SFX, including all `display` files, will be in the `SFX` folder

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.4b (07-02-2026)

For General
- Updated `.usmap` file

For SMT

For CVS
- Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-9 (07-03-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Added `0-PAK-NAME-LIST` folder support to Option 1 Sub-Option 6 and 7 (teehee)
  - Now, if you have different groups of 0-PAK-NAME-LIST.txt files tailored for specific renamings, they can be placed into selectable folders
  - For example:
    - 0-TXTs\
      - 0-PAK-NAME-LIST-MyMods\
        - 0-PAK-NAME-LIST-MyMods.txt
        - 0-PAK-NAME-LIST-1-MyMods-LoVolume.txt
        - 0-PAK-NAME-LIST-2-MyMods-MidVolume.txt
        - 0-PAK-NAME-LIST-3-MyMods-HiVolume.txt
      - 0-PAK-NAME-LIST-YourMods\
        - 0-PAK-NAME-LIST-YourMods.txt
        - 0-PAK-NAME-LIST-1-YourMods-LoVolume.txt
        - 0-PAK-NAME-LIST-2-YourMods-MidVolume.txt
        - 0-PAK-NAME-LIST-3-YourMods-HiVolume.txt
  - Each folder will show up in a numbered list when choosing Option 1 Sub-Option 6 and 7 (teehee)
  - Users can select the number of the folder whos .txts they want to use
    - (For Sub-Option 6, the script will only use the non-numbered txt, of course)
  - Or if users want to use the default .txts, they can just press Enter instead of choosing a number
          
- Added a `q` to `cancel` input to Option 1 Sub-Option 7
- Adjusted all Option 1 Sub-Options that do NOT use group folders to ignore any folders whos names are JUST a number in `2-Put-CUSTOM-WEMs-Here`
  - So folders like `2-Put-CUSTOM-WEMs-Here\1\`, `2-Put-CUSTOM-WEMs-Here\2\`, & `2-Put-CUSTOM-WEMs-Here\3\` are ignored
  - This is to prevent `Duplicate wem ID` errors from occurring when we don't intend for that to happen

- Added `Media` subfolder REQUIREMENT for processing Media .wems with Option 1 Sub-Option 9
  - Users will now HAVE to place Media .wems into a `Media` folder inside of `2-Put-CUSTOM-WEMs-Here` to create Media mods
  - These folders can have custom names by adding a hyphen to the folder name and typing your custom text after that hyphen
    - For example: `Media-MyMusicMods` or `Media-Season8MusicMod`
  - .pak files will now be named after the `Media` folder that the modded .wems were in
    - For example: `Media-MyMusicMods_9999999_P.pak`
  - You can have multiple `Media` folders present to create multiple Media mods at once
 
- Adjusted some Option menu UI

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-10 (07-08-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- DRASTICALLY increased the speed of Option S processing. Now it should complete in 1/3rd of the time
- Upgraded Option S to automatically clear the `SUBS-NEW` folder on start, then populate it with a freshly made `en` folder
  - This will automatically provide the latest filenames/subtitles for use with the wem ID-updating options 
- Upgraded DEV Option 202 to support .pak files inside of subfolders within `0-Place-Pak-Files-Here`
- Upgraded Option 102 to automatically retrieve required vanilla .bnk(s) from `x100-XTRAs-Are-Here\x101-BNK-UPDATER\0-PUT-ALL-NEW-BNKS-HERE`
  - For voice .bnk(s), it only checks the `English(US)` folder
  - If they can't be found, the script will let you know that you need to place them manually
- Added prompt in Option 102 to move vanilla .bnk(s)/output modded .wems used in the current operation over to `1-Put-ORIGINAL-BNKs-Here` and `2-Put-CUSTOM-WEMs-Here`

NOTE: This is NOT heavily tested! 

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.4c (07-9-2026)

For General

For CVS
- Updated Character ID List (7-09-2026)

NOTE: This is NOT heavily tested!  

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-10b (07-09-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Fixed Option 1 Sub-Option 9 overwriting output paks when multiple wems were in a single `Media` folder
- Changed Option 1 Sub-Option 8 and 9 to remember `send to ~mods-AUDIO` choice. Script no longer asks you every operation if you want to move your .pak files to that folder

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-11 (07-10-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Swapped around Option 1 Sub-Option 4 and Option 1 Sub-Option 5
- Fixed Wem ID Updating for Option 1 Sub-Option 4 and Option 1 Sub-Option 5
- Updated files now also retain custom suffixes
- Also added support for updating files in `0-Put-CUSTOM-AUDIO-Here`
- Additionally, file extensions are now ignored, allowing updating decimals for .wav, .mp3, .flac, whatever
- Upgraded this newly swapped Sub-Option 5 to create modded .pak files instead of stopping at only a modded .bnk
- Cleaned up some backend stuff
- Added Season 9 subtitles to SUBS-NEW and season 8.5 subtitles to SUBS-OLD

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.5 (07-10-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General
- Updated .usmap file

For SMT
- Fixed Wem ID Updating for Option 1 Sub-Option 4 and Option 1 Sub-Option 5
- Updated files now also retain custom suffixes
- Also added support for updating files in `0-Put-CUSTOM-AUDIO-Here` to Sub-Option 5
- Additionally, file extensions are now ignored, allowing updating decimals for .wav, .mp3, .flac, whatever

For CVS
- Added Season 9 subtitles to SUBS-NEW and season 8.5 subtitles to SUBS-OLD
- Removed `.ALL-LANGS-FOR-SUBS-NEW-*` and `.ALL-LANGS-FOR-SUBS-OLD-*` folders
- Updated `CHARACTER-ID-LIST.txt` file

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-12 (07-11-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Updated Option 1 Sub-Option 4 & 5 to prompt users if they want to rename their files to the default filename
  - If they select `y` (yes), the script will rename their wems to whatever wem ID filename match is found in the `SUBS-NEW` txts
  - If they select `n` (no), then the custom name, if present, will remain as-is (the wem ID will still be updated, if necessary)
  
- Updated Option S and Option U to automatically update the `0-CHARACTER-ID-LIST.txt` file with new characters/costumes
  - This requires the latest `Game.json` file to be in `\0_XTRA\0-CVS-INPUT\Localization\Game\en`
  
- Updated Option 1 Sub-Option 2 and 3 + Option 102 Sub-Options 1 and 2 to create .wav file versions of the extracted bnk folders
  - These folders will have the same names as the originals, just with `-WAVs` appended
  - The Option 102 Sub-Options `-WAV` folders will not move if you select `y` on any transfer prompts
  - Thats because, obviously, .wav files cant be injected into .bnks/.paks

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-13 (07-11-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Updated Option 0 to correctly apply WwiseConsole.exe setup immediately
  - The script was saving the .exe path but not applying it, requiring a script relaunch to actually start making Vorbis .wems
  - This should be fixed now
- Updated Option 1 Sub-Option 4 to skip moving files with invalid names
  - Made this for me cause I drag my whole project folders in `0-Put-CUSTOM-AUDIO-Here` when I update Wem IDs
  - Should be harmless to everyone else since any bnk/pak-making Options still catch these invalid files

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-14 (07-11-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For General

For SDKT
- Updated Option 1 Sub-Option 4 & 5 to correctly update characters who have alternative voice files
  - Dr.Strange uses different wem IDs for his default voice and his Madness costume voice
  - I believe Wanda also has this sort of deal
  - Shoulds be futureproofed for any other characters that will recieve alternate voice files
- Updated Option 1 Sub-Option 4 & 5 to choose default costume filenames if an alt costume shares a newer wem ID with it
  - Not really important, made this for myself really

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.5b (07-11-2026)

For General

For SMT
- Updated Option 1 Sub-Option 4 & 5 to correctly update characters who have alternative voice files
  - Dr.Strange uses different wem IDs for his default voice and his Madness costume voice
  - I believe Wanda also has this sort of deal
  - Shoulds be futureproofed for any other characters that will recieve alternate voice files

For CVS

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-15 (07-13-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Renamed `x100-XTRAs-Are-Here` to `x100-XTRA-OPTIONS`
- Renamed `x100-AMPED-AUDIO-Stuff` to `x100-AMPED-AUDIO`
- Renamed `x102-ISOLATE-And-MERGE-Wem-Stuff` to `x102-ISOLATE-MERGE`
- Renamed `x103-TEST-And-SILENT-Wem-Stuff` to `x103-TEST-SILENT`
- Renamed `x104-ASSIGN-Wem-Stuff` to `x104-ASSIGNER`
- Renamed `x105-REPLACED-Wem-Stuff` to `x105-REPLACER`
- Added auto-download for the `0-CHARACTER-ID-LIST.txt` file (even if one already exists) to script startup
- With that, added CVS-OUTPUT auto-organization to script startup
- Added `q` (quit) as an input selection on more Options
- Changed Option 101 Sub-Option 1 to use input .pak file name for associated output .wem folders
  - Character costume/.bnk information will be inside of a `Output_Information.txt` file placed within this output folder
  - This only affects input .pak files. Input .bnks will keep the same output folder naming as they already have
  - If an input .pak contains multiple .bnk files, the output .wems will be placed into subfolders named after these .bnks within the pak-named output folder
    - Example 1a: `\x100-XTRA-OPTIONS\x102-ISOLATE-MERGE\C-Modded-Wems-Here\MyMod_99999999_P\bnk_sfx_1031001\627292950-sfx_1031001_q_music_lvup_play.wem`
    - Example 1b: `\x100-XTRA-OPTIONS\x102-ISOLATE-MERGE\C-Modded-Wems-Here\MyMod_99999999_P\bnk_vo_1031001\2430858-vo_10310096_occupied_celebrate_02_play.wem`
  - Made this because I was updating a lot of audio mods, and want to make it easier to determine which isolated .wems belonged to which extracted .pak file
- Fixed Option 1 Sub-Option 5-8 making separate .pak files for `0-PAK-NAME-LIST.txt` entries that shared an assigned output .pak name
  - These .bnks are now merged into one .pak file
  - NOTE: Highly recommend you do NOT merge multiple .bnks into a single .pak though, to keep customizability open to mod users

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-16 (07-14-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Renamed `0_XTRA` to `0_DATA`
- Renamed/Moved `0-Put-CUSTOM-AUDIO-Here` to `A-INPUT\0-Put-CUSTOM-AUDIO-Here`
- Renamed/Moved `1-Put-ORIGINAL-BNKs-Here` to `A-INPUT\1-Put-ORIGINAL-BNKs-Here`
- Renamed/Moved `2-Put-CUSTOM-WEMs-Here` to `A-INPUT\2-Put-CUSTOM-WEMs-Here`
- Renamed/Moved `3-Your-MODDED-BNK-Is-Here` to `B-OUTPUT\3-Your-MODDED-BNK-Is-Here`
- Renamed/Moved `4-Your-EXTRACTED-BNKs-Are-Here` to `B-OUTPUT\4-Your-EXTRACTED-BNKs-Are-Here`
- Renamed/Moved `5-Your-MEDIA-PAK-Is-Here` to `B-OUTPUT\5-Your-MEDIA-PAK-Is-Here`
- Renamed `x100-XTRA-OPTIONS` to `X-TRA-OPTIONS`
- Renamed `x200-ERROR-FILEs-Are-Here` to `C-ERROR`
- Renamed `x202-DUPE-ID-Wems-Here` to `x200-DUPE-ID-Wems-Here`
- Renamed `x203-INVALID-NAME-Wems-Here` to `x201-INVALID-NAME-Wems-Here`
- Renamed `x204-Wems-With-NO-BNK-MATCH-Here` to `x202-Wems-With-NO-BNK-MATCH-Here`

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-17 (07-20-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Renamed/Moved `x200-DUPE-ID-Wems-Here` to `x300-DUPE-ID-Wems-Here`
- Renamed/Moved `x201-INVALID-NAME-Wems-Here` to `x301-INVALID-NAME-Wems-Here`
- Renamed/Moved `x202-Wems-With-NO-BNK-MATCH-Here` to `x302-Wems-With-NO-BNK-MATCH-Here`
- Changed Option 103 Sub-Option 1 and 2 to move files instead of copying them if move prompt agreed to

- Added (EXPERIMENTAL) DEV Option 200 for quickly updating .pak files
  - To use DEV Option 200, users will:
    - Place old .pak file(s) in `\X-TRA-OPTIONS\x200-PAK-UPDATER\A-Put-Old-Paks-Here`
    - Ensure `0_DATA\0-TXTs\SUBS-OLD` and `0_DATA\0-TXTs\SUBS-NEW` have their respective .txt files
    - Ensure `\X-TRA-OPTIONS\x101-BNK-UPDATER\0-PUT-ALL-NEW-BNKS-HERE` contains the latest vanilla .bnk files
    - OR Ensure `\X-TRA-OPTIONS\x200-PAK-UPDATER\B-Put-Vanilla-BNKs-Here` contains the latest vanilla .bnk files you need
    - Choose Option d to go to the DEVELOPER Options menu
    - Choose Option 200, press Enter to begin processing
    - Updated .Pak files will be output to `\X-TRA-OPTIONS\x200-PAK-UPDATER\C-Your-UPDATED-PAKs-Are-Here`
      - Users will have the option to move these .paks to `Paks\~mods-AUDIO-UPDATED` (if no `Paks` folder is setup up, users can set one up at this step)
    - Any .wems that cannot be injected into a vanilla .bnk for this updating process will be sent to `C-ERROR\x303-PAK-UPDATER-INJECTION-ERRORS\<PakBaseName>\` for user review

- Updated Option C to clear these folders too
  - E-Your-Merged-Files-Are-Here
  - x202-UNPAKER (and it's subfolders)
  - x200-PAK-UPDATER (and it's subfolders)
  - 6-Your-UPDATED-PAKS-Are-Here
  - 4-Your-EXTRACTED-BNKs-Are-Here
  - 5-Your-MEDIA-PAK-Is-Here
  - A-Put-Audio-Files-To-ASSIGN-Here
  - A-Matched-WEMS-Here
  - B-Matched-JSONS-Here

- Renamed Option 201 to Option 299
- Added (EXPERIMENTAL) DEV Option 201 for finding Media .wems easier
  - To use Option 201 Sub-Option 1:
    - Input a character ID (4 digits) or a costume ID (7 digits)
    - The script will search inside of every .json file in `0_DATA\0-CVS-INPUT\Marvel\` or `0_DATA\0-CVS-INPUT\Wwise\` whose name contains a match for the input number
    - If the matched .json(s) have a valid `MediaId` entry, the script will copy those .wem(s) into `\X-TRA-OPTIONS\x201-FINDER\A-Matched-WEMS-Here\<SearchedCharaID>\`
      - EXAMPLE: If you search `1029`, all matched .wems will be copied into `\X-TRA-OPTIONS\x201-FINDER\A-Matched-WEMS-Here\1029\`
  - To use Option 201 Sub-Option 2:
    - Input a wem ID number
    - The script will search for every .json file in `0_DATA\0-CVS-INPUT\Marvel\` or `0_DATA\0-CVS-INPUT\Wwise\` whose `MediaId` entry(s) contains a match for the input number
    - If a .json(s) have a matching `MediaId` entry, the script will copy those .json(s) into `\X-TRA-OPTIONS\x201-FINDER\B-Matched-JSONS-Here\<SearchedWemID>\`
      - EXAMPLE: If you search `144105724`, all .jsons containing that ID in a `MediaId` entry will be copied into `\X-TRA-OPTIONS\x201-FINDER\B-Matched-JSONS-Here\144105724\`

- Added a prompt to all Options that produce .wav versions of output .wems
  
NOTE: This is NOT heavily tested! DEFINITELY not this time, Im tired af uploading this
NOTE 2: Included an older version of the script that does not include the Option 203 or .wav prompt features (beta-16b). Leaving that here in case I need to go back to it, you can ignore this and delete the included `.IGNORE` folder

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-18 (07-24-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Removed auto-download for the `0-CHARACTER-ID-LIST.txt` file (even if one already exists) to script startup
  - This is to avoid any download limits in the future. Just use Option U (or Option S, but thats a much longer process) to get the latest version
- Removed 0-SUBS.zip and 1-MISC-STUFF.zip downloads from script
- Added auto-generation of these folders to script startup:

  - `\0_DATA\1-MISC-STUFF\`
  - `\0_DATA\1-MISC-STUFF\2-EXAMPLE-Mod-Pak-Folder\Marvel\Content\WwiseAudio\Chinese(CN)\`
  - `\0_DATA\1-MISC-STUFF\2-EXAMPLE-Mod-Pak-Folder\Marvel\Content\WwiseAudio\English(US)\`
  - `\0_DATA\1-MISC-STUFF\2-EXAMPLE-Mod-Pak-Folder\Marvel\Content\WwiseAudio\Japanese(JP)\`
  - `\0_DATA\1-MISC-STUFF\2-EXAMPLE-Mod-Pak-Folder\Marvel\Content\WwiseAudio\Media\`

- All previous downloads that landed in the old unzipped `1-MISC-STUFF` land in the new script-generation `1-MISC-STUFF`
- Added auto-download of `FModel_AES_Key.txt` into `\0_DATA\1-MISC-STUFF\`
- Added `Encrypt.json` support to the auto-0-CHARACTER-ID-LIST.txt-updater
  - Just place the `Encrypt.json` (which can be found/extracted at `Marvel/Content/Localization/Encrypt/en/`) into `\0_DATA\0-CVS-INPUT\Localization`, just like the Game.json file
  - This `Encrypt.json` file, whenever it actually exists (pretty sure it only gets add when certain updates go live for the game) may contain character costumes/IDs that the Game.json does not
  - Like in todays case, only `Encrypt.json` contains the data for Luna Snows "Carmine Cassette" costume
  - Anyways, after placing the file and reopening the script
- Fixed Option 1 Sub-Option 7 required a non-numbered `0-PAK-NAME-LIST` file to be inside of a `0-PAK-NAME-LIST` folder in order to function

- Added Developer Option 204 (mainly for myself teehee)
- This option lets you organize wem files within the `1`, `2`, and `3` inside `\A-INPUT\2-Put-CUSTOM-WEMs-Here`
  - To use this option, users will create `1`, `2`, and `3` folders inside `\A-INPUT\2-Put-CUSTOM-WEMs-Here`
    - (Typically, in my work pipeline, I use Option 0s `v` mode to create 3 volume level variants of my wems)
    - (This generates 3 folders in `\2-Put-CUSTOM-WEMs-Here` which I then just rename to `1`, `2`, and `3`
  - They will place their wems in those folders (if they werent there already from Option 0)
  - They will then go into `\0_DATA\0-TXTs\0-WEM-FOLDER-NAME-LIST\` (or `-` and extra words can be appended to that last folder, i.e. `0-WEM-FOLDER-NAME-LIST-CoolMods`
  - In this folder, they will open the `0-WEM-FOLDER-NAME-LIST.txt` (or `0-WEM-FOLDER-NAME-LIST-*.txt`) file
  - In there, they will see a layout similar to that found in the `0-PAK-NAME-LIST` file, with example lines. Here is one example:
 
1:vo_1011:My_Hulk_Mod

  - Like the `0-PAK-NAME-LIST` file, this layout defines what is organized and how it is organized but sections separated by a colon
  - Section 1 represents which of the `1`, `2`, and `3` folders the script should look inside.
    - In the example line, the script will look in the `1` folder
  - Section 2 is the character wem file identifier. Every default-named (non-breath voice) wem file has `vo_########` in its filename
    - This section will group and organize wems based on if their filename matches this exact layout
    - So if `vo_1011` is in this section, then a wem named `4243424-vo_10114356_jump_play.wem` will be matched and group because it has `vo_1011` in its name
  - Section 3 represents the name of the folder that your organized .wems will be output into
    - In the example line, the script will placed your wems into a folder named `My_Hulk_Mod`
      
- That is all three REQUIRED sections needed in this `0-WEM-FOLDER-NAME-LIST.txt` for Option 204 to function
- However, you can further organize your wems by adding a 4th section. Look at this example line:

2:vo_1041:1041---Winter-Spanish:Hola_Bucky_Mod

  - Section 1 and 2 function the same as before.
  - However, Section 3 and Section 4 are now both folder functions, similar to how things work for the `0-PAK-NAME-LIST` file (except the 4th section is another folder here)
  - So: The script will look in the `2` folder for wems with `vo_1041` in their name
  - Then: It will create a folder named `1041---Winter-Spanish`
  - THEN: It will create a folder inside of `1041---Winter-Spanish` named `Hola_Bucky_Mod`
  - THEN: It will move the wem files into the `Hola_Bucky_Mod` folder
  - Simple right? This added section is merely for further folder organization
  - YOU CAN STICK TO THE 3-SECTION LAYOUT IF YOU DO NOT NEED THIS FOURTH SECTION

- If you want to precisely organize "double"/"multi" characters (aka people who have multiple forms that share the same 4-digit ID like Loki/Lady Loki, Cloak/Dagger, Bruce/Hulk/MonsterHulk), you can use 5-digits in Section 2 instead of 4
- Look at this example line:

3:vo_10251:CnD-SuperMod:ThisIsMyCloak_Mod_Obviously
3:vo_10250:CnD-SuperMod:ThisIsMyDagger_Mod_OfCourse

  - Here, we can see section 2 has 5 digits (10251 and 10250) instead of the usual 4
  - So this will place any wems matching those FIVE digits in their own Section 4 folder
  - They both will be inside of the same section 3 folder because both section 3s are `CnD-SuperMod`. You can change that if you want to
  - Simple, right? If not, TOO BAD!!!! I made this for my own use, thats why its a `Developer Option` bahahaha

- All output folders will be placed into `\B-OUTPUT\7-Your-ORGANIZED-Wems-Are-Here`
- So in that last example, `CnD-SuperMod` would be placed into `7-Your-ORGANIZED-Wems-Are-Here`
- This option also supports .wem filenames with `sfx_<digits>` and `display_<digits>` structures

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.5e (07-30-2026)

For General

For SMT

For CVS
- Decreased processing time for Option 100 (and, by proxy, all options that organize wems)
  
NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.6 (07-30-2026)

For General

For SMT

For CVS
- Decreased processing time for all wem-organizing options
- Adjusted all wem-organizing options to move (instead of copy) sfx wems from the source folder to the output folder during processing (saves a lot of storage space)
  
NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-19 (07-30-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Decreased processing time for all wem-organizing options
- Adjusted all wem-organizing options to move (instead of copy) sfx wems from the source folder to the output folder during processing (saves a lot of storage space)

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-20 (08-07-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Fixed `0-CHARACTER-ID-LIST.txt` auto-additions placing playable character costume IDs in the NPC section

NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-21 (08-09-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Adjusted the script to work in folder paths that include spaces, brackets, and some other special characters
- IT IS STILL RECOMMENDED TO AVOID PATHS WITH ANY OF THESE ELEMENTS IN THEM

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-21b (08-09-2026)
### (THIS VERSION IS MEANT FOR BUG TESTING. REPORT ANY ISSUES TO @BruhLookAtThis on Discord/ @BruhiookAtThis on Twitter)

For SDKT
- Fixed Option 0 not working properly

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.6b (08-09-2026)

For General

For SMT
- Adjusted the script to work in folder paths that include spaces, brackets, and some other special characters
- IT IS STILL RECOMMENDED TO AVOID PATHS WITH ANY OF THESE ELEMENTS IN THEM

For CVS
- Adjusted the script to work in folder paths that include spaces, brackets, and some other special characters
- IT IS STILL RECOMMENDED TO AVOID PATHS WITH ANY OF THESE ELEMENTS IN THEM
  
NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-22 (08-24-2026)
### 

For General

For SDKT
- Added `0-FFMPEG` in `0-TOOLS-ALL`
  - Moved `ffmpeg.exe` and `ffprobe.exe` into this new folder
- Renamed `0-CVS-INPUT` to `0-DATA-INPUT`
- Renamed `0-CVS-OUTPUT` to `0-DATA-OUTPUT`
- Renamed `0-CVS-XTRA` to `0-DATA-XTRA`
- Renamed `1-Put-ORIGINAL-BNKs-Here` to `1-Put-BNKs-And-PAKs-Here`
- Changed Dev Option 202 to Option 1 Sub-Option 10
  - `.pak` Extractions are output into `4-Your-EXTRACTED-BNKs-Are-Here` within a subfolder named after the `.pak` that was used
- Added `.pak` support to Option 1 Sub-Option 2 and Sub-Option 3
  - Users can now place `.pak` files directly into `1-Put-BNKs-And-PAKs-Here` and have the `.bnk`(s), and subsequently the `.wem`s, extracted from them
  - `.pak` Extractions are output into `4-Your-EXTRACTED-BNKs-Are-Here` within a subfolder named after the `.pak` that was used
  - Inside of that folder will be another subfolder using the typical extracted-bnk namescheme `(<CharaName>-<CostumeName>-<BnkFile>)`
- Removed `x202-UNPAKER`, `0-Place-Pak-Files-Here`, and `1-UnPaked-Files-Here`

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.7 

For General

For SMT
- Adjusted UI elements
  
For CVS
- Adjusted all Options of the script to automatically download `0-CHARACTER-ID-LIST.txt`, delete the users existing `CHARACTER-ID-LIST.txt` (if download successful), then rename the downlaoded `0-CHARACTER-ID-LIST.txt` to `CHARACTER-ID-LIST.txt`
  - `0-CHARACTER-ID-LIST.txt` is pulled from here: https://github.com/BruhLookAtThis/soundKit_MR/blob/main/0-CHARACTER-ID-LIST.txt
- Adjusted backend wem sorting logic of Options 1, 100, 200 (DEV), and 201 (DEV)
- "Fixed" Options 1, 100, 200 (DEV), and 201 (DEV) giving you a warning about a missing `Media` folder even if you had one within a subfolder in `1-Put-MEDIA-LOCAL-WWISE-Here`
  - I instruct users to manually place the `Media` folder at the root of `1-Put-MEDIA-LOCAL-WWISE-Here`, but I havent done this in a millenia since I removed that requirement for the `beta soundKit` versions, so I am porting that change to these older soundKit versions
- Adjusted UI elements
- Updated `CHARACTER-ID-LIST.txt` list
- Updated `.usmap` file
- Updated `SUBS-NEW` and `SUBS-OLD` folders
  
NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.7b (08-27-2026)

For General

For SMT
- Adjusted UI elements
  
For CVS
- Drastically increased the processing speed of Option 1, 100, 200, and 201
  - Should be 2-2.5x faster now
  
NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.9.9-beta-22b (08-30-2026)
### 

### For General
- Adjusted `z2_DoubleClickMe_SDKT_MT.bat` to work more reliably
  
### For SDKT
- Added `CHANGELOG.md` to auto-download on startup list and Option U (which force-overwrites any existing versions)
  - `CHANGELOG.md` is pulled from here: https://github.com/BruhLookAtThis/soundKit_MR/blob/main/CHANGELOG.md

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
UPDATE 2.2.7c (09-11-2026)

For General

For SMT
- Adjusted `z2_DoubleClickMe_SMT_MR.bat` to work more reliably
  
For CVS
- Adjusted `z2_DoubleClick_CVS_MR.bat` to work more reliably
- Updated `CHARACTER-ID-LIST.txt` list
  
NOTE: This is NOT heavily tested!

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-23 (09-15-2026)

### For General

### For SDKT
- Added new backend for Vorbis `.wem` creation
  - Users no longer need to download the AudioKinetic or other related files
  - Now the script creates Vorbis `.wems`, so long as wav2wem.exe remains in `\0_DATA\0-TOOLS-ALL\0-WAV2WEM\`
- Added `wav2wem.exe` to script startup auto-download and Option U download
  - `wav2wem.exe` is pulled from here: https://github.com/BruhLookAtThis/soundKit_MR/blob/main/wav2wem.exe
- Removed WwiseConsole setup and all related code

- Updated DEV Option 200 to ignore trying to process non-pak files in input folder
  - Also copies input items directly to the output folder upon successful processing, including non-audio files
  - I mainly just added this for myself so I can throw my update download files into the script, have things update, and zip them right back up, no hassle
- Added output folder naming to Option 0/100 `variable` mode
  - Before, users would type decimals separated by commas, and the output folders would be `#.#-variant`
  - Now, users can add a number in parenthesis after the decimal to have the files at that amp level output into a folder named after the parenthesid number
  - For example:
    - Inputting `1.0, 0.8` would output `1.0` files into a `1.0-variant` folder & `0.8` files into a `0.8-variant` folder
    - Now, inputting `1.0 (1), 0.8 (2)` would output `1.0` files into a `1` folder & `0.8` files into a `2` folder
  - This adjustment was made to easily streamline the next modding step, which would be creating output `.pak` variants
 
- Updated `SUBS-NEW` files, moved Season 9.5 `.txt`s into `SUBS-OLD`

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-24 (09-15-2026)

### For General

### For SDKT
- (Theoretically) increased the processing speed of wem ID-updating options
- Adjusted wem ID-updating Options to output a `0-WEMS-THAT-NEED-REVIEW.txt` in the same direcotry of that the script is located
  - This file will contain wems that could not be reliably updated, and will need manual intervention
- Updated `PAK-NAME-LIST` functionality to automatically append `_99999999_P` to output `.pak` files if its missing in the `PAK-NAME-LIST` listing
  - Script also rewrites `_<9s>_P` appendages on `.pak`s made from listings that do not have at least 8 `9`s
    - So the listing `bnk_vo_1031001:MyMod_999_P` gets its `.pak` named to `MyMod_99999999_P.pak` instead of `MyMod_999_P.pak`
- Updated `PAK-NAME-LIST` functionality to accept pure wem IDs as the first parameter, for use with `Media` mods
  - Users can now have `Media` mods auto-renamed/organized based off `PAK-NAME-LIST` entries. For example:
    - If users have `3243243.wem` inside of `\A-INPUT\2-Put-CUSTOM-WEMs-Here\Media\`, and `3243243:MyMediaMod` in their `PAK-NAME-LIST` file, then the script will output `MyMediaMod_99999999_P.pak`
  - If there is not `PAK-NAME-LIST` listing, then the script will name the `.pak` file normally (directly matching the `.wem`s parent folder within `2-Put-CUSTOM-WEMs-Here`)
- Updated Option 1 Sub-Option 9 to be able to find eligible `Media` folders within subfolders placed in `\A-INPUT\2-Put-CUSTOM-WEMs-Here\`
  - For example: In `2-Put-CUSTOM-WEMs-Here\My_Magik_MusicMod\Media-LobbyMusic\144105724-Aespa-Illusion.wem`, `Media-LobbyMusic` will now be detected and processed
- The output `.pak` will be named after that `Media` folders uppermost parent folder within `2-Put-CUSTOM-WEMs-Here`, unless the `.wem`s contained within it are already designated a specific output name in a `PAK-NAME-LIST` file
  - So for that earlier example of `My_Magik_MusicMod\Media-LobbyMusic\144105724-Aespa-Illusion.wem`, the output `.pak` would be named `My_Magik_MusicMod_99999999_P`
  - In case the parent folder contains TWO `Media` folders, then the Media folders names will be appended to the .pak name
    - For example, you may have `My_Magik_MusicMod\Media-LobbyMusic\144105724-Aespa-Illusion.wem` AND `My_Magik_MusicMod\Media-EmoteMusic\34536546-RV-Automatic.wem`
    - The output `.pak`s will be `My_Magik_MusicMod_Media-LobbyMusic_99999999_P` and `My_Magik_MusicMod_Media-EmoteMusic_99999999_P`


NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-24b (09-17-2026)

### For General

### For SDKT
- Fixed `CHARACTER-ID-LIST.txt` list auto-population misplacing playable character IDs

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-24c (09-19-2026)

### For General

### For SDKT
- Fixed rare issue with `Vorbis` `.wem` creation that created incompatible `.wems`
  - Modding the `President Ozzy` Venom MVP file did not work with `Vorbis` `.wems` (though the fallback `PCM` `.wem` did work)
- Merged Option 1 Sub-Option 9 into Sub-Options 6/7 (teehee)
- Adjusted Option 1 Sub-Options 6/7 to skip attempting to process `.wem`s within `Media` subfolders into `.bnk`s
- Renamed Option 1 Sub-Option 10 to Sub-Option 9
- Adjusted some UI elements

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.2.8 (09-22-2026)

## This is intended to be the FINAL update for this version of SoundKit, as XzoundWave takes over as the new standard audio modding tool

### For General
- Updated .usmap file
- Removed `z---UPDATER.bat` file

### For SMT
- Updated UI to notify users about XzoundWave
- Added new backend for Vorbis `.wem` creation
  - Users no longer need to download the AudioKinetic or other related files
  - Now the script creates Vorbis `.wems`, so long as wav2wem.exe remains in `\0_XTRA\0-TOOLS\0-WAV2WEM\`
- Added `wav2wem.exe` to script startup auto-download and Option U download
  - `wav2wem.exe` is pulled from here: https://github.com/BruhLookAtThis/soundKit_MR/blob/main/wav2wem.exe

### For CVS
- Updated UI to notify users about XzoundWave
- Updated `CHARACTER-ID-LIST.txt` list
- Updated `SUBS-NEW` and `SUBS-OLD` folders

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\3_XTRA\.OLD-STUFF\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-24d (10-9-2026)

### For General

### For SDKT
- Upgraded DEV Option 204 to allow more specific file organization
  - Script can now match more specific strings for the second param in `0-WEM-FOLDER-NAME-LIST*.txt` entries
  - For example:
    - Before, only `vo_`, `sfx_`, or `display_` matches would work
    - Now, `vo_10470_breath_` or `892378234` (for wems that do not have a given label) can be matched and organized
    - So `2:vo_10470_breath_:Jeff-Stuff:Jeff-Kinda-Foul-Mod-Wems` can organize files with `vo_10470_breath_` in their names
    - The longer the string, the higher priority its matching takes
    - So `vo_10470_breath_` files will be matched and organized before `vo_10470_` files
- Additionally, upgraded DEV Option 204 to allow deletion of specific matched files
  - This is done by entering `[DELETE]` as the 3rd param in a `0-WEM-FOLDER-NAME-LIST*.txt` entry
    - For Example: `3:vo_10470_breath_:[DELETE]` will delete any file with `vo_10470_breath_` in its filename that is within the `3` folder instead of organizing it

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-24e (10-14-2026)

### For General

### For SDKT
- Added `z` shortcut for `variable` mode in Option 0
  - When selecting `variable` mode, instead of manually inputting all your values, you can type `z` to use a preset set
  - By default, this is set to `1.0 (3), 0.8 (2), 0.6 (1)` (the values I use for my released mods)
  - If you want to edit this preset yourself, find this line in the script and edit it:
    - `$variantShortcutZ = "1.0 (3), 0.8 (2), 0.6 (1)"`

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-25 (11-13-2026)

### For General

### For SDKT
- Added `.pak` obfuscation as a Y/N prompt after pak'ing options
  - NOTE: Use with caution. Rivals is paying more attention to obfuscated mods than ever now
  - NOTE 2: Because of this, the script defaults to a `N` answer if you just press `Enter` for the prompt
- Added DEV Option 205 (Mainly for myself, of course)
  - This is for trimming silence from the beginnings and ends of supported audio files (excluding .wem for now)
  - Additionally, output file volume levels are normalized
    - All related params are directly editable under the `EDITABLE SETTINGS: DEV Option 205` section within the script 
  - Place your files here `\X-TRA-OPTIONS\x205-TRIMMER\0-Place-Untrimmed-Files-Here`
  - Run Option d then Option 205
  - Trimmed audio clips will be output to `\X-TRA-OPTIONS\x205-TRIMMER\1-Trimmed-Files-Here`

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-26 (12-4-2026)

### For General

### For SDKT
- Integrated my Subtitle tool into SoundKit
  - Too lazy to flesh this out LOL I know how it works, so thats all that matters
  - Info might be able to help you if you dont know shit tho
- For Option 300, `.txt`s are copied from `0_DATA\0-TXTs\SUBS-NEW\en` (if available) and placed into `\X-TRA-OPTIONS\x300-JSON-MAKER\0-1-Place-Vanilla-Full-CVS-TXT-Here`, overwriting anything residing in there
- Upon script start/when an Option needs it/during Option U (if the files are missing), the script will now:
    - Auto-download `retoc.exe`
      - `retoc.exe` is pulled from here: https://github.com/trumank/retoc/releases/download/v0.1.5/retoc_cli-x86_64-pc-windows-msvc.zip
    - Auto-download `rivals-st-editor.exe` (and its `tools` folder)
      - `rivals-st-editor.exe` is pulled from here: https://github.com/0xSaturno/rivals-st-editor/releases/download/v1.2.0/rivals-st-editor-1.2.0-x86_64-pc-windows-msvc.zip
- Added ability to enter any Option # from the main menu, including DEV options
- Added y/N prompt to Option 205
  - This will allow users to move the files/folders from `1-Trimmed-Files-Here` into `A-INPUT\0-Put-CUSTOM-AUDIO-Here`

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE 2.9.9-beta-27 (1-?-2027) (NOT RELEASED YET, `BUG TESTING`)

### For General

### For SDKT
- Fixed Option 302 Sub-Option 2 not working at all
- Adjusted Option 200 to also update Subtitle Mods
  - Also can now process input folders that only contain subtitle files, on top of only-audio or audio + subtitle inputs
- Fixed script startup/Options auto-deleting the TEMP folder(s)
  - This would cause errors when, for example, running Option 0 in one instance of the script and Option 302 in another instance at the same
- Replaced Option 205 with `x` mode in Option 0
  - Choosing `x` mode in Option 0 now performs the `Trim`, `v` mode, and `z` mode functions
  - That said, Option 205 is now completely gone as standalone function

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`

----------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------
## UPDATE X.X.X (MM-DD-YYYY) (NOT RELEASED YET, `BUG TESTING`)

### For General

### For SDKT

NOTE: This is NOT heavily tested! If you run into issues, older script versions can be found in `\0_DATA\.IGNORE-THIS-FOLDER\`
