We made Remora since we wanted a simple way to trigger fast animations from ORCΛ using [UDP short commands](https://github.com/martinberlin/Remora/wiki/Animations-index) with 3 to 5 characters:

;410 <-  left chaser in 100 milliseconds with Hue angle 0 (Red)

;52R >-< 2 chaser animations in 200 milliseconds with Hue angle R (27*10: 270° Blue)

Every time an Orca beat hits the UDP ; sign this short animation will run on the Led strip. Easy concept with no complex parameters except understanding the Hue angle and the base 35 table that is the same that Orca uses. Just check the [full animations list](https://github.com/martinberlin/Remora/wiki/Animations-index)

### UDPX Pixels

After the second review, it also understands the [Pixels protocol](https://github.com/IoTPanic/pixels). Sending a UDP message larger than 10 bytes will be interpreted as a custom Pixel animation instead of an animation that takes place in the ESP32 itself like the ORCΛ animations. This protocol can be tested using [the UDPX online tester](http://api.slosarek.eu/udpx/). 

### Credits are due

Pixel protocol that was developed by [IoTPanic](https://github.com/IoTPanic).
UDPX online tester frontend was developed by [Hendrik](https://github.com/hputzek)
