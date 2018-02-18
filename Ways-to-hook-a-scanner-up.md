## Standard setup
![Standard Setup Diagram](https://i.imgur.com/DEBOo63.png)
This is the most basic way to hook up a scanner for use with this project

## Remote setup
If you have your scanner in another room than your server making a standard setup not practical you can do this
![Remote Scanner Diagram](https://i.imgur.com/7LqwxcD.png)
This requires the client hooked up to the scanner have the ability to share the scanner via saned
See [https://github.com/GM-Script-Writer-62850/PHP-Scanner-Server/wiki/Adding-Remote-Scanners](Adding Remote Scanners)

Now lets say your client system next to the scanner is stuck running windows <sup>(maybe there is a way to have windows make a saned share?)</sup>
You can use a raspberry pi to share the scanner via saned to turn it into a wifi scanner <sup>(You could use the pi as the server as a Standard setup)</sup>
![Pi Wifi Scanner Diagram](https://i.imgur.com/Ky43tbp.png)
There is no limit to the number of scanners you can share like this

If you use a raspberry pi as the server in a standard setup you will need a larger SD card for storing scans and the OCR feature will be quite slow, but if the pi is just doing a saned share you can easily get by with a 2GB or 4GB card
again see [https://github.com/GM-Script-Writer-62850/PHP-Scanner-Server/wiki/Adding-Remote-Scanners](Adding Remote Scanners) for adding the scanner