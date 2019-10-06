In branches master and develop, there is a simple config file so you can edit lib/Config/Config.h and fill your WiFi credentials

    #define WIFI_SSID1 "My-wifi-name"
    #define WIFI_PASS1 "Password"

In M5 branch we added a WiFi manager so you don't have to recompile and flash the device to use it. Simply start it up and it will open a WiFi Access point for you called "AutoConnectAP"

Simply connect to it with any device and it should open automatically the configuration page. If that does not work like expected while connected to AutoConnectAP simply open the browser and navigate to: 192.168.4.1

There you should be greeted by the WiFi Manager and you can tell the light what are your WiFi credentials. 

If there is no WiFi in your venue you can also use the Hotspot on your phone. But be aware that the mobiles hotspots do not have the same power as a home router to redirect packages and it will really drain your battery fast to do it like this so be sure to do this while charging.

[WiFiManager](https://github.com/tzapu/WiFiManager) was developed by Tzapu and it's a great addition to IoT projects.