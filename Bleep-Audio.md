My additions to the audio library.  
  
Install with this zip.  
Examples of all of them can be found here.
   
### Tape delay - `AudioEffectTapeDelay`  
Interpolated read head allows for tape like response.    
CV input for length control.  
One output.   
`begin(delayline, max_len, dly_len, redux, lerp)`  
delayline - a `short` array to be used for the delay
max_len - length of array    
dly_len - starting delay length. 1 is the shortest, max_len is the longest  
redux - rate reduction of sample rate. Whole numbers only. A value of 1 would reduce the sample rate by half, making it twice as long but at only 22kHz  
lerp - Speed of play head interpolation to desired delay length. 0 Is fastest. Whole numbers only.  
`length()` - set delay length in samples, 0 to `max_len.  
`sampleRate()` set redux/sample rate  
`length_no_lerp()` - set length without interpolating to it.   
    
### Better envelope - `AudioEffectEnvelopeAdjustable`
Envelope with shape adjustable stages, from logarithmic to exponential. 
`shape(float)` controls the shape of attack, decay and release. -1.0 is a sharp exponential curve, 1.0 is very log. The shape of each stage can also be adjusted individually with `attackShape(float)`, `decayShape(float)` and `releaseShape(float)`.   
Lengths of the envelope stages and amplitude of sustain is unaffected by shape change.      
`envelope1.trigger()` works like a standard slope generator. Triggering it will produce the attack and decay stages and then end. N oneed to end the note.     
   
RAM sampler - `MemSampler`   
Sample to an array or playback one you've created from a WAV file (more on this later).  
Can also be used as a granular effect. 
`begin(sample bank, length)` - Bank should be an `unsigned int`, length is the size of the array. You start with an empty array and record to it.  
`frequency(float freq)` - Speed ratio. 1 is normal, .5 is half, 2 is double.  
`start_location(loc)` - Where to start playing the bank in samples, as in which place in the array. 0 by default.     
`play_length(len)` -  How long to play in samples before stopping or looping. Max length by default.   
`loop(enable)` - set to 1 to loop. 0 by default.   
`play()` - Start playing based on `start_location` and `play_length`   
`record()` - Start recording to the array.  
`stop()` - Stop playing or recording.  
`current_location()` - Returns the current location in samples.   
`reverse(enable)` - Set to 1 to play backwards.   