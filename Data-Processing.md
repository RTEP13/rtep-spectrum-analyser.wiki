Analogue to digital conversion

- the pi receives spi and runs the adc code on a new thread
- benefits of threading

Ring buffer

- reads the data into a ring buffer so that operations like memmove can be replaced
- describe operation of ring buffer
- this is good for audio applications because...
- unfortunately this doesn't quite work in it's current form in this project due to setSamples reading out all of the yData buffer from 0 to length

FFTW3 library

- used to provide quick and efficient fft calculation
- read from ring buffer into fftw3 library. good because it reduces the amount of memory moves etc
- further improvements could be had by putting fft in it's own thread.