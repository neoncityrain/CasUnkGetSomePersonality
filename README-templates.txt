// HOW TO USE THE TEMPLATES! //


// BASIC TEMPLATE //
The basic template has just a couple things, in case you just want to change the text your character says in game and such.
To start with making a character, make a copy of this folder and rename said copy and the "template.json" file within to whatever you want the "codename" of your character to be!
This is NOT the final name of the character, this is just your characters "codename" used for the mod to do its coding stuff.

    // template.json //
        The main text document, this should be renamed to match the folder it's in so it looks like [foldername].json
        If you don't want this character be usable, simply leave the .json named "template", or leave the filetype field blank.

    ======== HOW TO USE ========
        
    When editing the template.json, keep in mind *which* parts of the template you're supposed to edit, as so:
        "Don't edit me!": "edit ME instead!",
    When replacing the placeholder text, make sure you put the replaced text in "quotation marks". 
        
    In some fields, you can enter multiple entries for one field (E.g for reaction dialog). To do this, put a comma in between entries, like so:
        "Dialog number 1", "dialog number TWO!", "Dialog number... Three?"
    Note that the last entry in the above example does *not* have a comma after it.

    Most of the dialog fields are explained by the placeholder text in the dialog fields, but some fields require more of an explanation.
        - "filetype" - Don't change this
        - "id" - experiment id number
        - "colours" - see below (also I know I say 'color' and the code says 'colour', that's just how things are idk)
            "wvstats"/"wvback"/"wvcrit" - the colors for the stats, background, and critical injuries in the medical pannel
            "text" - text color for talking
            "thoughts" - text color for inner thoughts
            "primary"/"secondary"/"tert" - the colors of the fur chunks that can fall off of you
            "blood" - self explanatory
        - "cutsceneTexts" - Each of these fields are related to the text of certain cutscenes. 
            Each field that starts with "endscreen" is relating to the clipboard that comes up when you die or win a run.
            The text here is set to the default text, but you can change it to say whatever
            When writing the dialog for the text-only cutscenes on a black screen, to add paragraphs, do the following:
                <>\n\n
            Used in a sentence, like so:
                "Hi i'm talking.<>\n\nAnd now I am continuing to talk.",
        - "moodles" - This is the first time you'll be editing the left side of a field. In order to make a custom name and description for a moodle
            To do so, type the codename of the vanilla moodle you want to change into the left side of the field, and then enter the custom name on the right, as so:
                "sick1": "tummy hurt"
            Generally, the codename of the vanilla moodle follows this order: the status of the moodle + level of severity. So, "Queasy" is "sick1", "Nauseous" is "sick2", and "Sick" is "sick3"
            If you're having trouble, you can check the codename by opening the "EN.json" found in Casualties: Unknown game folder, under:
                "Casualties Unknown\CasualtiesUnknown_Data\Lang"
            "moodlecodedsc" is just the moodle codename + "dsc", so "sick1dsc" for example.
            "still trying to upkeep these!" is just an in-text reminder for you, the modder!
        - "dialog" - Very self explanatory, HOWEVER! You don't have to fill out every condition! This mod has a built in "base" of dialog lines to fill in the gaps for what you don't write!


    // gensit-template.png //
        The loading screen image for your character! Yes, this is just "gensit-lie.png" but blacked out. If it works, it works.
    
    REMEMBER! In the end, your folder should look like:
        [codename]
            [codename].json
            gensit-[codename].png

// ADVANCED TEMPLATE //
Everything in the basic template applies here, but now with more!

    // minigame //
        This folder is full of the custom sprites for your character durring the minigames! Y'know, relocating a limb and stuff.

    // overworld //
        The folder where you put the sprites for your character. If you've used the multiplayer character replacer, it's similar to that.
    
    // trader //
        The folder for the sprites for your custom character to show up in game as a trader! Because yes, that's a thing you can do!

    // woundview //
        The sprites for the custom woundview! Make sure each body part matches what it looks like on the main body view!

    // charSelect.png //
        Currently unused, just leave it be :P.


// PERSONALITY TEMPLATE //
    In the "personalities" folder is a template for if you just want to make a personality and nothing else. All it's got is text, baby!!!