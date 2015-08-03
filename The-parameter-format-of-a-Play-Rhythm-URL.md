The Play Rhythm service is accessed by using a web browser to submit the URL http://www.songtrellis.com/playRhythm.

When a PlayRhythm URL is submitted without parameters, the service creates a new rhythm using a random process. It also sets other performance parameter values for the rhythm, if it is able to perform and animate the rhythm.

On response, the URL used to generate the web page and performance for the new rhythm will be loaded into the web browser with appropriate parameters set. The page that loads will present the drummers box notation for the rhythm and a parallel image that shows the rhythm using normal music notation. 

If a MIDI plugin is installed for the browser, the page will perform the rhythm and animate in synchrony with the rhythm performance. 

The **rhythm=** parameter in a URL describes the rhythm to be performed using the SongTrellis Rhythm Description language.

Example: rhythm=101-111-010-000   or
         rhythm=O*S-OBO-*S*-***

The **bpm=** parameter sets the tempo of the rhythm performance. The bpm parameter value can be an integer value within the range 1 to 999 or a floating point value within the range 1.0000 to 999.9999

Example: bpm=72

will perform the rhythm using a tempo of 72 beats per minute

Example: bpm=121.2761

will perform the rhythm using a tempo so that 121.2761 beats of the rhythm are performed within a one minute interval.

If a bpm= parameter is not included when a rhythm= value is set, Play Rhythm will perform the rhythm at 120 bpm. 

The **fClickTrack=" parameter determines whether a click track will be added to the rhythm performance to mark the beat sequence of the rhythm using a woodblock sound. 

When fClickTrack=1, the rhythm track will be generated with a click track to mark the beat.
When fClickTrack=0, a click track will be omitted.

The **pulse=** parameter sets the duration that will be used to represent the beat when sheet music and the MIDI performance are generated for the rhythm that's to be presented. It's value can be any rational integer with a numerator of 1.

pulse=1/4 sets the beat pulse for the rhythm sheet music generated using quarter note duration

pulse=1/8 sets the beat pulse to eighth note duration

pulse=1/16 sets the beat pulse to sixteenth note duration

The combination of voices that will sound within the generated rhythm performance can be controlled by including a set of sound1=, sound2=, sound3= ... soundN= parameters, in 1-to-1 correspondence with the number of voices used in the rhythm. 

When the value of one of these sound rhythms is set to 0, the corresponding rhythm voice will be muted in the performance that Play Rhythm generates. When the sound parameter value is set to 1, the corresponding rhythm voice will be allowed to sound in the generated performance.

Example:

sound1=0  

will mute the playback of the first rhythm voice of the rhythm ensemble

sound3=1

will allow the playback of the third rhythm voice to sound


 