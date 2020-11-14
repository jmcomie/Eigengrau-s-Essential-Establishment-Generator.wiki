This is a brief write-up of the design philosophy of Eigengrau's Generator. Hopefully it will help you understand both how to get the best use out of it, and write content for it in a cohesive manner.

## General Rules
* An entire scene should be set with the first paragraph, ideally described with [E.A.S.E](https://redd.it/895fz3) (the Event being left to the DM's discretion)
* Tone and layout should be consistent with the PHB and adventure modules.
* Interactivity should be self-evident.
* Information hierarchy should always be present.

## Time
* A neutral, time-independent stance should be used wherever possible.
* The only dynamic things that should be able to change on navigation are events that would realistically change (i.e. rather than noticing a fly in the tavern, something else is going on.)
* There should be no difference in text upon revisit (i.e. no "Welcome back!" or "You remember how the road curves as you return back")

## The Generator is not the DM
The Generator is purely a tool that a DM can use. It should not be used as a replacement for a brain, and is merely used to offload the gruntwork of street names, taverns, and other common fantasy tropes to give DMs more time for actual creative work.

* The DM's word is law, and all aspects of the Generator should be written in such a way that the DM can omit the detail without impact.
* The Generator excels at "little" creative moments; facets of towns that are unique and unexpected, that a Player would mistake for being pre-determined and created by the DM. "Big" creative things (like plot) should be left to the DM.

## Squash bugs, not creativity
* It is okay to omit details. 
* Assume the DM reads at least one sentence ahead.

## Minimum Harm
Use of the Generator should not lead a DM into painting their players into any sort of corner, nor result in the PCs leading the DM into a game-breaking imbalance. This is a contingency policy to avoid DMs inadvertently including content that they do not want to include.

* Magic items are to only be presented in tables, rolls, and other formats that the DM can easily gloss over without any issue; there are no Legendary Battleaxes of +3 Awesomeness hanging above bars, and no wizards slinging scrolls for free buried in paragraphs.
* Items should cost too much rather than too little, except in the case of food and board. 

# Writing Guide

If you are not interested/proficient in writing code, that's alright! There are plenty of arrays and places where we need *writers*, a list of which is accessible [here]([Writing Tasks](https://github.com/ryceg/Eigengrau-s-Essential-Establishment-Generator/issues?q=is%3Aissue+is%3Aopen+label%3AWriting)).

## Grammar of the Generator

I am Australian. I use Australian English. Colour, not color. Please respect this, for the internal consistency of the tool.

### Arrays
If adding new arrays of random strings, please provide the context for its use in a comment like so.

```
condition: [
// The book is ____
'worn and tattered.',
'printed upside-down.',
'in good condition, but used. There are handwritten notes in the margins of the pages.'
]
```

 If it is anticipated that its use will only be in one format (i.e. "Equal parts sticky and slimy, the alchemist's shop makes you feel as if you're being watched, and not in a good way."), then strings can include end marks (exclamation marks, full stops, and the like). Otherwise, if it is potentially used in many different ways (The elf's eyes are... ['blue', 'green', 'hazel']), then please omit end marks. 

### Roll Tables 
Roll Tables are used in many different places, and are used in conjunction with a corresponding "roll", which is from 1-100. They are structured as an array of arrays, with the value being the first item in the array, and the descriptions being the second (and sometimes third, though you shouldn't worry about that). Roll tables look like this;

```
rolls: [
      [95, 'kingly'],
      [80, 'aristocratic'],
      [70, 'wealthy'],
      [60, 'comfortable'],
      [50, 'modest'],
      [25, 'poor'],
      [15, 'squalid'],
      [0, 'destitute']
]
```

You can safely add to roll tables without fear of breaking anything!

### Vignettes 

Vignettes are short descriptions that are typically related to the environment. They do _not_ present any opportunities for interaction from Players, and are solely for setting the feeling and mood of a scene. 

Example of a vignette is bolded below, demonstrating how they fit into setting the scene.

> This tactically sized citadel was built by an ambitious lady a few decades ago, and is perfectly maintained; upkeep has been fastidious. **As you approach, a hint of brine and seaweed is carried by the wind to your nose.** The citadel is known for never falling in a siege, and is worth defending because the tactical advantage of its position by the sea is incredibly important.

Existing arrays of vignettes can be added to freely.