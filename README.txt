
Inspired by tools such as Slugbase, "Get Some Personality" is a mod built to provide the player more power over every aspect of the game, with the intention of adding more personality and custom characters to the game.
This mod is in PUBLIC BETA, so expect a bit of imperfection! I am still ironing it out.

// AI DISCLAIMER //
    NO AI WAS USED IN THE MAKING OF THIS MOD
    This project is a labor of love from a disabled transgender individual
    I do not support the use of GenAI, especially in the creation of art 
    Please respect this, and do not add GenAI to this project

// GITHUB WIKI //
    There's an online wiki that also lists the GSP commands and character templates. Find it here:
        https://github.com/neoncityrain/CasUnkGetSomePersonality/wiki
    

============================== FILE MANIFEST ==============================


// Assets //
    Things that are used for certain traits and stuff. For basic character creation, you don't have to touch anything in this folder

    // moodles //
        Folder for custom moodles, currently only has moodles for the "declawed" and "deaf" traits

    // woundview //
        Folder for UI elements relating to the woundview. Currently has unimplimented sprites for the "torments" system

// GSPersona //
    The main file for adding and tweaking personalities, characters, traits, and more! Each folder will be explained in their own section seen below:
    
    // characters //
        These are specific characters that you, impassioned creator, can now torment in the torment nexus!
        To play as a specific character, use the command "gsp-codename", detailed in the "Custom Commands" section.

        // Premade characters //
            These are characters that have been made by us, the creators, as examples and testbeds for what this mod can do! 
            As of right now, none are fully completed. If you want to try one, I suggest "polarischandran" or "muenosmccall"
        
        // Basic template //
            A very basic template for all your OC needs! Read "README-templates.txt" on how to use it!

        // Complex template //
            An advanced template for even MORE of your OC needs! "README-templates.txt" also goes into how to use it, but it's less finished than the basic template.

        // "gensit-[insert guy here].png" //
            These are loading images that can randomly replace other loading screens. For fun :3.
            If you want your own character to get the same treatment, then copy "gensit-template.png" from one of the template folders, draw on it, and rename it!

    // Personalities //
        This is the file folder for new personalities! To add your own, give it a unique [codename], and follow the format of the other personalities!
        There's no need to add dialog for every single event, because the mod will fill in the blanks itself if it can't find dialog for a specific event in the personality file

    // Torments //
        NOT CURRENTLY IMPLIMENTED - COME BACK SOON <3

    // Traits // 
        Different quirks, disabilities, or adaptations for your character! A large amount is simple text replacement, some impact gameplay, and a few are currently not working. 
        A full list of traits can be found in the document "README-traits.txt"
        We do also have plans for adding your own traits, don't you worry!

    // Base.json //
        Dialog that is be added to all dialog pools in order to fill them out. Can be disabled in BepinEx config file, found in \Casualties Unknown\BepInEx\config\neoncasualties.cfg

// neoncasualties.dll //
    The compiled mod file - do not touch

// README.txt //
    Oh hey! You read me! Well done, you get a gold star!!!

// README-templates.txt //
    The README file going into detail on how to make a custom character/personalities

// README-traits.txt //
    THe README file documenting the traits


============================== COMMANDS AND CONFIGS ==============================


// Custom commands //
    KEEP IN MIND! Whenever a string is shown in [these] brackets, that means that whenever you type out the command, do not add the brackets. The brackets are just telling you what word you should replace.

    gsp-codename [eggname] - This command is what you use to select a specific character to play as. Use this *before* starting a run. If you use it durring a run, it will apply to the *next* run.
    [eggname] is the name of the folder for a specific character, just without the brackets. Example of it done right: gsp-codename polarischandran

    gsp-getpersona - This command tells you what personality value is currently applied or is going to be applied

    gsp-personaswap [codename] - This command swaps the current personality with a different one. The [codename] is a string set per personalty file. The default codenames are:
    cocky, sassy, timid, overthinking, fearful, composed, easygoing, energetic

    gsp-textreload - Reloads all text files and may cause lag. Useful if you want to check certain text is showing up without needing to close and re-open the game.

    gsp-rename [name] - Changes what the player refers to themself as for the current or next run, and renames the woundview if the below command has not been used.

    gsp-display [name] - Changes the name displayed on woundview for the current or next run

    gsp-addtrait [codename] - Adds a trait to the current or next run. [codename] is specified per trait, but is usually shares the file name

    gsp-deletetrait [codename] - As above, but for removing a trait

    gsp-changeid [id] - Changes the players Id to any whole number entered for the current or next run. *The game will crash if it is not a whole number*

    gsp-changeage [age] - As above, but for age

    gsp-changeage [height] - As above, but for height

    gsp-changevers [vers] - As above, but for firmware version

    gsp-pausethoughts - Changes pause quotes from the observer to the currently personality/character


