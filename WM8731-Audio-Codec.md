Once the sound card is built, appropriate drivers and device tree overlay's need to be installed, or the EEPROM needs to be flashed (again, details can be found [here](https://github.com/skiselev/i2s_audio_phat).

The settings for required for alsamixer can be difficult to find, so they are shown below, to launch, type 'aslamixer' into the command line. The card name should appear in the top left (snd_rpi_proto). Then you can use standard alsamixer commands to record and play audio.

![ALSA](https://github.com/Dan-escu/ONDA/blob/master/Documents/alsamixer-setup.png)