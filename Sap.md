# Overview

The Sap scripting language is a tool created just for Aspen, and provides similar functionality to other popular languages and tools like Ink and Twine.

The general approach to writing stories in Sap is similar to Ink, in that blocks of text are used like portions of your narrative. You can give those blocks, or "saps", a unique name, and reference them from other locations to jump into them.

Saps are great for dividing your story into organized segments, branching paths, interacting with Characters, using leafs to prevent tedious re-typing, or even creating open worlds with the help of Locations.

**So far**, the features included in Sap are, broadly:
- Modular blocks of text (Saps)
- Insertable text segments into other text (Leafs)
- Sap text pagination
- Choice buttons
- Variables (implicitly typed)
- If-else statements (incl. nested statements support)
- Conditionals (incl. parentheses for complex systems)
- Functions
- Access to Aspen internal variables

## FAQ

### Why use Sap?

There are no other text engine tools I could find for HaxeFlixel. So I made one.

Honestly, I thought it would be easier than porting an existing one like Ink... I'm not so sure about that now, but I'm in too deep to give up.

## Source code?

I'd be more inclined to release Sap as its own package separated from Aspen. Since it's not a priority to open-source a distinct portion of an ever-evolving game I'm making, I just... haven't gotten around to it yet.

(Plus I'd prefer to clean up my garbage code first, bear with me please)

# Saps

Saps are the basic building blocks of the Sap scripting language, and are defined with a unique syntax within plaintext ".sap" files.

Here is an example of a very basic Sap definition, including some text and one choice button:

```
sapdef mySap
{
    This text will show up in the game! Hello!

    This text will also show up a paragraph down!

    * Store|store
} end
```

In Aspen, if this sap is ran, it will show those two lines of text, and a button in the bottom area that says "Store" will be enabled. If the player presses that button, the sap named "store" will be ran (and will need to be defined somewhere else, **case sensitive**).

"**sapdef**" signifies the start of a sap, followed by its id name, and then a left curly brace "**{**" (either on the same line or on the next one, your preference).

Saps are closed by the line "**} end**" at the bottom. It must be on its own line and look exactly like that, including the space in-between.

The reason for using curly braces is so that text editors such as Visual Studio Code can auto-indent, which is the suggested syntax (but is not required).

*(Note: As a consequence of indentation, you cannot indent your text in Aspen without the use of a helper function [pad]. Sorry about that.)*

Additionally, a common element to saps may be the use of the "**[page]**" function. While not handled like a typical function internally, **[page]** forces the sap to be divided into discrete passages of text. In Aspen, this is handled with an auto-inserted "Next" button whenever there is another page to read in the current sap:

```
sapdef longAssText {
    This is a very long and important line of text...
    ...
    ...and all of that happened.

    [page]

    This is the second page, also very important...
    ...
} end
```

# Leafs

Leafs are a feature unique to the Sap scripting language. You may not use them very often, but will come in handy if you need it.

There may be a situation where you wish to copy-paste a passage of text among multiple other saps - for example, a section of text encapsulating multiple prior options in order to transition to a single, linear outcome:

```
sapdef storyOptionA {
    You chose Option A! Good choice.

    However, as you navigate towards...
} end
```

```
sapdef storyOptionB {
    You chose Option B! Very risky.

    However, as you navigate towards...
} end
```

Notice how the text begins with a choice-dependent option, but leads into the same bit of text. Two options for handling this kind of situation *would* be:
- Copy and paste the text (and make sure to update both any time one gets modified)
- Put the text in its own sap, leaving a large empty-looking page of text for each option selected beforehand.

However, this is where leafs come in. Leafs can be used to prevent re-typing of text multiple times, without the encumbrance of adding extra saps:

```
sapdef storyOptionA {
    You chose Option A! Good choice.

    [leaf storyOptionDanger]
}

sapdef storyOptionB {
    You chose Option B! Very risky.

    [leaf storyOptionDanger]
}

leafdef storyOptionDanger {
    However, as you navigate towards...
}
```

Notice the use of the line "**[leaf storyOptionDanger]**" to denote where the leaf "storyOptionDanger" would be inserted.

The syntax of leafs are almost the same as saps, except with the use of "**leafdef**" to define a leaf instead of of "**sapdef**".

They also share functionality, such as being able to set and get variables, use if-statements, and so on.

The few things that leafs *cannot* do are:
- Add choice buttons
- Perform pagination ("**[page]**" does nothing)

<hr>

The next section of documentation will go over Functions - functions, if-statements, conditionals.