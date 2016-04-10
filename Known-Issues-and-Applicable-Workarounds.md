A 'SANE' issue is a upstream issue, possibly with the driver

1. In Ubuntu 14.04 (Trusty) saneimage crashes a awful lot especially when trying to use a scanner over the network
 + This seems to have been fixed in Ubuntu 14.10 (Utopic)
 + I have here the Utopic deb files necessary for trusty and a easy to use install script for them - https://www.mediafire.com/?iq2s6qaw9y4slcs
 + Adding this PPA will fix the network scanning issues
    + https://launchpad.net/~rolfbensch/+archive/ubuntu/sane-git
2. Some scanners report there size incorrectly (considered a SANE issue IMO)
    Like my ``UMAX 3400 flatbed scanner`` you can edit ``./config/scanners.json`` manually with the correct size in millimeters
3. Some scanners don't scan the correct area on cropped scans this is a sane or driver bug
    Like my old HP Deskjet 2050 when you select a area starting anywhere but the top left the scan area is offset by the distance from the top left
4. GitHub does not allow empty folders, so you have to create a ``./scans``, ``./config`` and ``./config/parallel`` folder if you clone the git repo, the copies on the [Downloads](./Downloads) page does not have this issue
 + As of version 1.3-3 it will try to create them if they don't exist and tell you to do it on failure
5. Windows 7 thinks bulk downloads (zip format) are corrupt, they opened just fine in peazip
6. In the event that when you start a scan that does not begin at the top left corner of the bay some scanners will not scan the correct area, they get the size right but the location wrong (This is a SANE issue)
7. In IE 8 when viewing text files if tesseract was unable to find any text, you don't get the notice ("Tesseract was unable to find any text in the scan.") like modern browsers do
 + Just upgrade from IE8 to something else, IE8 sucks
8. Sometimes scanimage seg-faults when checking for scanners, it is not as stable as it was 6 years ago in ubuntu 10.04
 + upstream issue
 + it does it more often with networked ones