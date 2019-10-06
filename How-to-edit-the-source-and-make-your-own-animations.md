Remora is an ESP32 based C++ project and should run on any board supporting this architecture.

For compiling and uploading this you just need to install VSCode with the extension [PlatformIO](https://platformio.org/platformio-ide) and git pull the source of this Project. The most advanced branch is develop.
There are other [branches for M5StickC](https://github.com/martinberlin/Remora/tree/m5/rgb-udpx) that have WiFi manager already configured so you don't need to copy your WiFi Credentials on the source. 

The most important part of the code where all animations happen and the Neopixels Makuna library starts is [Animate.cpp](https://github.com/martinberlin/Remora/blob/develop/lib/Animate/Animate.cpp)
There is also the startUdpListener Method that fires after a successful WiFi connection and it's as default configured for Orca port 41961

In this class is also the callback function that gets fired every time an UDP Message arrives. And what happens is basically the following:

If the packet.length() of the message received is major than 9 it will just process the received bytes using the Pixels protocol. Something that you can test as soon as you start your Controller using the [UDPX online tester](http://api.slosarek.eu/udpx) and it's [documented here on the Pixels library](https://github.com/IoTPanic/pixels). 

So enough of preambles, how to create a new Animation that will fire with ;21R ?

Well, first of all, you need a basic understanding of C/ C++ and to [read the Neopixels library Wiki](https://github.com/Makuna/NeoPixelBus/wiki) to understand how their API and animations work. It's very well documented and there are a lot of examples, most of them have been in a way or another implemented on Remora animations.

