AudioPlayerPackage Documentation:

The AudioPlayerPackage consists of three central components: the AudioPlayer, Metronome, and the Autoplayer. The way we preview these for development 
is using the Soundboard component, which is mostly a container to facilitate communication between the components as needed for certain functionality.

Components:

	AudioPlayer:
		
		 #talk about properties of the class and its construction here before api exposed methods
		
		The AudioPlayer has the main responsibility of receiving calls to actually play sound samples, and playing them. It is constructed with
		the help of the audio-builder helper file. The audio-builder fills the dictionaries (passed by ref.) of the AudioPlayer with PlayerWrappers,
		for each note of each instrument. The fully constructed dictionaries are organized by instrument, and then by that instrument's file structure
		in the static resources.
		
		methods:
			
			playPianoInteger(i : int, duration : int):
				Plays a single note on the piano, with 0 being the lowest note. Duration is optional, but will specify a number of metronome-ticks
				after which to terminate the sound, rather than letting it ring out own its own.
				
			playPiano(playerNote : AudioPlayerNote, duration : int):
				Plays a single note on the piano, that note specified by the AudioPlayerNote passed to it. Duration is optional, but will specify a number of metronome-ticks
				after which to terminate the sound, rather than letting it ring out own its own.
				
			playGuitar(string_name : string, fret : int, duration : int):
				Plays a single note on the guitar, by combination of a string and fret. Duration is optional, but will specify a number of metronome-ticks
				after which to terminate the sound, rather than letting it ring out own its own.
				
			playBass(string_name : string, fret : int, duration : int):
				Plays a single note on the bass, by combination of a string and fret. Duration is optional, but will specify a number of metronome-ticks
				after which to terminate the sound, rather than letting it ring out own its own.
			
			tickCallback(tickVolume : float):
				Gets called every time the Metronome ticks a main tick (not sub-tick), and should not be called manually. This happens if the Metronome 
				tick event is caught in a container such as Soundboard and routed down to call tickCallback.
			
		