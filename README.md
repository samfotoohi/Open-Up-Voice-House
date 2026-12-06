# Open-Up-Voice-House
Open up is a modeled paper maché house that opens up only for its three residents. It not only detects the key phrase, but can also decipher between **who** is speaking. When Victor, Sam or Emmett says "hello house, open up", a white LED lights and a fan runs for 10 seconds. Anyone else makes a red LED flash three times.
The device has two parts connected by one USB cable:

1. A Raspberry Pi with a USB microphone which listens, recognizes who is speaking, and sends a one-letter command.
2. Arduino Uno which reads that letter and drives the white LED, the red LED and the DC motor that turns the fan.

The Pi recognizes the speaker by their voice itself, not the words. Each clip of speech becomes a 192-number "voiceprint", and a classifier trained on our own recordings decides whose voice it is. If the classifier is less than 75-80% confident depending on the speaker, the speaker is treated as unknown. The percentage is determined through many trials for each speaker.

Built for ECE 5 by Victor, Sam, and Emmett.
