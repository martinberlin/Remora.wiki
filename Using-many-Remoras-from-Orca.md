To enable a fast way to send from ORCΛ to different IP Addresses we made a very simple and short script called UDProxy that matches the first character of the UDP message and uses it as the key identifier for an IP Address.

So if we send ;051A from ORCΛ it will redirect the rest of the message "51A" to the IP 192.168.0.96

This is how easy the configuration file looks: 

    { '0': '192.168.0.96', '1': '192.168.0.74', '2': '192.168.0.73' }

To start it and leave it running on the background, you just need nodejs installed and run: 

    nodejs udproxy.js 

    UDP Server listening on 127.0.0.1:49161

It is already listening in Orca's default UDP port. So like this Orca will hit first this script that is very fast and enables you to redirect the UDP to different ESP32 Remoras with just one character.
Both [script and ip-config.json](https://github.com/martinberlin/Remora/tree/develop/extras) are available on the /extras directory in this Repository.