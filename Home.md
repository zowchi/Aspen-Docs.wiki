# Welcome

This wiki is meant to be a documentation source for the editing side of Aspen, a NSFW text adventure game created by me (zowchi).

Aspen comes as a full standalone experience that is tailored to a specific kind of experience and set of kinks, but is purposefully easy to modify for anyone who feels the desire to write a custom story.

Aspen utilizes a custom-built, scripting language called Sap, which you can read more about by browsing the wiki.

The contents of this wiki are subject to substantially change due to development being so early, and will be an up-to-date reflection on the project as much as possible.

kthxbai~ :3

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

### Source code?

I'd be more inclined to release Sap as its own package separated from Aspen. Since it's not a priority to open-source a distinct portion of an ever-evolving game I'm making, I just... haven't gotten around to it yet.

(Plus I'd prefer to clean up my garbage code first, bear with me please)

### New features?

You probably know me, just message me.

If not, then... I would tentatively say no, I'll be adding things but only what I might want to use for Aspen. This isn't set in stone though.