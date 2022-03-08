## Backward-compatible Folgezettel IDs and user-friendly timestamps in Zettlr

A Folgezettel ID is the coordinate of a note in a distinguished spanning tree for (a connected component of) the directed graph of notes in a Zettelkasten. The term Folgezettel means note sequence in German. The term may have been introduced into the literature on Niklas Luhmann's Zettelkasten by Dr. Daniel Lüdecke; it is not known to have used by Luhmann. For a discussion of note sequences in Niklas Luhmann's work, see [Introduction to Luhmann's Zettelkasten-thinking and its technical implementation](https://strengejacke.files.wordpress.com/2015/10/introduction-into-luhmanns-zettelkasten-thinking.pdf).  A good overview of Niklas Luhmann's workflow, including Luhmann's note-sequence numbering scheme is [Niklas Luhmann’s Card Index: The Fabrication of Serendipity](https://sociologica.unibo.it/article/view/8350/8270) by Johannes F.K. Schmidt. An interminable series of posts on Folgezettel (for which I am partly responsible) is available at https://zettelkasten.de/folgezettel/.

To enable backward-compatible Folgezettel IDs in [Zettlr](https://zettlr.com):

1. Within [Zettlr](https://zettlr.com) under ```Preferences > Zettelkasten > ID regular expression```, replace ```(d\{14})``` with ```(\d[\w\.]{12,}\d)```
2. Also under ```Preferences > Zettelkasten > Pattern used to generate new IDs```, replace ```%Y%M%D%h%m%s``` with ```%Y.%M%D.%h%m```
3. Restart [Zettlr](https://zettlr.com)

Note: filenames and Zettel IDs will continue to be generated using the "Pattern used to generate new IDs" defined in Preferences > Zettelkasten. The default pattern in [Zettlr](https://zettlr.com) is the 14 character string ```%Y%M%D%h%m%s```. With the above change, it is now possible to modify the ID using characters from the set ```[a-zA-Z0-9_.]``` (excluding the dashes) and Zettlr will find the new IDs as well as any timestamp IDs. To ensure that [Zettlr](https://zettlr.com) finds these IDs, IDs should appear before anything else that might match ```(\d[\w\.]{12,}\d)```, e.g., at the first ```H1``` header. 

**IMPORTANT.** By default, the filename of the Zettel will be the timestamp as before. The file can be renamed to ```%id.md``` with ```ctrl-R```. This is how I ensure that the filenames match the IDs in Zettlr.


### Example IDs
* The ID format I currently use is a dot-delimited Folgezettel ID with timestamp. Example ```0.1.22.0305.1829```. See [[0.1.22.0305.1829 ID Format]] for details. The Folgezettel portion of this ID is ```0.1```. The timestamp portion is ```22.0305.1829```.
* Combined Folgezettel with timestamp: ```0a1_202202221123```. The underscore is used to separate the Folgezettel portion from the generated timestamp. 
* Another combined Folgezettel with timestamp: ```0a1.202202221123```. The period is used to separate the Folgezettel portion from the generated timestamp. 
* More readable timestamps: ```2022.0225.2239```. Here periods are used to separate the year, month and day, and hours and minutes into groups of four digits each. This is the automatically generated timestamp--there is no need to use ctrl-R to change the name of the file to match the generated ID. 

The pattern ```(\d[\w\.]{12,}\d)``` was chosen (as opposed to ```(\w{14,})```, our original choice) to prevent Zettlr's ID highlighting algorithm from highlighting words with 14 or more characters such as 'implementation'. Also, IDs in Zettlr should not have many matches in Markdown documents. Finally, IDs matching this pattern must begin and end with a digit. The ending digit is to prevent the extension ```.md``` from matching the ID.

### Variation: dot-delimited user-friendly timestamps
Suppose you would prefer only timestamp IDs of the form ```####.####.####```. This can be configured as follows.
1. Within [Zettlr](https://zettlr.com) under ```Preferences > Zettelkasten > ID regular expression```, replace ```(d\{14})``` with ```(\d{4}.\d{4}.\d{4})```
2. Also under ```Preferences > Zettelkasten > Pattern used to generate new IDs```, replace ```%Y%M%D%h%m%s``` with ```%Y.%M%D.%h%m```
3. Restart [Zettlr](https://zettlr.com)
