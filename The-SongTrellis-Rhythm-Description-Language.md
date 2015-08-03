The SongTrellis Rhythm Description Language is a means of notating rhythm patterns so that they can be performed and animated by the [Play Rhythm service](http://www.songtrellis.com/playRhuythm) on the [SongTrellis website](http://www.songtrellis.com)

The rhythm parameters that are passed to the PlayRhythm service are notated using this language. 

To describe rhythms using this language language, a rhythm pattern, a single part that is to be performed by a solo drummer or by a drummer performing a single rhythm voice within an ensemble, is considered to consist of a sequence of beats of equal duration. The number of beats for a rhythm pattern may vary.  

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

Because of the visual similarity between the '0' symbol used to describe rests in generic patterns and 'O',the tone symbol used to specify a specific set of performance sounds in a rhythm, the '*' symbol is used to represent a rest subdivision when specific drum sounds are specified in a rhythm. 

Other symbols that are predefined in the language are:

H - Heel tone
T - Touch
M - Muffled tone
So - Tone sound produced using a stick
Ss - Sound produced by striking the drum side with a stick
X - for an undifferentiated bell sound
L - for the low tone of a two tone bell
H - for the high tone of a two tone bell

SongTrellis's Play Rhythm service plays predefined MIDI sounds to perform any of the symbols that it recognizes. It's possible to send parameters to the Play Rhythm service to change these preset performance sounds. 

The boundaries between beats in a pattern are marked using the '-' (hyphen) symbol.

The rhythm pattern descriptor 

1011-0101-0111-0111

would tell a drummer or the Play Rhythm service to perform a four beat pattern in a loop, with every beat of the pattern divided 4 times

