By Shuhan Feng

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

**Design**

For playing the audio files in Arduino Uno from the SD card, first it need to convert to WAV format. Arduino Board can play the audio file in a specific format by using the online convert websites to convert any audio file on the computer into that specific WAV file. https://audio.online-convert.com/convert-to-wav
Then interface a SD card module with Arduino. The Arduino and SD card communicate by using the SPI communication protocol. The Module is interfaced with the SPI pins of the Arduino with specific pins.
Follow the circuit diagram to do the connection and program the code.

**How does it work**

Through the test, the speaker can play the music. 
The noise after pressing push button was loud.
During the demo, the connection has problem with the SD card reading. 

**Problems/challenge**
1. Exits noise: With the music playing, the noise from the circuit and speaker always exist through the music playing. Because of the loosing contacts between the wiring interface, from the SD card reader module to the Uno board, the wiring on bread board and the speaker, the sound is not feel much comfortable. And the LM386 audio amplifier sometimes cannot do the noise cancelation. 
2. Limitation:  The gain of the LM386 cannot be controlled well. LM386 are power amplifiers designed for use in low voltage consumer applications. Gains between 20 and 200 need to be realized by adding a selected resistor in series with the same 10uF capacitor.
3. The whole circuit connection often loose contacts

**Known Issues**

The noise exists.
The connection has problem with SD card reading. 
The wiring sometimes loose contacts.

**Conclusion**

The Arduino music player also can be up the creativity to make a speaking clock, voice assistant, talking robot, voice alert security system and much more. Widely using of Arduino is one of the reason that users like to do the project or creation. 

**Reference**

LM386 Low Voltage Audio Power Amplifiers. (n.d.). Retrieved March 15, 2018, from https://www.digikey.com/en/product-highlight/t/texas-instruments/lm386-low-voltage-audio-power-amplifiers
Raj, B. (n.d.). Simple Arduino Audio Player and Amplifier with LM386. Retrieved March 16, 2018, from https://circuitdigest.com/microcontroller-projects/arduino-audio-music-player


