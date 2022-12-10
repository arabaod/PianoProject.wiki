# Overview
Project by Bukunmi Araba and Marie Burgett

The Piano Project is a simple project that takes inputs to form a 7-note piano and plays the song "Rudolph, the Red-Nosed Reindeer."  

## The Problem/Background
While working the Cyclone IV - Altera DE2-115 Development and Education Board - Terasic, we noticed it was fairly simple to program hardware but not sounds. Also, we needed to find a way to figure out how to encode music to be played either on the board or on-chip memory.

Sound is fundamentally made by vibrational waves with different frequencies that we identify as pitches. The higher the frequency, the higher the pitch. We needed to figure out how to turn on and off a signal at different speeds and how to help the board know which note to play at what time and for what duration.

There are audio jacks on the board that can be used with the Wolfson WM8731 IC to change analog audio to digital samples, which you can use to facilitate this process. However, we used an extra mini breadboard, one Arduino piezo buzzer, seven current limiting resistors (1000 ohms), and seven other piezo buzzers to simulate the keyboard experience and to avoid using a headphone jack.

![GitHubMainPhoto](https://user-images.githubusercontent.com/89606106/206828430-36f1d943-015e-471e-9581-e154d2cbcac8.png)

## Design Description and Borrowed Elements
The Rudolph song is not our own and comes from [fpga4fun.com](https://www.fpga4fun.com/MusicBox.html), the Music Box project. Here, we could deduce how to produce an oscillating signal at a specific frequency. We divide the frequency of the 50 MHz clock on the DE2-115 board by the frequency of each note and again divided it by 2 to keep a 50% duty cycle. This is the frame for the `soundA.v`, `soundB.v`, `soundC.v`, `soundD.v`, `soundE.v`, `soundF.v`, and `soundG.v` files that play each note. The piano plays A, B, C, D, E, F, and G. In musical terms, our notes start at A3 and go up. Each note is mapped to a switch using a finite-state machine (FSM) so that as long as the switch is activated, the corresponding LED lights and the corresponding note are played through a piezo buzzer. The switches allow for chords to be played. Every time a note is played, the default message "PLAy A nOtE" disappears on the seven-segment LEDs. The message also disappears during the song playback.

The `music.v` file uses the `tone` register to encode a note. Two raised to the eighth power equals 256 possibilities, meaning 256 notes which is enough to make a decent melody. Precalculated values from a look-up table were used for the frequencies of each note. We made the `tone` register 31 bits, but we only pulled the most significant eight. These 8 bits serve as the address for the ROM and play the `fullnote`. As the 8 bits go through each combination, the `fullnote` changes. If an octave change (same pitch but higher or lower frequency) is needed, we only need to multiply the frequency by 2. In Western music, the octave is split into 12 notes - seven white notes and five black keys on a piano or keyboard. The `divide_by12` module (courtesy of [fpga4fun.com](https://www.fpga4fun.com/MusicBox3.html)) takes the `fullnote` and divides it by 12, which gives the octave. Depending on how many octaves you would like to access in the melody you choose, you can change the number of bits in the `octave` wire. With 256 notes possible and 12 notes per octave, we have a little more than 21 octaves. That's too much! For our purposes, we cut it down to  5 octaves which can be covered by 3 bits.

The `divide_by12` module also takes the 6 bits of the note encoding and divides it by 12, leaving a 3-bit quotient and 4 bits in the remainder. The quotient becomes the octave divider, and the remainder becomes the note. To play the note, the register `counter_note` starts at whichever clock divider value is needed to play the note and decreases until 0, which triggers `counter_octave` to be set to the octave divider and counts down as well. When both counters hit 0, the speaker prepares for the next note after playing the previous note during the countdowns.

Lastly, the 8 bits of the `tone` variable are increased for every note to go through the different notes in the `musicROM.v` file and the Rudolph. Because the file was originally clocked for 25 MHz, pitch and speed are affected.

To connect the DE2-115 to the breadboard, we connected jumper cables to the speakers' general input/output pins (GPIO).

## How To Play The Piano
To operate this project, `piano.v` contains the top design module and should be compiled accordingly. SW0 should be turned on, and then the default message will repeatedly show until a switch for a piano key is turned on or the playback button (KEY2) is pressed. If a switch mapped to a note is on, there is no message, and the sound will play. Multiple switches and notes can be played at once. To hear the playback clearly, all piano switches must be turned off. Once the playback starts, the seven-segment display will show "PLAy" and "dOnE" when the playback is finished. The button can be pressed again at any time to hear the tune from the beginning. To turn everything off, switch SW0 back to 0. Currently, the piano keys are set to SW17, SW16, SW15, SW14, SW13, SW12, and SW11.

## Results
The piezo buzzers have different volumes when the piano notes are played and sometimes may not ring. We suspected there may have been a current overload from too much testing. The problems did not get better as we added the 1000 ohm resistors. We suspected that our buzzers were faulty. Due to our Quartus IDE compilation, we used 960 total logic elements, 479 registers, and 2,048 memory bits.

## Improvements We Could Have Made
We would have used only Arduino piezo buzzers because of their high-quality sound. Our other buzzers were originally meant to be alarms and had very harsh sounds. Using the board's Wolfram chip would have saved some space, added portability to our design, and added clarity to our audio signals.

## Conclusion
Our Project takes inputs to form a 7-note piano and plays the "Rudolph, the Red-Nosed Reindeer" song. The user can turn on switch SW0, which will display the default messages for the piano notes and playback. The piano keys are currently set to SW17, SW16, SW15, SW14, SW13, SW12, and SW11 and play the notes A, B, C, D, E, F, and G, respectively. KEY2 is currently set as the playback button and will play the Rudolph song when pressed. To provide visual feedback to the user, LEDs will turn on when the notes or playback are playing. In this wiki we have discussed the background, design description, how to play the piano, results, and possible improvements we could have made.

## References
https://www.fpga4fun.com/MusicBox.html

This is the reference we got the `musicROM.v` and `divide_by12.v` modules from. Two sections of code in `music.v` are also from this source. We made comments in the code that highlight these specific sections.