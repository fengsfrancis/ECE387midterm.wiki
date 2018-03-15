**Introduction** 
For this midterm project, the goal is to make a music player by using the Arduino Uno Board. General Arduino board has a lot of pins free that can build simple music player in a fast and easy way. Because the Arduino community has already created some audio libraries, it can help users to develop the audio player project much easier and more efficient.

**Purpose**
To play the music by using the Arduino, it need to store the audio files in the .wav format in the SD card reader module. Use two push buttons to change the track and start or pause the audio files respectively, press again to change track to the next song. The Arduino music player plays the music by the order.

**Function**
* Playing an audio file (previously stored in Wav format inside the SD card module)
* Pause an audio file (simply call the function .pause)
* Forwarding and rewinding an audio (play a song at a particular time or forward/rewind with some additional programming)
* Setting the quality of the audio (two qualities to play the music, play as normal mode the other to play with 2X oversampling)
* Setting the volume of the audio (increase/decrease the sound you can increase/decrease the voltage provided to this pin)

**Main Equipment**
1. Arduino UNO
2. SD Card 
3. SD card reader module
4. LM386 Audio Amplifier
5. 2 10uf Capacitor 
6. 2 100uf Capacitor 
7. 1K,10K Resistors
8. 2 Push buttons 

**Problems/challenge**
1. Exits noise: With the music plying the, the noise from the circuit and and speaker always exist through the music.
2. Limitation:  LM386 circuit is only for the speaker. For other Arduino
3. The whole circuit connection often loose contacts




