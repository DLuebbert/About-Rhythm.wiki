Several years ago I wanted to be able to rapidly and accurately create rhythm examples that could be performed and animated on web pages of my [SongTrellis website](http://www.songtrellis.com). 

I intended to use that capability to create a [compendium of rhythms](http://www.songtrellis.com/rhythmRegister/RhythmClassifications.html) for the site. 

To satisfy that desire, I felt that I could craft a rhythm description language capable of notating  rhythms that I would like to study and and then create a corresponding  Play Rhythm service for SongTrellis that could perform rhythms that are notated using that language. 

I started my design by translating informal notations that I learned during my years of hand drum study into a computer parsable form and then extended those notational ideas to produce the language that I required. 

My rhythm language requirements:

 **1) Rhythm descriptions needed to be written in a form that could be passed as a parameter as part of the URLs that the playRhythm service responded to.**

playRhythm URLs could be emailed or posted as links on web pages to share or publicize a rhythm. 

  **2) The atomic symbols used in the language would be the usual alphanumeric symbols that hand drummers already use when they create hand drummers box notation to describe a rhythm (B,O,S,M,H,T,X,So,Ss,r and *).** 

These symbols correspond to the different kinds of percussion sounds that drummers can produce during one hit of a rhythm.

   The hit symbols that needed to be used were B for Bass (striking the center of drum with flattened hand to produce its lowest pitch), O for Tone (striking the rim of the drum with lined up fingers to produce a ringing edge of drum tone), S for Slap, M for Muffled tone, H for Heel, T for Toe or Touch, So for Stick strike near the rim of a drum that produces a louder Tone, Ss for Stick striking the Side hardware or shell of a drum, r for rim strike with single finger,  X for a generic undifferentiated hit like a bell or cymbal stroke, plus a number of additional symbols. 

In the usual box notation, the * symbol was used to mark the instants in a rhythm where no sound is produced (a rest).  

  **3) The '1' symbol would be used to specify a generic, undifferentiated drum sound, and the '0' (zero) symbol would be used as a synonym for a rest specification.**

I had a need to express rhythms in a less specific, abstract form that expressed a rhythm as a sequence of drum hits and rests, in order to obscure the specification of the rhythm as a particular sound sequence realized by specific hand actions. I wanted to be able to represent a rhythm as a pattern of activity and rest, rather than as a specific sequence of hand and arm motions. 

 During my studies I had recognized that some of the rhythms I was learning were orchestrated differently but used the same patterns of hits and rests as some that I had already learned and that they shared an identical underlying rhythmic feeling. I realized that many different rhythm orchestrations could be perceived as a single rhythm idea that could be dressed in a varied clothing of drum sounds.

  Knowing this, when I practiced a rhythm I would focus first on learning to follow the pattern of activity and rest of a rhythm, by playing it using  only a single drum sound, and then later learn to produce the specific sounds of the rhythm performance after I had mastered and memorized its underlying pattern. 

  Rather than having to learn and distinguish N different rhythms that sounded nearly the same, I could instead pay attention first to their common rhythm sensation, and then learn how to decorate that using different selections and combinations of drum sounds to produce the different variations of that idea.  

  For this abstract form of rhythm description, which I called a **rhythm signature**, I decided to use a 1 symbol to represent any of the hits of a rhythm  and  a 0 symbol to represent a rhythm's rests.

 It's easy to write software that computes the signature of a particular rhythm orchestration and uses that signature to identify other orchestrations that might already be recorded that decorate a common  idea in a different way.

**4) Unpunctuated strings of atomic symbols would be interpreted as a sequence of equally subdivided durations that mark an interval in which a specified drum hit or rest is performed.**

In the usual hand drummer's box notation, an unpunctuated line of boxes placed in a line from left to right represented a sequence of equally measured durations, the beginnings of which marked instants at which a drummer performing a rhythm would produce a specified drum sound or remain silent. Filling a square with a '*' symbol (o a '0' for my rhythm signature extension) meant that the rhythm rested for that slice of time. Any other non-zero, non-star symbol placed in a square represented a rhythm sound to play for that time slice. 

In my rhythm specifications,  a string like OOSBS

would produce the box notation

| O | O | S | B | S |

a five subdivision sequence of hits or rests

and  101010

would specify the box notation

| X | * | X | * | X | * |

a six subdivision pattern. (The X in the box notation produced translates a 1 specification as 'make a generic hit' and a 0 as 'rest for this subdivision of the pattern's duration').

**5) Beat boundaries would be marked by the hyphen symbol, '-'. Symbols listed between hyphens would show how a particular beat of a rhythm is subdivided, and show what sounds or rests should be played for each subdivision**

 The usual hand drummer's notation would add punctuation to a string of box notation squares to mark the boundaries of beats within a rhythm. Most rhythms with African heritage can be described as a sequence of beats each of which is subdivided into a certain chosen fixed count of subdivisions. In many of the rhythms played in Africa, the beats of the rhythm are uniformly subdivided into either four or three equal duration time slices. 

In hand drummer's box notation, an ascending beat sequence number, counting up from 1, would be placed above a box notation square every 4 or 3 squares depending on the subdivision scheme that was in effect for the rhythm. 

In my translation of this idea, hyphens are inserted in symbol strings to mark the bounds of each beat of a rhythm pattern.

The rhythm  pattern string 100-010-001-000, for example, would specify the box notation arrangement



| 1 |   |   | 2 |   |   | 3 |   |   | 4 |   |   |

| X | * | * | * | X | * | * | * | X | * | * | * |

which tells the drummer to make a sound every fourth square.

**6) Multi-beat rhythm patterns can be scaled down to fit within the time of a single beat by square bracketing them

Example: SOOB-[BOB-BOOB]-BB0 specifies a three beat pattern. The first beat is subdivided 4 times. The second beat is subdivided into two equal parts, the first half which is subdivided 3 times and the second half is subdivided 4 times. The third beat is subdivided 3 times.

**6) Multi-beat patterns would be scaled  to fit over the duration of any number of beats by placing a positive integer value in front of the left bracket. That integer specifies the number of beats over which to stretch the pattern**

Example: SOOB-3[BOB-BOOB]-BB0 specifies a five beat pattern. The bracketed pattern is to be stretched over beats two, three and four of the rhythm, with the first half of that duration subdivided three times to play the hit sequence BOB and the second half of the three beat duration subdivided four times to play the hit sequence BOOB.

**7) A bracketed symbol string within a beat would scale the bracketed pattern down to play within the duration of a single hit of the pattern outside of the brackets**

Example:
 1[111-11]-011

 would scale the bracketed pattern 111-11 to play within the time of the second half of the first beat of the larger pattern 

**8) Bracketed rhythm patterns within a beat would be scaled to fit within the duration of more than one hit of in a rhythm by preceding the left bracket with an integer value that specifies the number of beat subdivisions over which the pattern should be stretched.**

Example:

  1_4[111-11]-011

The first beat of this pattern would be subdivided five times and the pattern 111-11 would be stretched to bit within the time of the second through fifth subdivisions of beat 1, with a 1 hit to be played within the first subdivision of the beat. 