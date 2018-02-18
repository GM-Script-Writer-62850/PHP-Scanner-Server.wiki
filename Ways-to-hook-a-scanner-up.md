## Standard setup
![Standard Setup Diagram](https://i.imgur.com/DEBOo63.png)<br>
This is the most basic way to hook up a scanner for use with this project

## Remote setup
If you have your scanner in another room than your server making a standard setup not practical you can do this
![Remote Scanner Diagram](https://i.imgur.com/7LqwxcD.png)<br>
<br>
This requires the client hooked up to the scanner have the ability to share the scanner via saned
See <a href="./Adding-Remote-Scanners">Adding Remote Scanners</a>
<br>
Now lets say your client system next to the scanner is stuck running windows <sup>(maybe there is a way to have windows make a saned share?)</sup><br>
You can use a raspberry pi to share the scanner via saned to turn it into a wifi scanner <sup>(You could use the pi as the server as a Standard setup)</sup>
![Pi Wifi Scanner Diagram](https://i.imgur.com/Ky43tbp.png)<br>
There is no limit to the number of scanners you can share like this
<br>
If you use a raspberry pi as the server in a standard setup you will need a larger SD card for storing scans and the OCR feature will be quite slow, but if the pi is just doing a saned share you can easily get by with a 2GB or 4GB card, again see <a href="./Adding-Remote-Scanners">Adding Remote Scanners</a> for adding the scanner<br>
Of course you can combine any method of attaching scanners, you are not limited to only one method or scanner