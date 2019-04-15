# Summary

## How is the project real time and how has this been achieved:
The ONDA tuner listens for musical notes and displays them in real-time on the LCD screen. This has been achieved using threads. As the most significant cause of latency was found to be due to printing the notes out to the LCD screen, this particular function is performed in a separate thread to the main thread. The main code itself is executed linearly as the peak detection algorithm can only be performed once the audio data has been gathered.
