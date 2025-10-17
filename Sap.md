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

# FAQ

## Why use Sap?

There are no other text engine tools I could find for HaxeFlixel. So I made one.

Honestly, I thought it would be easier than porting an existing one like Ink... I'm not so sure about that now, but I'm in too deep to give up.

## Source code?

I'd be more inclined to release Sap as its own package separated from Aspen. Since it's not a priority to open-source a distinct portion of an ever-evolving game I'm making, I just... haven't gotten around to it yet.

(Plus I'd prefer to clean up my garbage code first, bear with me please)


# Saps

For instance, the following is a very basic Sap definition:

```
sapdef mySap
{
    This text will show up in the game! Hello!

    This text will also show up a paragraph down!

    * Store|location:store
}
```

In Aspen, if this sap is ran, it will show those two lines of text, and a button in the bottom area that says "Store" will be enabled. If the player presses that button, the sap named "store" will be ran.