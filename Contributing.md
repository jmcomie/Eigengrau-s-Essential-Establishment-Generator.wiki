Eigengrau's Generator is compiled by Twine, but most of the code itself is JavaScript ([Standard](https://standardjs.com/) style). Front-facing code is SugarCube (which is then transpiled), which is a relatively simple (if extremely ugly) language. You can learn more about the syntax of SugarCube [here](https://www.motoslave.net/sugarcube/2/docs/#macros).
Learn how to compile a local version of the generator [here.](https://github.com/ryceg/Eigengrau-s-Essential-Establishment-Generator/wiki/Compiling-the-Generator)

# Purpose of the Generator
The Generator is written as a tool for DMs to use, with the understanding that they will read ahead a sentence, and fix anything that's either incongruent with their vision or grammatically incorrect. This means that a degree of tolerance is given for certain grammatical errors, such as indefinite articles ("You see a elf in the corner"). Importantly, the Generator is meant to be _safe_ for DMs to use; they shouldn't be concerned that the Generator will frogmarch their players into a guillotine or give them overpowered weapons. I've written more on the purpose of the generator [here.](https://www.patreon.com/posts/theory-of-26211370)

# Grammar of the Generator

I am Australian. I use Australian English. Colour, not color. Please respect this, for the internal consistency of the tool.

If adding new arrays of random strings, please provide the context for its use in a comment like so.

> condition: [
>
> // The book is...
>
> 'worn and tattered.',
>
> 'printed upside-down.',
>
> 'in good condition, but used. There are handwritten notes in the margins of the pages.'
>
> ]

 If it is anticipated that its use will only be in one format (i.e. "Equal parts sticky and slimy, the alchemist's shop makes you feel as if you're being watched, and not in a good way."), then strings can include end marks (exclamation marks, full stops, and the like). Otherwise, if it is potentially used in many different ways (The elf's eyes are... ['blue', 'green', 'hazel']), then please omit end marks. 



