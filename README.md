# DWM3000-ATMega328p
Porting DWM3000 C code library to work with ATMEGA328P

The uploaded code is a Microchip Studio project!

The library port currently uses the DWS3000 arduino shield attached to an Arduino Uno!

It is able to communicate to the DWM3000 module over SPI and have simple TX and RX transmissions occur sucessfully. Unfortunately, the TWR-responder and TWR-initiator examples are not currently working...

## Two-way ranging timing fixes (untested on hardware)

The TWR examples failed because the ATmega328 could not schedule its delayed transmissions in time: debug printing at 9600 baud and a slow software-float delay on every SPI byte ran between receiving a frame and calling `dwt_starttx()`. This branch:

- removes all printing between frame reception and the delayed `dwt_starttx()`; each side prints one summary line after the exchange instead
- removes the per-byte `sleepus(1)` and both `sleepus(5)` calls from the SPI functions, and drops `__DELAY_BACKWARD_COMPATIBLE__` (delays now loop over constant 1 ms / 1 us waits)
- lengthens the response delays to 3000 us, with the paired receiver-on delays at 2745 (counted in 1.0256 us; each is about 185 us shorter in real time than the paired 3000 us, so each receiver still turns on a few us before the reply's preamble starts, as in Decawave's original 900/700 and 700/500; see the comments in both examples); these are a conservative starting point
- stores the `dwt_starttx()` result in an `int`: it was a `uint8_t`, which never equals `DWT_ERROR` (-1), so a late reply hung the responder instead of being abandoned
- prints the "slack" (time left before each delayed transmission, read from the DW3000's SYS_TIME) so the delays can be tuned down
- computes the distance with 64-bit integer maths (AVR `double` is only 32-bit) and prints it in millimetres
- raises the UART to 115200 baud (set the serial monitor to 115200)
- starts with chip select high after `spi_init()`

The files in `Debug/` other than the Makefile are build outputs from the earlier code; rebuild in Microchip Studio.
