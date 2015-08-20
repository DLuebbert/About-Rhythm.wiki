The SongTrellis Rhythm Description Language is a means of notating rhythm patterns so that printable drummer's box notation can be displayed by the [Play Rhythm service](http://www.songtrellis.com/playRhythm) of the [SongTrellis website](http://www.songtrellis.com), which can be perform and animate that notation when an [appropriate MIDI player plug-in](http://jazz-soft.net/download/Jazz-Plugin/) is installed on web browsers that access the service.

The rhythm parameters that are passed to the Play Rhythm service, as the payload of the 'rhythm=' parameter of the URLs that Play Rhythm responds to, are notated using this language. 

To describe rhythms using this language language, a rhythm pattern (a single part that is to be performed by a solo drummer or by a drummer performing a single rhythm voice within an ensemble) is considered to consist of a sequence of beats of equal duration. The number of beats for a rhythm pattern may vary.  

Each beat within a pattern may be subdivided any number of times. The subdivision count that subdivides a particular beat can differ from that used for any other beat of the pattern. 

**A beat description consists of a string built from an alphabet of alphanumeric symbols, which describe the drum hits or rests that are to be performed for each beat subdivision.** 

When a rhythm description is used to describe a rhythm generically, describing only the pattern of hits or rests in a rhythm, the symbol '1' serves as an instruction to make a hit for one subdivision of the beat
and a '0' serves as an instruction to rest for the duration of one beat subdivision. 

The string 11011 would tell a drummer (or the Play Rhythm service) to subdivide a beat into 5 equal subdivisions since there are 5 unique symbols in the description string. 

For this example, a single generic rhythm hit would be sounded at the beginnings of subdivisions 1 and 2, subdiv 3 would pass as a rest and then hits would be sounded again for subdivisions 4 and 5. 

When a beat description is written to describe the precise sequence of drum sounds that a drummer or the service is to perform across the subdivisions of a beat, **a different symbol alphabet** is used to describe those sounds. 

For the purpose of describing folkloric rhythms, the three most important rhythm symbols for precise description are:

- **B (to specify a Bass hit)**, 
 
- **O (to specify the Tone hit of a hand drum, which is produced by striking the Outside rim of the drum with fingers to produce the tone).**  and

- **S (to specify the Slap sound that hand drummers make to make an abruptly louder accentuated sound to punctuate a pattern)**

Because of the visual similarity between the '0' symbol used to describe rests in generic patterns and 'O',the tone symbol used to specify a specific set of performance sounds in a rhythm, the '*' symbol is used to represent a rest subdivision when specific drum sounds are specified for a rhythm. 

Other symbols that are predefined in the language are:

- **H - Heel tone**

- **T - Touch**

- **M - Muffled tone**

- **r - rim strike with single finger**

- **So - Tone sound produced using a stick**

- **Ss - Sound produced by striking the drum side with a stick**

- **X - for an undifferentiated bell sound**

- **L - for the low tone of a two tone bell**

- **H - for the high tone of a two tone bell**

SongTrellis's Play Rhythm service plays predefined MIDI sounds to perform any of the symbols that it recognizes. It's possible to send parameters to the Play Rhythm service to change these preset performance sounds. 

The famous drum teacher Olatunji used an alternate set of symbols to describe both the pitch and accentuation of the hits in a drum rhythm. These Olatunji symbols may also be used to specify drum sounds for the parts of a PlayRhythm URL.

Olatunji's drum sound alphabet included

- **G - for Gun (Bass hit produced by the strong hand)**
- **D - for Dun (Bass hit produced by the weaker hand)**
- **g - for Go (Tone hit produced by the strong hand)**
- **d - for Do (Tone hit produced by then weaker hand)**
- **p - for Pa (Slap produced by the strong hand)**
- **t - for Ta (Slap produced by the weaker hand)**


**The boundaries between beats in a pattern are marked using the '-' (hyphen) symbol.**

The rhythm pattern descriptor 

