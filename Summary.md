# Summary

### How is the project real time and how has this been achieved:
The ONDA tuner listens for musical notes and displays them in real-time on the LCD screen. This has been achieved using threads. As the most significant cause of latency was found to be due to printing the notes out to the LCD screen, this particular function is performed in a separate thread to the main thread. The main code itself is executed linearly as the peak detection algorithm can only be performed once the audio data has been gathered.

### Assessment of the responsiveness of the application in the context of the task:
The ONDA tuner is highly responsive, instantly detecting changes in frequency and displaying the corresponding note. The LCD screen thread is only woken up once the pitch detection algorithm has found the relevant fundamental frequency of the note. The LCD thread prints the note to the LCD screen whilst the main thread clears the input and output audio data arrays ready for the next set of audio data.

## The sampling rate:
The sampling rate is 44.1 kHz, which is a common audio sampling frequency and captures all possible frequency ranges from musical instruments and the human voice.

## Buffering of data:
There are 8192 samples in the buffer. This value comes from the trade off between resolution and speed, as performing a Fast Fourier Transform is computationally expensive and time consuming. This means that the whilst a larger number of samples gives a higher resolution, it also takes a significant amount of time, thus affecting the real-time response of the ONDA tuner. The buffer itself is allocated a larger amount of memory than there are number of samples, to prevent segmentation faults.

Buffering the data from the soundcard onto the Raspberry Pi for processing is the fasted method available. Alternatives, such as writing to a file and then reading from that file were explored but found to increase the latency significantly over using a buffer.

## Number of channels:
There are two for line-in and one for the built-in mic.

## Bus protocol:
I2S has been used because this is an audio application and other bus protocols such as I2C and SPI do not support the sampling frequencies required for audio. The I2S bus separates the audio data from the other signals (such as sub-coding and control) for simpler wiring and to achieve faster sampling [1].

## Structure of the software in classes and reliability
For this project a variety of classes were introduced regarding the different requirements for the code. Classes provided by the FFTW library were used to compute the Fast Fourier Transform (FFT)of the sampled data due to their speed and intuitive implementation with C++. Three major classes were developed to perform the following functions: the detection of the fundamental frequency of the recorded data, the assignment of this frequency to a pitch that is displayed in the terminal, and the assignment of the frequency to a pitch which is displayed in the LCD display. The classes contained within the ALSA library were used to record and sample the audio data. 

The pitch detection was tested with a variety of sounds such as sine waves and stringed instruments. The results were most accurate with pure sine waves, partially due to the lack of harmonics but also due to the prolonged, constant sound. Many issues were encountered when debugging, these were mainly segmentation faults due to incorrect memory allocation of the sound buffer when used with the FFT. These issues were resolved, resulting in functioning code for the required application. 

## Revision Control:
Git has been used as the revision control software with GitHub used to host the ONDA remote repository. GitHub has enabled the team to work collaboratively on the same code, and create branches for testing different aspects of the audio recording and post-processing software. These branches were tested locally and on the Raspberry Pi before any changes were merged into the master branch. The GitHub issue tracker tool has proven to be a useful method of keeping track of issues within the code. Additionally, the Doxygen has been linked through third-party tools to provide clear and extensive documentation of the ONDA software.





[1] https://www.sparkfun.com/datasheets/BreakoutBoards/I2SBUS.pdf