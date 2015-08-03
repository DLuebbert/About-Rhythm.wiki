The SongTrellis Rhythm Description Language is a means of notating rhythm patterns so that they can be performed and animated by the [Play Rhythm service](http://www.songtrellis.com/playRhuythm) on the [SongTrellis website](http://www.songtrellis.com)

The rhythm parameters that are passed to the Play Rhythm service, as the payload of the 'rhythm=' parameter of the URLs that Play Rhythm responds to, are notated using this language. 

To describe rhythms using this language language, a rhythm pattern (a single part that is to be performed by a solo drummer or by a drummer performing a single rhythm voice within an ensemble) is considered to consist of a sequence of beats of equal duration. The number of beats for a rhythm pattern may vary.  

Each beat within a pattern may be subdivided any number of times. The subdivision count that subdivides a particular beat can differ from that used for any other beat of the pattern. 

**A beat description consists of a string built from an alphabet of alphanumeric symbols, which describe the drum hits or rests that are to be performed for each beat subdivision.** 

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

**The boundaries between beats in a pattern are marked using the '-' (hyphen) symbol.**

The rhythm pattern descriptor 

**[1011-0101-0111-0111](http://www.songtrellis.com/playRhythm?bpm=72&rhythm=1011-0101-0111-0111)**

would tell a drummer or the Play Rhythm service to perform a four beat pattern in a loop, with every beat of the pattern divided 4 times. Using this subdivision scheme, the duration of each of the 16 subdivisions of the rhythm will be equal throughout the pattern. 

Scanning from left to right, saying Hit when a '1' is encountered and Rest when a '0 is encountered in the description, a performer could verbally interpret the sequence 1011-0101-0111-0111 by speaking out loud the phrase

**Hit**-Rest-Hit-Hit-**Rest**-Hit-Rest-Hit-**Rest**-Hit-Hit-Hit-**Rest**-Hit-Hit-Hit

pronouncing each word of the phrase at a constant speed. To sense where the beat lays in this pattern, the performer would nod their head for each of the bolded words in the rendering to mark the start of each beat of the pattern  

By making a hit of their choice on their drum, when ever they say 'Hit' they will perform the pattern that is specified by the character string 1011-0101-0111-0111

The rhythm pattern

[O\*O-\*BS-\*O\*-S\*O](http://www.songtrellis.com/playRhythm?bpm=60&rhythm=O*O-*BS-*O*-S*O)

would instruct a drummer to perform a four beat pattern with each beat divided by three, using the Tone, Bass and Slap hand drum sounds.

The verbal interpretation of the pattern for this instance would be

**Tone**-Rest-Tone-**Rest**-Bass-Slap-**Rest**-Tone-Rest-**Slap**-Rest-Tone

Or substituting the word click to show that a rest has clicked past in the pattern during its performance, O*O-*BS-*O*-S*O could be verbally rendered as

**Tone**-click-Tone-**click**-Bass-Slap-**click**-Tone-click-**Slap**-click-Tone

Repeating this phrase, pronouncing each word at a fixed rate, mantra-like,  and nodding your head for the capitalized words in the phrase to mark the beginnings of beats in the pattern, by wrapping back from the last Tone to the first Tone of the pattern without altering your tempo of pronunciation, you can sense the length and feeling of the rhythm and can memorize the sequence and timing of the specific drum hits used in the pattern.   

Now lets try an example where the subdivision scheme varies between beats. In such rhythms, the rate of subdivisions passing in the rhythm is no longer fixed throughout the rhythm. Instead, whenever the subdivision count for beats varies, there is a momentary sensation of the rhythm speeding or slowing between the beats where the subdivision count varies. 

When the rhythm 

[111-1111-1111-111-1111](http://www.songtrellis.com/playRhythm?bpm=72&rhythm=111-1111-1111-111-1111)

is performed, beats 1 and 4 are subdivided three times, and beats 2, 3, and five are subdivided four times. 

To successfully perform such a rhythm, a drummer would have to feel how the subdivision sizes change and vary the subdivision flow appropriately. 

It takes a great deal of practice to internalize this feeling and make the rhythm performance flow. Fortunately, computer software that can perform and animate this notation can ease the labor of gaining intuition that allows one to pre-hear and perform this type of pattern, where the subdivision count varies within a pattern.


