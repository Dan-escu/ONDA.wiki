# Summary

### How is the project real time and how has this been achieved:
The ONDA tuner listens for musical notes and displays them in real-time on the LCD screen. This has been achieved using threads. As the most significant cause of latency was found to be due to printing the notes out to the LCD screen, this particular function is performed in a separate thread to the main thread. The main code itself is executed linearly as the peak detection algorithm can only be performed once the audio data has been gathered.

### Assessment of the responsiveness of the application in the context of the task:
The ONDA tuner is highly responsive, instantly detecting changes in frequency and displaying the corresponding note. The LCD screen thread is only woken up once the pitch detection algorithm has found the relevant fundamental frequency of the note. The LCD thread prints the note to the LCD screen whilst the main thread clears the input and output audio data arrays ready for the next set of audio data.

## The sampling rate:
The sampling rate is 44.1 kHz, which is a common audio sampling frequency and captures all possible frequency ranges from musical instruments and the human voice.



