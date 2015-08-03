The Play Rhythm service is accessed by using a web browser to submit the URL http://www.songtrellis.com/playRhythm.

When a PlayRhythm URL is submitted without parameters, the service creates a new rhythm using a random process. It also sets other performance parameter values for the rhythm, if it is able to perform and animate the rhythm.

On response, the URL used to generate the web page and performance for the new rhythm will be loaded into the web browser with appropriate parameters set. The page that loads will present the drummers box notation for the rhythm and a parallel image that shows the rhythm using normal music notation. 

If a MIDI plugin is installed for the browser, the page will perform the rhythm and animate in synchrony with the rhythm performance. 

The **rhythm=** parameter in a URL describes the rhythm to be performed using the SongTrellis Rhythm Description language.

Example: rhythm=101-111-010-000 
  
      will perform the 101-111-010-000 rhythm

Example: rhythm=O\*S-OBO-\*S\*-\*\*\* 

      will notate and play the rhythm specified by the notation 
      string 'O*S-OBO-*S*-***'

Example: **rhythm=1010-0101,0001-1000**

      will notate and play the two beat rhythm 1010-0101 and the
      two beat rhythm 0001-1000 in synchrony as a rhythm ensemble

The **bpm=** parameter sets the tempo of the rhythm performance. The bpm parameter value can be an integer value within the range 1 to 999 or a floating point value within the range 1.0000 to 999.9999

Example: **bpm=72**

will perform the rhythm using a tempo of 72 beats per minute

Example: **bpm=121.2761**

will perform the rhythm using a tempo so that 121.2761 beats of the rhythm are performed within a one minute interval.

If a **bpm=** parameter is not included when a rhythm= value is set, Play Rhythm will perform the rhythm at 120 bpm. 

The **fClickTrack=" parameter determines whether a click track will be added to the rhythm performance to mark the beat sequence of the rhythm using a woodblock sound. 

When fClickTrack=1, the rhythm track will be generated with a click track to mark the beat.
When fClickTrack=0, a click track will be omitted.

The **pulse=** parameter sets the duration that will be used to represent the beat when sheet music and the MIDI performance are generated for the rhythm that's to be presented. It's value can be any rational integer with a numerator of 1.

pulse=1/4 sets the beat pulse for the rhythm sheet music generated using quarter note duration

pulse=1/8 sets the beat pulse to eighth note duration

pulse=1/16 sets the beat pulse to sixteenth note duration

The combination of voices that will sound within the generated rhythm performance can be controlled by including a set of **sound1=, sound2=, sound3= ... soundN=** parameters, in 1-to-1 correspondence with the number of voices used in the rhythm. 

When the value of one of these sound rhythms is set to 0, the corresponding rhythm voice will be muted in the performance that Play Rhythm generates. When the sound parameter value is set to 1, the corresponding rhythm voice will be allowed to sound in the generated performance.

Example:

sound1=0  

will mute the playback of the first rhythm voice of the rhythm ensemble

sound3=1

will allow the playback of the third rhythm voice to sound

When a **&display** parameter is added to a URL, the rhythm web page is displayed without sound player controls being shown and without including buttons which would allow it to be added to the SongTrellis site's Rhythm Web repository. Including a display parm, neatens the web page so that it may be printed.

A **reps=** parameter setting controls how many repetitions of the rhythm will be included in the MIDI performance that is generated for the rhythm.

**reps=4** is the default repetition setting that will be assumed if the parameter is not included in the playRhythm URL.

**reps=1** would cause a MIDI sequence to be generated which performs the rhythm a single time. 

A set of parameters **inst1=, inst2=, inst3=** etc. can be included in the URL to control the MIDI instrument sound that will be used to play any sound symbol used in its corresponding rhythm pattern.

The format of **inst=** parameter values is complex. 

The parameter value consists of a comma delimited list of declarations for each drum sound symbol whose performance is being altered from its default value. 

Each drum sound declaration consists of the drum sound symbol followed by a colon, followed by a parenthesized set of drum sound sub parameters.

Example inst= parameter: 

**inst2=O:(inst:16384,vol:96,pan:64,2,db),S:(inst:84,vol:110,pan:1,3,g),B:(inst:16384,vol:127,pan:127,2,e)**

This parameter is used to change the default instrument performance settings for the **O**,**S**, and **B** drum symbols that may be used within the rhythm declaration for rhythm #2 within the rhythm ensemble

The **inst:** subparameter value is an integer that selects the MIDI instrument that will be used to perform the rhythm. In this example, the inst setting for the 'O' drum sound symbol will be 16384

The **vol:** subparameter value, an integer that may vary from 0 to 127, determines the relative volume of that drum sound within the rhythm performance. 

In this example, the volume of the S symbol will be set to 110, which will result in that symbol playing at a little less than maximum volume.

The **pan:** subparameter value,  an integer that may range from 1 to 127, determines the location position of the instrumental sound that will be played within the sound field of the generated MIDI sequence for the rhythm. 

A pan: setting of 64 will place the specified drum sound in the center of the performance stereo sound field. A pan: setting of 1 will place the drum sound in the far left of the performance stereo sound field. A pan setting of 127 will place the drum sound in the far right of the performance stereo sound field.

The 127 pan setting for the B sound will cause that pitch to be placed in the far right of the stereo image of the rhythm performance.

An octave number followed by a comma followed by a pitch name identifies the pitch of the chosen instrument that will be used to perform that drum sound in that voice of the rhythm ensemble.

In this example, the 'O' sound will be played using a db pitch in the second octave of the chosen instrument, the 'S' sound will be played using a g pitch in the third octave. and the 'B' sound will be played using the e pitch of the second octave.

A **stronghand=** parameter will allow one to describe the accentuation pattern for a rhythm that will be included in the rhythm box notation for each voice of the rhythm. Those hits in a rhythm that are to be performed by a players stronger hand, will be displayed with an underline at the bottom of their box.

The stronghand= parameter value for a single voice rhythm consists of a comma delimited list of hit positions within the rhythm part that should be underlined to indicate drum hits that should be performed by the drummer's stronger hand.

Example: 

**stronghand=1,3,4,7**

would specify that the first, third, fourth, and seventh drum hits that sound within that rhythm voice should be underlined in the box notation display for that single voice rhythm. 

When a multi-voice ensemble rhythm is to be performed, semi-colon delimited part lists are added to the parameter to describe the accentuation of each part in the rhythm.

Example:

**stronghand=1,3,4,7;;2,4,5**

would describe the accentuation of a three part rhythm. The stronghand underline will be drawn for hits 1,3,4 and 7 of the first part, no stronghold accentuation would be used for the second part, and hits 2,4 and 5 of the third part will be underlined to show its accentuation pattern. 









 