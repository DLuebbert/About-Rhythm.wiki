This WIKI will document what I know about notating rhythms, inventing new rhythms, learning and performing rhythms, and composing music using a rhythm vocabulary.

Several years ago I wanted to demonstrate rhythm examples by means of my [SongTrellis website](http://www.songtrellis.com), so that I could create a [compendium of rhythms](http://www.songtrellis.com/rhythmRegister/RhythmClassifications.html) there. 

I found that I needed to craft a rhythm description language to notate rhythms and create a corresponding  Play Rhythm service that can perform notated rhythms that are submitted to the service. 

My requirements for the rhythm language:

  1) Rhythm descriptions needed to be in a form that could be passed as a parameter of the URLs that the playRhythm service responded to.

  2) The atomic symbols used in the language would be the usual alphanumeric symbols that hand drummers already use when they create hand drummers box notation to describe a rhythm. These symbols correspond to the different kinds of percussion sounds that drummers can produce during one hit of the rhythm.

   The hit symbols that needed to be used were B for Bass, O for Tone, S for Slap, M for Muffled tone, H for Heel, T for Toe or Touch, SO for Stick strike near the rim of a drum that produces a Tone, SS for Stick striking the Side hardware or shell of a drum, r for rim strike with single finger, plus a number of additional symbols, X for a generic undifferentiated hit like a bell or cymbal stroke. 

In the usual box notation, the * symbol was used to mark the instants in a rhythm where no sound is produced.  

  3) I also wanted to express rhythms in an abstract form that expressed a rhythm as pattern of drum hits that produced sounds and rests, which passed without making sounds.

    For this abstract form of rhythm description, I wanted to use '1' to represent a rhythm hit and '0' to represent an instant of silence or rest.

 4) In the usual hand drummer's box notation, an unpunctuated line of boxes placed in a line from left to right represented a sequence of equally measured durations, the beginnings of which marked instants at which a drummer performing a rhythm would produce a drum sound or remain silent.
     