- **[1011-0101-0111-0111](http://www.songtrellis.com/playRhythm?bpm=72&rhythm=1011-0101-0111-0111)** <font size=\"-1"\>(click link to perform)</font>

would tell a drummer or the Play Rhythm service to perform a four beat pattern in a loop, with every beat of the pattern divided 4 times. Using this subdivision scheme, the duration of each of the 16 subdivisions of the rhythm will be equal throughout the pattern. 

Scanning from left to right, saying Hit when a '1' is encountered and Rest when a '0 is encountered in the description, a performer could verbally interpret the sequence 1011-0101-0111-0111 by speaking out loud the phrase

**Hit**-Rest-Hit-Hit-**Rest**-Hit-Rest-Hit-**Rest**-Hit-Hit-Hit-**Rest**-Hit-Hit-Hit

pronouncing each word of the phrase at a constant speed. To sense where the beat lays in this pattern, the performer would nod their head for each of the bolded words in the rendering to mark the start of each beat of the pattern  

By making a hit of their choice on their drum, when ever they say 'Hit' they will perform the pattern that is specified by the character string 1011-0101-0111-0111

The rhythm pattern

- [O\*O-\*BS-\*O\*-S\*O](http://www.songtrellis.com/playRhythm?bpm=60&rhythm=O*O-*BS-*O*-S*O) (click link to perform)

would instruct a drummer to perform a four beat pattern with each beat divided by three, using the Tone, Bass and Slap hand drum sounds.

The verbal interpretation of the pattern for this instance would be

**Tone**-Rest-Tone-**Rest**-Bass-Slap-**Rest**-Tone-Rest-**Slap**-Rest-Tone

Or substituting the word click to show that a rest has clicked past in the pattern during its performance, O*O-*BS-*O*-S*O could be verbally rendered as

**Tone**-click-Tone-**click**-Bass-Slap-**click**-Tone-click-**Slap**-click-Tone

Repeating this phrase, pronouncing each word at a fixed rate, mantra-like,  and nodding your head for the capitalized words in the phrase to mark the beginnings of beats in the pattern, by wrapping back from the last Tone to the first Tone of the pattern without altering your tempo of pronunciation, you can sense the length and feeling of the rhythm and can memorize the sequence and timing of the specific drum hits used in the pattern.   

**Now lets try an example where the subdivision scheme varies between beats.**

In such rhythms, the rate of subdivisions passing in the rhythm is no longer fixed throughout the rhythm. Instead, whenever the subdivision count for beats varies, there is a momentary sensation of the rhythm speeding or slowing between the beats where the subdivision count varies. 

When the rhythm 

- [111-1111-1111-111-1111](http://www.songtrellis.com/playRhythm?bpm=72&rhythm=111-1111-1111-111-1111) (click link to perform)

is performed, beats 1 and 4 are subdivided three times, and beats 2, 3, and five are subdivided four times. 

To successfully perform such a rhythm, a drummer would have to feel how the subdivision sizes change and vary the subdivision flow appropriately. 

It takes a great deal of practice to internalize this feeling and make the rhythm performance flow. Fortunately, computer software that can perform and animate this notation can ease the labor of gaining intuition that allows one to pre-hear and perform this type of pattern, where the subdivision count varies within a pattern.

**It's possible to generalize the idea of changing the flow of subdivisions within a rhythm across other boundaries within a pattern.**

Instead of changing subdivision flow only at a beat boundary, it's possible to slow down or speed up across the span of several beats or across the time of a single subdivision or group of subdivisions within a rhythm. 

The Play Rhythm language can describe these kinds of rhythm variations. 

By writing an integer count of beats in front of square bracket pair, and then writing the specification of a single or multi-beat pattern within the brackets, the bracketed pattern can be stretched or shrunk to fit in the time of the specified number of beats in the rhythm.

For example

- [4[11-1111-111]-011-101](http://www.songtrellis.com/playRhythm?bpm=50&rhythm=4[11-1111-111]-011-101) (click link to perform)

would cause the three beat pattern 11-1111-111 to be stretched uniformly to fit within the time of four beats of the given six beat pattern. 

If the prefixed beat count is omitted from a bracketed specification, that tells the Play Rhythm service to squeeze whatever pattern is written between the brackets within the time of a single beat of the rhythm. 

The rhythm 
- [011-[11-1111-111]-101](http://www.songtrellis.com/playRhythm?bpm=50&rhythm=011-[11-1111-111]-101) (click link to perform)

compresses the 11-1111-111 pattern so that it entirely plays within the time of the second beat of the rhythm.

There is an ambiguity in rhythm descriptions between yiewing a '1' symbol as a generic rhythm hit spec and treating it as a digit within an integer beat count that precedes a square bracketed rhythm spec. When a '1' or '0' functions as a digit within a bracketed pattern beat count, we prefix that beat count with a ^ (care) symbol to show that we are using the written integer as a beat count. 

**We can audition different kinds of polyrhythmic rhythm feelings where subdivisions within the rhythm flow independently from the rhythms beat sequence, by using bracketed specifications.**


The spec

- [4[1111111]](http://www.songtrellis.com/playRhythm?bpm=60&rhythm=4[1111111]) (click link to perform)

would cause a septuplet (seven evenly spaced hits) to be performed while four beats of the rhythm tick past. 

Similarly, the spec

- [3[11111]](http://www.songtrellis.com/playRhythm?bpm=60&rhythm=3[11111]) (click link to perform)

would stretch 5 equally spaced hits across a cycle of three beats of the rhythm

**To stretch a pattern over some count of subdivisions within a beat of a rhythm, it's only necessary to write an underscore character followed by some integer number of subdivisions followed by a bracketed pattern.**

In this complicated rhythm

- [_2[111]11-111](http://www.songtrellis.com/playRhythm?rhythm=_2[111]11-111&bpm=60&sound1=1&fAnimateRhythm=1&fClickTrack=1) (click link to perform)

a triplet is stretched over the first two of the four subdivisions of the first beat of the rhythm pattern.

**Play Multi-voice Rhythms**

To play a rhythm ensemble consisting of any number of rhythm parts it is only necessary to place a comma delimiter between each of the separate rhythm specifications for the parts.

For example, the notation

- [rhythm=B\*\*O-O\*\*\*-B\*\*O-O\*\*\*-B\*\*O-O\*\*B-\*B\*O-O\*\*\*,BBB\*-OOOB-\*B\*O-\*OO\*-BBB\*-OOOB-\*B\*O-OO\*S,S\*S\*-OO\*S-\*S\*S-OO\*\*-S\*S\*-OO\*S-\*S\*S-OO\*\*](http://www.songtrellis.com/playRhythm?rhythm=B**O-O***-B**O-O***-B**O-O**B-*B*O-O***,BBB*-OOOB-*B*O-*OO*-BBB*-OOOB-*B*O-OO*S,S*S*-OO*S-*S*S-OOO*-S*S*-OO*S-*S*S-OOO*&bpm=60&sound1=1&fAnimateRhythm=1&fClickTrack=1) (click link to perform)

performs a three part samba rhythm.

If the number of beats and subdivisions of beats matches for each of the rhythm patterns of an ensemble rhythm, when the rhythm request is sent to Play Rhythm, that service will immediately perform the rhythm and animate each voice in synchrony with the rhythm track played. 

If there is a mismatch in beat or subdivision count in the rhythm, Play Rhythm will not be able to adequately animate that rhythm combination, and because of that will not automatically play the rhythm track that it generates. Instead the user will have to press the Play Rhythm button on the web page to hear the generated music. 

**Additive representation of rhythms**

Any rhythm consisting of a sequence of equal duration subdivisions can be described as a sequence of groups, which consist of an initial hit taken together with any rest subdivisions that follow that hit. Any such group can be described by its group size. The total partition of the rhythm into its constituent groups can be recorded as a multi-term sum of integers, where each term records the size of its respective group. 

Equivalently, the sequence of groups that partition the rhythm can be recorded as a vector of group sizes which records the sizes of the groups that are encountered as the rhythm is performed from its first subdivision until its last.

It's extremely easy to translate either the sum or vector representation of the group sequence into the actual pattern of hits of the rhythm, by counting from 1 up to the group size, for each group in the sequence, and making a drum hit whenever the word 'one' is pronounced during the counting operation. 

If the partitioning of the rhythm is 3+3+2+2+4+2, a verbal translation of the pattern into the phrase

**One**-Two-Three-**One**-Two-Three-**One**-Two-**One**-Two-**One**-Two-Three-Four-**One**-Two

with every 'One' in the sequence emphasized, specifies exactly where in the rhythm pattern hits should be made.

When a rhythm is described additively, its additive partitioning is always recorded within a numbered bracket, which records the number of beats the partitioning is stretched over.
 
Example: 
- **[rhythm=6[2+3+3+3+2+3+2+4+2]](http://www.songtrellis.com/playRhythm?bpm=96&rhythm=6[2+3+3+3+2+3+2+4+2])**

describes a rhythm of 24 equally spaced subdivisions stretched over 6 beats. 

Example:

- **[rhythm=4[7+1+6+2+5+3+4+4]](http://www.songtrellis.com/playRhythm?bpm=84&rhythm=4[7+1+6+2+5+3+4+4])**
describes a rhythm of 32 equally spaced subdivisions stretched over 4 beats. 

  