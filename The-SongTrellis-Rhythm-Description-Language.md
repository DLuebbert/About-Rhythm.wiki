The SongTrellis Rhythm Description Language is a means of notating rhythm patterns so that they can be performed and animated by the [Play Rhythm service](http://www.songtrellis.com/playRhuythm) on the [SongTrellis website](http://www.songtrellis.com)

The rhythm parameters that are passed to the PlayRhythm service are notated using this language. 

To describe rhythms using this language language, a rhythm pattern, a part that is to be performed by a single solo drummer or a drummer playing a single rhythm voice in an ensemble, is considered to consist of a variable length sequence of beats. 

Each of the beats of a pattern last for a fixed duration. 

Each beat within a pattern may be subdivided any number of times. The subdivision count that subdivides a particular beat can differ from that used for any other beat of the pattern. 

A beat description consists of a string built from an alphabet of alphanumeric symbols, which describe the drum hits or rests that are to be performed for each beat subdivision. 

When a rhythm description is used to describe a rhythm generically, describing only the pattern of hits or rests in a rhythm, the symbol '1' serves as an instruction to make a hit for one subdivision of the beat
and a '0' serves as an instruction to rest for the duration of one beat subdivision. 

The string 11011 would tell a drummer (or the Play Rhythm service) to subdivide a beat into 5 equal subdivisions since there are 5 unique symbols in the description string. 

For this example, a single generic rhythm hits would be sounded at the beginnings of subdivisions 1 and 2, subdiv 3 would pass as a rest and then hits would be sounded again for subdivisions 4 and 5. 

When a beat description is written to describe the precise sequence of drum sounds that a drummer or the service is to perform across the subdivisions of a beat, a different symbol alphabet is used to describe those sounds. 

For the purpose of describing folkloric rhythms, the three most important rhythm symbols for precise description are:
 **B (to specify a Bass hit)**, 
 
**O (to specify the Tone hit of a hand drum, which is produced by striking the outside rim of the drum with fingers to produce the tone).**  and

**S (to specify the Slap sound that hand drummers make to make an abruptly louder accentuated sound to punctuate a pattern)**