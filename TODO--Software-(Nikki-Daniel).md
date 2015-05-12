DONE-	Reduce from 12 LED/relays back to 10
-	Update per-song LED/relay array to per multiples notes to be assigned to each LED/relay (in case user song has more than 10 notes or they only want to use 2-3 lights for some reason).
DONE-	Make a structure data type to contain all songs with their corresponding metadata (bpm, song name, per-led/relay array, number of notes) to permit another function that can play any songs loaded.   
-	Investigate how many songs can be loaded in RAM and whether some should be loaded into ROM (flash) instead (use const).
DONE-	Update main song player to play all songs, one after the other.
will leave-	Remove the use of pin 13 so that Teensy built-In LED doesn’t light.WARE
-       Make song output go to 2 channels so each speaker can be driven independently