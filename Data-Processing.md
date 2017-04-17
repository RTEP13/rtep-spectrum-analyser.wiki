Analogue to digital conversion

The Raspberry Pi collects data from the ADC over SPI by continuously executing a data collection thread. Using a separate thread for the ADC data acquisition means that the...

Ring buffer

When data is collected from the ADC thread, it is added to a ring buffer in the QT thread. The memmove() system call copies all of the input array to a temporary array and into the destination memory location. Moving data between arrays in this fashion is costly of computational resources and should be avoided, especially for audio applications.

A ring buffer operates as a FIFO (First In First Out) buffer, therefore data may be continually read from and written to. Pointers to the oldest and newest data in the array are kept and the most recent ADC value overwrites the oldest value in the array. For more information on the operation of ring buffers and their advantages, see [this](https://www.youtube.com/watch?v=ia__kyuwGag) YouTube video lecture.

The goal for this project was to make use of this concept to display past data in the Qwt plot object. However this was not possible since the method of updating samples using the setSamples method just reads the entire data array from start to finish. With more work, a working time domain plot of the input data could be accomplished.

FFTW3 library

The FFTW3 library is an open source C library used for computing discrete Fourier transforms. The correct operation of the spectrum analyser could not be verified in the time scale of this project as the ADC hardware was not delivered on time.

Further improvements to the FFT computation could include, as with the time domain plot, implementing the input array as a ring buffer. This would remove the need to fill the FFT input array with all samples continuously just to update the FFT with every new sample.

Another improvement to the FFT calculation would be to have the FFT class inherit from the QThread class and use a separate thread to generate spectrum analysis.