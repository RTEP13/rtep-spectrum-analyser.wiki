The [AD7705](https://github.com/RTEP13/rtep-spectrum-analyser/blob/master/project/docs/Lab_ADC_ad7705.pdf) is an ADC which offers 2 fully differential, 16 bit input channels. These channels can measure input signal ranges of 0 mV to 20 mV through 0 V to 2.5 V as well as bipolar input for the ranges ±20 mV through ±2.5 V. The lowest sampling frequency available is fCLKIN/128 (19.2 kHz @ fCLKIN = 2.4576 MHz) and the highest is 8 × fCLKIN/64 (307.2 kHz @ fCLKIN = 2.4576 MHz). This combined with the bipolar input provides the necessary hardware to support audio signals. Note however that the 19.2kHz sampling frequency will only cater for audio signals of up to 9.6Khz, although this is still enough for speech to be discernible.</br>
 The AD7705 communicates the data from the ADCS using a 3-wire serial interface. This allows the ADC to transmit data over SPI, a communication protocol which is also supported by most if not all Raspberry PI models.</br>



### Links to Serial Peripheral Interface (SPI) Tutorials
[Pi SPI Pins](https://pinout.xyz/pinout/spi)</br>
[Sparkfun SPI Tutorials](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi)</br>
[Gordon @ Drogon's SPI on the Raspberry Pi guide](https://projects.drogon.net/understanding-spi-on-the-raspberry-pi/)</br>
[Sparkfun SPI Guide with information of I2C as well(I2C is not necessary for this project)](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial)</br>

![](https://www.mathworks.com/help/supportpkg/raspberrypiio/ug/spi_diagram2.png)

## Pin Connections for SPI 
![](https://raw.githubusercontent.com/RTEP13/rtep-spectrum-analyser/master/project/docs/Original_Pi_AD7705_SPI.png)
## Pinout for Raspbserry Pi 2 and 3
![](https://raw.githubusercontent.com/RTEP13/rtep-spectrum-analyser/master/project/docs/RP2_Pinout.png)

## Pinout for AD7705
![](https://raw.githubusercontent.com/RTEP13/rtep-spectrum-analyser/master/project/docs/AD7705_Pin-Config.PNG)