# Software components and configuration notes

This wiki will document the software components of my Zettelkasten, and will include some software configuration notes, definitions of terms, and references to the literature. Time permitting, I will attempt to impose a sensible order on what follows, after a few successive drafts. 

[[Zettelkasten software components]] An inventory of the software components I use. There are many ways to implement a digital Zettelkasten. The list given here isn't an implied criticism of any other software that might be used.

[[From Fleeting Notes to Project Notes]] Terminological troubles beset the account of note categories in the English translation of _How To Take Smart Notes_ by Sönke Ahrens. This is a lightly modified copy of an article originally posted at [Zettelkasten.de](https://zettelkasten.de/posts/concepts-sohnke-ahrens-explained/). The post is CC BY-SA 4.0 (I'm the author), as is this wiki. 

## Backward-compatible Folgezettel IDs and user-friendly timestamps in Zettlr


A Folgezettel ID is the coordinate of a note in a distinguished spanning tree for (a connected component of) the directed graph of notes in a Zettelkasten. The term Folgezettel means note sequence in German. The term may have been introduced into the literature on Niklas Luhmann's Zettelkasten by Dr. Daniel Lüdecke; it is not known to have used by Luhmann. For a discussion of note sequences in Niklas Luhmann's work, see [Introduction to Luhmann's Zettelkasten-thinking and its technical implementation](https://strengejacke.files.wordpress.com/2015/10/introduction-into-luhmanns-zettelkasten-thinking.pdf).  A good overview of Niklas Luhmann's workflow, including Luhmann's note-sequence numbering scheme is [Niklas Luhmann’s Card Index: The Fabrication of Serendipity](https://sociologica.unibo.it/article/view/8350/8270) by Johannes F.K. Schmidt. An interminable series of posts on Folgezettel (for which I am partly responsible) is available at https://zettelkasten.de/folgezettel/.

To enable backward-compatible Folgezettel IDs in [Zettlr](https://zettlr.com):

1. Within [Zettlr](https://zettlr.com) under ```Preferences > Zettelkasten > ID regular expression```, replace ```(d\{14})``` with ```(\d[\w\.]{13,})```
2. Also under ```Preferences > Zettelkasten > Pattern used to generate new IDs```, replace ```%Y%M%D%h%m%s``` with ```%Y.%M%D.%h%m```
3. Restart [Zettlr](https://zettlr.com)

Note: filenames and Zettel IDs will continue to be generated using the "Pattern used to generate new IDs" defined in Preferences > Zettelkasten. The default pattern in [Zettlr](https://zettlr.com) is the 14 character string ```%Y%M%D%h%m%s```. With the above change, it is now possible to modify the ID using characters from the set ```[a-zA-Z0-9_.]``` (excluding the dashes) and Zettlr will find the new IDs as well as any timestamp IDs. To ensure that [Zettlr](https://zettlr.com) finds these IDs, IDs should appear before anything else that might match ```(\d[\w\.]{13,})```, e.g., at the first ```H1``` header. By default, the filename of the Zettel will be the timestamp as before, but can be renamed to ```ID.md``` with ```ctrl-R```. 


### Example IDs

* Combined Folgezettel with timestamp: ```0a1_202202221123```. The underscore is used to separate the Folgezettel portion from the generated timestamp. 
* More readable timestamps: ```2022.0225.2239```. Here periods are used to separate the year, month and day, and hours and minutes into groups of four digits each. This is the automatically generated timestamp--there is no need to use ctrl-R to change the name of the file to match the generated ID. 

The pattern ```(\d[\w\.]{13,})``` was chosen (as opposed to ```(\d{14,})```, our original choice) to prevent Zettlr's ID highlighting algorithm from highlighting words with 14 or more characters such as 'implementation'. Also, IDs in Zettlr should not have many matches in Markdown documents. Finally, IDs matching this pattern must begin with at least one digit--this is compatible with Niklas Luhmann's IDs.

### Variation: dot-delimited user-friendly timestamps
Suppose you would prefer only timestamp IDs of the form ```####.####.####```. This can be configured as follows.
1. Within [Zettlr](https://zettlr.com) under ```Preferences > Zettelkasten > ID regular expression```, replace ```(d\{14})``` with ```(\d{4}.\d{4}.\d{4})```
2. Also under ```Preferences > Zettelkasten > Pattern used to generate new IDs```, replace ```%Y%M%D%h%m%s``` with ```%Y.%M%D.%h%m```
3. Restart [Zettlr](https://zettlr.com)

# Extremely personal matters
What do I use the Zettelkasten for? Writing, full stop (that includes mathematics). In this I follow Niklas Luhmann and S&ouml;nke Ahrens. Others have their uses for Zettelkasten, such as ascension to a higher plane of being. Let us recall the salutary verse \ of the prophetic poet Testiclies:

> When I upon a higher plane alight   
> Below th'empyrean it drops alright.  
> – Testiclies. Gonadology, the Fortitudes. vol II.

As for self-awareness, I rely on the [unintentional Haiku of David Hume](https://leiterreports.typepad.com/blog/2019/09/unintional-haikus-of-the-philosophers.html):

> When I turn my eye  
> inward, I find nothing but  
> doubt and ignorance.  
> – David Hume. A Treatise of Human Nature, Book 1, SECTION IV, Part 7, Paragraph 2

Enough! I leave the [animadversions to Andy Matuschak](https://notes.andymatuschak.org/zUMFE66dxeweppDvgbNAb5hukXzXQu8ErVNv?stackedNotes=z6GNVv6RyFDewy11ZgXzce8agWxSLwJ6Ub5Rw&stackedNotes=z5WDNZizsbAzE1p2BLwr339fV4TCpzNvaztP2)