// CONFIG SETTINGS //
    The config file for this mod can be found in Casualties:Unknown/BepinEx/config
    
    pauseQuotesAreThoughts - Toggles between pause screen text being observer quotes or character thoughts

    shouldUseVanillaStrings - If enabled, vanilla lines can show up in dialog pools

    shouldUseGeneralStrings - If enabled, "generic" GSP lines can show up in dialog pools

    allowAutospriting - Automatically applies sprites when loading custom characters. Disable if there's conflicts with other auto-spriting mods

    allowRandomColours - If new Expies should have a randomised eye-color.

    reloadSpritesOnPause - If sprites should be reloaded on game pause. Good for testing sprites, but will causes stutter if enabled.

    forceSpecificEggValue - Forces the player to be a certain custom character. You don't need to touch this, really.


============================== PROJECT INFORMATION AND INSTALLATION ==============================


// PLANNED FEATURES //
    + Custom cutscene support
    + Custom PDA entries
    + In game settings menu
    + More traits
    + Custom "exercises"
    + "Torments" system
    + Custom item and building descriptions
    + Option to check other mods for GSP character/personality files
    + Expanded dune dialog
    + New woundview + minigame prosthetic sprites
    + Asymetrical sprite system

// KNOWN ISSUES //
    - "Missing eye" trait is supposed to have the "one-eyed" shader lessened than loosing an eye normally. 
        The reason being the character who's lost an eye for a while has learned to compensate for the new blind spot.
    - Broken and dislocated limb sprites don't currently color correctly
    - Autospriting not applying correctly to milkys

// (IN)COMPATABILITIES //
    [O] - Compatable! | [=] - Some minor issues | [X] - Incompatable!
    (Compatability testing has not been prioritised. If you find a mod that's incompatable, let us know so this can be updated and we can try and fix it.)

        [O] - Nulls Odds n' Ends
        [O] - Mood Reimagined
        [O] - Dukes Everything mod
        [O] - Realistic Liquid Transfer
        [O] - Victory lap


        [=] - Any character sprite mod. 
            To fix: set "allowAutospriting" in the GSP config file to "false"
        [=] - Quality of Life
            Saves are borked and act strangely. Currently being worked on.
        [=] - Casualties Together Fullgame
            1. Your characters custom woundview visuals are applied when viewing other players woundviews
            2. After an event triggers your character to speak (EXE: getting hurt and yelling), All text you try and type into multiplayer chat is instead changed to a random character message
            For example, when you send "hewwo" in the text chat it gets changed to, say, "Golly that's a lot of gravel!" Yes, this is objectively very funny, but needs to be fixed.

        [X] - Gunsaw Genetics
            No way it works with GG, as it completly remakes the text system in an absolutly bonkers way.
        [X] - Blood Recolor

// REQUIREMENTS //
    BepinEx
    Dat's it :3

// HOW TO INSTALL //
    1. Install and run BepinEx if you haven't already
    2. Extract the mod to Casualties:Unknown/BepinEx/Plugins
    3. Run the game once to generate the BepinEx config file located in Casualties:Unknown/BepinEx/config
        3a. If there's an issue, install and run the mod "CuLib" *one time* then uninstall to fix it. 
        (This is an issue that happened one time only, so we're documenting it just in case).
    4. To check if it's working, press the "~" button, and enter "gsp-" and see what comes up
    5. Commence gaming

// CREDITS //
Main Developer: NeonCityRain
Moodle Sprites: Nullrot
Playtesters: Scuglat, Kiizyt, Halley, TheShiningShadow ("Ugh, I'm GROSS" -battery charger), Cyberpeak
"Person who kept my sanity and made a lot of the documentation": IceFoxofCamelot (that's me! :D)
