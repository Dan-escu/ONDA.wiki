Overall, we are happy with the outcome of our project.

The main challenges we faced are as follows:

* Continuously updating the buffer and accessing the binary PCM data stream to send to the FFT
* Memory allocation within the FFT arrays, due to the challenging environment of programming with the fftw library
* Developing a complex sound card which has driver support
* Programming with the alsa library, and using it in object-oriented programming 
* Implementing an accurate pitch detection algorithm
* Removal of noise from the audio signal
* Dealing with significant computational time with FFT resources
* Figuring out the appropriate number of FFT bins considering the high sampling freq, latency vs accuracy 

We have overcome these challenges in most areas, and have learned a huge amount from pulling together various resources. 