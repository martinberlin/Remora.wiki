![Lighting fish](https://raw.githubusercontent.com/martinberlin/Remora/master/extras/img/remora-370.png)

Remora is a simple pseudo animation language that works as a companion to ORCΛ receiving UDP short instructions and sending animations to addressable LED stripes. We made Remora since we wanted a simple way to trigger fast animations from ORCΛ using UDP:

;410 <-  left chaser in 100 milliseconds with Hue angle 0 (Red)

;52R >-< 2 chaser animations in 200 milliseconds with Hue angle R (27*10: 270° Blue)

;635 ->   right chaser in 300 milliseconds with Hue angle 5 (Green)

After it's second review it also understands the Pixels protocol so if you send a UDP message with a payload larger than 10 bytes is interpreted as a custom Pixels animation and can be tested using [the UDPX online tester](http://api.slosarek.eu/udpx/). This uses the [Pixels protocol](https://github.com/IoTPanic/pixels) that was developed by IoTPanic.