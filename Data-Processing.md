Analogue to digital conversion

The Raspberry Pi collects data from the ADC over SPI by continuously executing a data collection thread. Using a separate thread for the ADC data acquisition means that the...

Ring buffer

When data is collected from the ADC thread, it is added to a ring buffer in the QT thread. The memmove() system call copies all of the input array to a temporary array and into the destination memory location. Moving data between arrays in this fashion is costly of computational resources and should be avoided, especially for audio applications.

A ring buffer operates as a FIFO (First In First Out) buffer, therefore data may be continually read and written to. Pointers to the oldest and newest data in the array are kept and the most recent ADC value overwrites the oldest value in the array.

The goal for this project was to make use of this concept to display past data in the Qwt plot object. However this was not possible since the method of updating samples using the setSamples method just reads the entire data array from start to finish.

- reads the data into a ring buffer so that operations like memmove can be replaced
- describe operation of ring buffer
- this is good for audio applications because...
- unfortunately this doesn't quite work in it's current form in this project due to setSamples reading out all of the yData buffer from 0 to length

FFTW3 library

- used to provide quick and efficient fft calculation
- read from ring buffer into fftw3 library. good because it reduces the amount of memory moves etc
- further improvements could be had by putting fft in it's own thread.