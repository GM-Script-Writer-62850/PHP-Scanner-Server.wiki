When I release new versions I will put there release notes here.<br/>
All release notes are prior to 1.2-9 are in a thread at [ubuntuforums.org](http://ubuntuforums.org/showthread.php?p=11752538#post11752538).<br/>
You are welcome to look through them.<br/>
There is also some useful info on the 1st post such as enabling simple scan across your network (The scanner server will see shared scanners setup like that).<br/>
**Easy to use installers and a updater are on the [Downloads](./Downloads) page**

[PHP Scanner Server NEXT](../archive/master.tar.gz)
* Upgrade tesseract detection [[commit](../commit/89f7927fcc9f38f00a38c3e978f81ccc43a0dbf9), [commit](../commit/9b69261dda9c232f26f32cf47e30dd9793d4e615), [commit](../commit/e6066bb3f389a47a62905c68f133d335e3340430), [commit](../commit/f68b199276cfa34db8296749d8b90a39a1286797)]
  - Update lines numbers to edit in message
  - Add new detection method, tesseract has a `--list-langs` option
  - New versions of tesseract have config files in a new sub folder
  - Not having tesseract installed no longer breaks everything
  - tesseract-ocr is essentially optional and not required
* Add 19 languages for tesseract [[commit](../commit/b78dcfffa3fcda7a08691acb63c4e9a4470b81eb), [commit](../commit/c03df1a3a0a2e1bb45b3aafdaa38896cb0bea6fd)]
* Correct file name for single page PDF download [[commit](../commit/fc716891eb96b95be9a8a47d65dfbbdbab50f8ba)] 
* Use verbose output with convert commands for useful debug console data [[commit](../commit/eb36a69c204ca0567a2313714e92c5e8f0955c4f#diff-828e0013b8f3bc1bb22b4f57172b019d)]
* Fix problem with cookie settings reverting [[commit](../commit/eb36a69c204ca0567a2313714e92c5e8f0955c4f#diff-5d05fc0341ec369913c28257f5e7d66e), [commit](../commit/40c63ac5fb141b795fd7772e8e1bb45d51cca899)]
* Fix bad print quality using BusterPrintBug = 2 [[commit](../commit/eb36a69c204ca0567a2313714e92c5e8f0955c4f#diff-0b4e4440ca96567315a8975174814dab)]
  - Description updated in README and config.ini
* Update debug console with print commands [[commit](../commit/eb36a69c204ca0567a2313714e92c5e8f0955c4f#diff-b3a14d341f1147be50536fdf9df048bf)]
* Try to make the README file more useful since it is not 2013 anymore... [[commit](../commit/eb36a69c204ca0567a2313714e92c5e8f0955c4f#diff-c47c7c7383225ab55ff591cb59c41e6b)]
  - I should just scrap the install notes and redo them 
* Fix embed imgur albums [[commit](../commit/e4c7e0125fe69d51972f0e02b0f4d079db3e566d)]
* Fix settings [[commit](../commit/f6139f4d68743a7803e2f8a99723ffc3f045e5db)]
* **Purge EOL browser support** [[commit](../commit/c024066ee543a6512542b486120b0ac271139bc7), [commit](../commit/7dc11d8bd23b7f429c2f82ac149a8397facd0b32), [commit](../commit/f71c003994f5dd21cd3f053463668ebac54f094d), [commit](../commit/dba0d966ca6ad5e910e0cd0392cf8d12525110c2)]
  - No more IE 6-10 support at all, it is gone
  - CSS 3 columns are now enabled for the scans page
    - Screw IE 11 your tooltips are just gonna get cut off on the 1st two columns
* Fix Printer options
  - Do not offer Custom.WIDTHxHEIGHT as a page size, this is a CLI specific option that I could make work, but I have never seen any GUI do so so why bother [commit](../commit/19d282295dfc77f44bfce39c4cf2698a26b362af/#diff-828e0013b8f3bc1bb22b4f57172b019d)
  - Printer options now actually do something [commit](../commit/19d282295dfc77f44bfce39c4cf2698a26b362af/#diff-0b4e4440ca96567315a8975174814dab)
* Fix close button on notifications [commit](../commit/19d282295dfc77f44bfce39c4cf2698a26b362af/#diff-b3a14d341f1147be50536fdf9df048bf)
* Fix Some PHP notices [commit](../commit/19d282295dfc77f44bfce39c4cf2698a26b362af/#diff-64d07a885d5795de608261b81fd30406)
  - "Only variables should be passed by reference"
* Remove loading message from paper list when loaded [commit](../commit/08dcefd2f2d4f847accce7187840182870ccaf5d)

[PHP Scanner Server 1.7-18](https://www.mediafire.com/?o9daq6kkoyl6lix) [[commit](../commit/745357c6821074e0172a63bac73f81f98b080160), [commit](../commit/1dca8f8906df37edc687ee01f7227c52184344e2)]
* Fix convert to text on edit page (how was this not a known issue???)
* Non-integrated Printer changes
  - Fix chrome browser support (print page instantly closes)
  - Force image to not exceed page width (still allows vertical overflow)
* Delete temporary file when editing
* Update View page for control icon changes
* Detect ImageMagick policy restriction error and add link to error message for more info
* Printer notifications now have tool tip that shows the command used (not the fancy kind, just a basic title attribute)
* Fix PHP Information page styling
* Fix title for printing single files (php warning)
* Fix more spelling errors
* Add option in config.ini to force users to use the integrated printer
  - This can be circumvented by using the mouse wheel to click the button on single files
* Add option in config.ini to apply a workaround for strange integrated printing behavior on Debian Buster [issue #46](../issues/46)
* Fix when editing a text file the preview thumbnail is placed in the scans folder not the scans/thumb folder
* Minor adjustment to styling for the print/pdf download dialog
* Change ways file names are checked when loading the 'Scans' page for better performance
* Fix PDF generation for tiff files (fpdf does not support that format)
* Browser support for displaying the tiff does not exist
  - The View button is disabled for them
  - The Print button is disabled if the integrated printer is disabled
  - Bulk Print will ask if you want to skip that file
  - Bulk View will display text on the view page
* Fix bulk printing not properly respecting the Printer option in config.ini

[PHP Scanner Server 1.6-17](https://www.mediafire.com/?d77hqva8olvaeod) [[commit](../commit/27f3108d4765e37dd7636e3a649417d6da333096), [commit](../commit/ae78326afe2a67ef6cac67e5394f7ffc942e0614), [commit](../commit/82f8f9534c8875dcfdcc1f0189811cc0bbc265b0)]
* Add GUI for making udev rules for scanners [[commit](../commit/c100309ebcc4f2528f07a929293993292f93873a), [commit](../commit/9f827449c173ce12d77a88f4a25e98830225dba3)]
* Fix error in error handling code [[commit](../commit/c9efbf8db96386a1c03eeb512ca0593cfee787c3)]
* Add support for more tesseract language files [[commit](../commit/99ec3e932eae38d686c61f8b882db7c0cd2b4cc7##diff-3)]
* Update README file for Ubuntu 16.04 [[commit](../commit/99ec3e932eae38d686c61f8b882db7c0cd2b4cc7#diff-0), [commit](../commit/27f3108d4765e37dd7636e3a649417d6da333096#diff-0)]
* Prevent I/O error resulting for asking for data from remote server too fast [[commit](../commit/e5f25c8e8c3ad8e86ace0902fb1c24f9e72265c9)]
* Fix error with document feeder scanning [[commit](../commit/ff04f8a3b18483176ab93c5588c0e14280ce005c)]
* Make color options (output mode) display as more human friendly names in the printing options [[commit](../commit/27f3108d4765e37dd7636e3a649417d6da333096#diff-5)]
* Fix Duplex options in scanner options, should show Yes/No not True/False [[commit](../commit/27f3108d4765e37dd7636e3a649417d6da333096#diff-2)]
* Add option to the age filter on the Scanned Files page to filter by the scanner used to make the file [[commit](../commit/27f3108d4765e37dd7636e3a649417d6da333096#diff-2)]

[PHP Scanner Server 1.5-16](http://www.mediafire.com/?n4r6qgp269vu2nr) [[commit](../commit/405aa9e6c047b06d0762b7dd068cee6fd595b4b3)]
* Fix some spelling errors in README [[commit](../commit/2cb64593b46f624c8dd180e1a261840f4ee3cf18)]
* Enable user to change raw scan format, see [Issue #23](../issues/23) [[commit](../commit/2cb64593b46f624c8dd180e1a261840f4ee3cf18)]
 + This is enabled from [config.ini](../blob/master/config.ini#L14-L15)
* Fix udev rule maker script [[commit](../commit/b927384d0e626e5b633bda32e1a0d5a7eecf4c3b)]
* Add message field to email [[commit](../commit/fed83c1bfadec00c6b196612d0db90595968972c)]
 + Also has a minor fix to suppress a error message resulting from bad scanner data
* Sort scans by date not file name [[commit](../commit/405aa9e6c047b06d0762b7dd068cee6fd595b4b3)]
* **Separate thumbnails from scans in the back end** [[commit](../commit/405aa9e6c047b06d0762b7dd068cee6fd595b4b3#diff-12)]
 + Preview images are now in scans/thumb
 + Scans are now in scans/file
 + Files will be moved after this update automatically
* Verify that `shell_exec` is enabled [[commit](../commit/405aa9e6c047b06d0762b7dd068cee6fd595b4b3#diff-828e0013b8f3bc1bb22b4f57172b019dR342)]
* Cleanup a couple things
 + [HTML fix](../commit/c1cc619039c83c8b4c02e5bb41eba5ea5b0c3159)
 + [Delete junk lines](/commit/bd33acb2390330cfff7e7cd52d030b9f0e34d587)
* [Easy installers](./Downloads) have been updated to fix several issues

[PHP Scanner Server 1.4-15](http://www.mediafire.com/?0b761fizi817tuc) ([commit](../commit/5310010146efcb7013b152ca3f281f3e7fb8bc5a))
* Fix PDF download [[commit](../commit/d56f60200051b2f31813f3937e8578c5ec737493), [commit](../commit/e30a5b08c1278622463554e92a23cc88c73ff547)]
* **Fix HTML injection volubility** [[commit](../commit/7fcbd126c1766bc1e362399181e17ad846d037bc), [commit](../commit/2e7ce1ede797c812d503233df8ac7933f95c99e9), [commit](../commit/247c49cd6b5d6c4a34f1df025cef5cf03afdbb52), [commit](../commit/514ab34fd487d05f36e4dcf8b0aaf202c0a5a612)]
* Make scanner settings fill out save field blank [[commit](../commit/7fcbd126c1766bc1e362399181e17ad846d037bc), [commit](../commit/a6632522425cbbdcd064330c3b1b6f21922c15c1)]
* Fix save settings bug (failed security check when run after a scan) [[commit](../commit/5310010146efcb7013b152ca3f281f3e7fb8bc5a#diff-2)]

[PHP Scanner Server 1.4-13](http://www.mediafire.com/?u9f31r828ac78ow) ([commit](../commit/ab27d884887b608db55b667585630ec4bcba6d66))
* README touch-ups [[commit](../commit/8e3fff55bf8d5316089f282b2e563ceb7a206045), [commit](../commit/34b9bc9469af22d54bc8d370651c3ff67568716f)]
* Adjust width of the save settings's name input field to make it fit on one line [[commit](../commit/0b239949e75d567087a42269e8d9fa0dea897882#diff-1)]
* Fix typo in warning message resulting in incorrect font style (networked usb scanners) [[commit](../commit/0b239949e75d567087a42269e8d9fa0dea897882#index-php-P15)]
* Add second line to scanimage crash warnings when configuring the scanner(s) [[commit](../commit/0b239949e75d567087a42269e8d9fa0dea897882#index-php-P4)]
* Add server side printing feature (See [Issue #4](../issues/4)), this needs testing enable it on line 12 of ``config.ini`` [[commit](../commit/c009dbaae29aba5791e86afbda5119bf49222104), [commit](../commit/1ef89b563c9cf1073d68215b9c99b1d537a8ceb9#diff-3), [commit](../commit/b6493ea92d90333560e1c6fe1be666d726e9f8b1), [commit](../commit/5ebffacbb1d9c22c60c9782b0d5e5d8ec17e63fb), [commit](../commit/262fd26e11a5fff10907f871afff86f4abdb4f94), [commit](../commit/892c6a173443d24d839e560926248a8b260eab26), [commit](../commit/7a8c538595e0351a303e019f0d64241005053f10), [commit](../commit/34563ad50fbeffafc4e437926120e36c3182a561), [commit](../commit/73c87f933001c9b730f66ca7db589badac7dfdbd)]
* Move settings from ``config.php`` to ``config.ini`` I think this would be a good idea moving forward. People are probably more used to editing ini files than php ones [[commit](../commit/1ef89b563c9cf1073d68215b9c99b1d537a8ceb9)]
* Update checker should check ``config.ini`` instead of ``README`` as it is a smaller file and more easily processed [[commit](../commit/b6493ea92d90333560e1c6fe1be666d726e9f8b1)]
* Don't assume scanners have a source parameter [[commit](../commit/6068bd3248f36a011baae8622f2aa4e75b16dc5e) and [commit](../commit/198b3eeef14e974dd686b01d558b6efc7a298312)]
* Fix scan orientation option (setting to landscape did nothing) [[commit](../commit/20f7b8be025a1b23e9b2a3abc802f42ff2b60558)]
* Don't waste time listing all scanners when i only need the options for a single scanner [[commit](../commit/05f91c972ae4803aa93923c6bd88a9f172865c89)]
* Just cause scanimage did not crash does not mean it got the required info, check for error message [[commit](../commit/05f91c972ae4803aa93923c6bd88a9f172865c89)]
 + See new lines 608-612
* Various touch-ups [[commit](../commit/9f128ab6e5acab1da40cc2914325085d9dd2d249)]
 + Spelling/grammar/typo fixes
 + Add config option to change home page (in case someone want the printer to be the main feature)
 + Add Option to remove scanners from the server (not system wide)
* Add option to set a location for each printer [[commit](../commit/2e484d86f87870d03f73f43aed004b4f57a871e8) and [commit](../commit/f6ed11b6848d19317c2c3c581caca80489cb23db)]
 + Can be used for any custom note
 + You will need to rescan for printers, as the format of the `printers.json` file has been changed
* Last scan button should restore the scanner's source option [[commit](../commit/c1752b28b749a620d7969a7dc939c127c2c1fc40)]
* Add delete option to scanner list just like there is for the printer list [[commit](../commit/71ff9fe17afa0d3bdf8afc48f32992d226a68b42)]
 + Apparently some wifi USB chips are detected as scanner
* Improve message for scanner detection errors [[commit](../commit/71ff9fe17afa0d3bdf8afc48f32992d226a68b42)]
 + Some old scanners have issues with USB3 XHCI settings, mention this so people are not [doing this](http://dc467.4shared.com/img/GuhWxvJg/s3/keyboard-smash-o.gif)
* Add negative option to the color menu in the image editor [[commit](../commit/fd5c945d3f3492919f94d97f6b23b6ecc07986ad)]
* Disable printing page buttons if printers have not been detected [[commit](../commit/fd5c945d3f3492919f94d97f6b23b6ecc07986ad#diff-2)]
* Fix issue that resulted in the flatbed scanner's resolution being limited to the scanner's ADF resolution [[commit](../commit/e485bb4905ecd986e1693364964356701936b100#diff-828e0013b8f3bc1bb22b4f57172b019d)]

[PHP Scanner Server 1.3-11](http://www.mediafire.com/?bna3sg5gmdl2it7) ([commit](../commit/0b8ff97c1aea26ebd4e1b56043170317b69f6d5b))
* Make ruler respect orientation [[commit](../commit/dfc32f7d0217899f4dcfc2302356b9444acaddc5)]
* Fix View file links [[commit](../commit/6e63e646892eee64b8447f8f0cc6ac0f50804685)]
* Add comma to error message for grammar [[commit](../commit/d6e218e26920a1db99f6bf3981f1e313ff479946)]
* Fix html tag in a error message [[commit](../commit/c6c3c72970ba63bdce294b42f6a3ac7b16b9c824)]
* Add check to make sure _php5-json_ is installed, if it is required [[commit](f36ebf3b0ee50beb196b572697433c9e298c166c)]
* Fix a minor punctuation issues [[commit](../commit/7643e6bf78f9d0a886f393e3da974525b0bb21a1#diff-3)]
* Add some Time Zone code to prevent warning message in new versions of PHP (>=5.1) [[commit](../commit/7643e6bf78f9d0a886f393e3da974525b0bb21a1#diff-1)]

[PHP Scanner Server 1.3-10](http://www.mediafire.com/?230k3r8yn25ss0c) ([commit](../commit/fd30389d9dd9b7b71e24fd70f7d0236badf3817a))
* Fix +/- key in IE11 for increase/decrease numbers [[commit](../commit/62944dca1ae2116867b89137b3c777321990c564)]
 + Not sure if IE10 is effected 
* Fix bad file names in some downloads [[commit](/commit/28e6f294ec0cd7f0572d9123f2e8c6e07bd47a4a)]
* Fix scanner location info in the drop down for scanners on other systems
* Don't try to record UUID of scanners on other system
* Define character encoding in emails as UTF-8
* Add HTML5 ruler and allow region select before 1st scan
 + Does not apply to IE8
 + You can alter the measurement unit on [line 10 of config.php](../blob/master/config.php#L10), the default in US inches
 + The horizontal ruler does not expect 3 digit numbers<br>The only real world scenario for this with B0 paper<sup>100 cm wide</sup> while using the metric system of centimeters

[PHP Scanner Server 1.3-9](http://www.mediafire.com/?2wluot835jz3nsg) ([commit](../commit/1b5b2936643068cd35abdcf6c75a07ed36b9d728))
* Color Picker upgrades
 + Use CSS3 gradients instead of downloading images saving 10.7kB of of network resources (when supported)<br/>There are 3 of them (colorpicker_overlay.png, colorpicker_select.gif, and colorpicker_hue.png)<br/>I would delete these but IE 8/9 require them
 + Change cursor icon on Hue slider to pointer unless you are on the slider
 + Fix placement (was off by 7 pixels)
* Theme Adjustments
 + Rotate logo text
* Throw more IE 6/7 css hacks at them cause I had nothing better to do
* Overhaul the back-end for the icon buttons/links above images
 + Easer to add/remove icons
 + Delete previewlinks.php, it was a pathetic attempt to do this a long time ago and it only worked on 2 pages (when it is not broken)
* Add 'use strict' to the javascript files
 + It tells modern browsers that the script should not have errors so it can run it faster
* Replace imgAreaSelects pack.js with the min.js version
 + Faster loading
* Fix javascript disabled notice (broke when adding fadin/out messages)
* Fix things I broke when I redid the folder structure that I missed
* Add option to create default scan settings
* Adjust imgAreaSelect select borders to that the patter moves clockwise instead of to the lower right corner
 + IE8 and below still has the old look cause they sucks

[PHP Scanner Server 1.3-8](http://www.mediafire.com/?b0amj5z0ge5bag3) ([commit](../commit/84b79de0bbfd13f2e29577aab27f5c14f3ddc232), [commit](../commit/d5757e797bbea6003a02c1192af6e8221f0fe084), [commit](../commit/f3d5352bd866b7843e531bf139d538993d00063d), [commit](../commit/6c6fc12317d71a12eb5c74642210d43ee5c358f0), [commit](../commit/b95b5fc0444319897be0e9ab8406b853c54440a9), [commit](../commit/785cefd6937c66a460a862f3116134f2c04f8295), [commit](../commit/1d1e7253452ba742836d753feb0091da4f8299da), [commit](../commit/5c0e24f96641ae43ee75f3e4d1f2d3196cf351ef), [commit](../commit/f656844bc56edb3b4bc210f30a5b723ec34b246b), [commit](../commit/1578602e395217ed44ac08414ed05e49c8cef9f3), [commit](../commit/5fe82f0fa9586fcd9830ee3e3feb9e8c1d76cb2b), [commit](../commit/44e58a3ee226dcb85939c3b19c1ab927692bdb30), [commit](../commit/bcdbfe36acc757831178dfc92bdec1cea6156a20), [commit](../commit/7e26bab8b8ad0a72cc1148aa76a9a2b94dd62346), [commit](../commit/3c9b2ba95acc487bf9e5416fb90aaba890c2480e), [commit](../commit/e3dcbaad0411f63a88051789f0ce36b153db460e), [commit](../commit/d18e2e8e186cfc1a017ca4f053a9c1e1d167024d), [commit](../commit/754f606db1c76aa8832006ce4339207635647ae6), [commit](../commit/0c98673452e58b28797cbcd53e9bdecfaf6cbbdd), [commit](../commit/b9e7115e53212f88c3c9d68a091403f627e07070) , [commit](../commit/4b5e1f04564107764be8d76cb8c74acbed48ca68), [commit](../commit/d02b182f1f14056405ce7e0c939cadc59a96c91f))
* Add tool tips to uploaded images
* Clean up code that Firefox said I did wrong
 + These have no effect on how the page is rendered, just makes the code more formal
* Now [valid HTML5](http://validator.w3.org/), based on the current standard on July 10th, 2013
 + ``./inc/phpinfo.php`` varies depending on the installed PHP version
 + The cool stuff is CSS3, not using any of the new HTML5 features like canvas, video, or audio tag<br/>just the updated standard
* PDF files now open within the browser if it has a plugin for them (Firefox and Google Chrome have this build it, but Firefox's is open source)
* Add more space between the button icons above images<br/>During testing I hit the wrong one on more than one occasion
* Add non-linked HTML code for imgur uploads
* When you click a imgur code it is copied to the clipboard instead of just highlighting it so you can copy it faster
 + IE only, everyone else considers it a security problem and I am not using Adobe Flash to circumvent this security feature.
* Added debugger to downloads
 + It is a mini debug console for file downloads
* IE8 is now supported
 + It looks like crap and I recommend the end user to upgrade, but it is no longer required
 + No idea why XMLHttpRequest suddenly started working in it, could have swore that did not work in IE8, but since it does I can now support IE8 here
 + Added IE 6 and 7 css hacks to make it a little better in them
 + All Code for IE8 and below will be dropped when Windows XP's extended support ends in April 2014
* Fixed some errors/bugs I found
 + Imgur upload error handling
 + previewlinks.php was broken, it is fixed now
* Error handling improvements
 + php5-curl not being installed
 + Unable to locate fpdf.php
* Messages now slide in instead of just appearing in browsers that support [CSS Transitions](http://caniuse.com/css-transitions)
 + Excluding Opera 12.0 and older
* Remove old browser specific CSS transition code that is no longer required
* Fixed windows thinking zip downloads are the format of the content of the zip file
 + Windows now knows zip files are zip files and not something else
* After editing a image and making it a text file don't load the text file in the image editor instead load it in the text editor, at it is just makes more scene that way
* Repaired/overhauled scanner update system (Updating scanner options via AJAX)
 + Scanner settings are preserved across scanner changes when possible
 + Removed redundant code
* Adjusted timeouts based on animation support
 + Added close message animation (the red box messages that make you think they are error messages cause they are red, but may not be errors)
* Add Support to the Imgur Uploads Box for albums
 + Still can't delete albums, but the delete hash has is stored for when you can<br/>You can still delete all the images from a album to make the album empty
 + Still only supports anonymous uploads
* Fix recent scan button issues caused by adding adf/sources
 + Now stores all settings
* Change server download from .tar.bz2 to .tar.lzma
 + Higher compression ratio
 + The update/install scripts on the download page have been updated for .tar.lzma files
* Link _PHP Scanner Server_ in emails to the project home page
* Add Print option allowing user to make it only print one image per page instead of whatever you call the current print layout that just puts the images on the page
* Add Paper sizes for PDF download
* Add new FAQ to README
* Improve download.php's Reply.txt file by adding what you sent to download.php
* Add missing confirm prompt to detect paper link on config page
* Add Filter to all scans page
 + After running a multi page scan the link in the message at the top is filtered to only include scans made during that exact time period
* Define all mime types and better cache management
 + Requires the headers model be enabled<br/>``sudo ln -s ../mods-available/headers.load /etc/apache2/mods-enabled/ && sudo service apache2 restart``
 + Don't fill browser cache with endless amounts of scanners.json files
* No longer require the rewrite model
 + ``sudo rm /etc/apache2/mods-enabled/rewrite.load``
* Rearrange configure page (Again)
 + Sorry, it may take some getting used to again
* Several changes to cookie management
* 404/403 error page now handles being in a sub folder
 + .htaccess does not and requires a edit (edit the sub folder into the 1st 2 lines)
* Don't load the imgAreaSelect library unless we may use it on the current page
 + Saves ~14ms of page rendering time on my 3.7GHz Phenom II x4
* If the user is logged in and is required to your domain link (1st tab) becomes a logout link
 + Technically it loges you out then sends you to the login page to prove it
* Rotate previews are now scaled to fit in the alloted space [(ty Watilin)](http://userscripts.org/topics/127570)
* Massive upgrade to the Color Scheme system
 + I used [jquery plugin](http://www.eyecon.ro/colorpicker/#about) to get a color picker, I made several mods to it
 + I have no idea why the apply button is a color wheel icon but it is what i is
 + You now have 11 colors you can choose instead of just a combination of 2 colors
 + All the old color schemes are still there
 + Has 2 themes
* Add box shadow to tool tips
* Redo the folder structure
* Add custom IndexOf page
* Prevent user from generating errors by trying to view php files that are external resource files
* Move settings from the top of index.php to config.php
* Add new fake scanner
* Add duplex scan support for Epson scanners
 + They seem to use a different option than HP scanners
* Improved the PHP config page
 + More effectively prevent horizontal scrollbar
* Detect scanimage crash when checking for scanners
* Fix fake scanners option


[PHP Scanner Server 1.3-7](http://www.mediafire.com/?7k7qpcwkpnbybez) ([commit](../commit/de0346b2742bb9367090fd5cd6f609277824c967), [commit](../commit/70e0a7e6f411f5272c8a079c703599f23289423c), [commit](../commit/2dddf541da79405dbb8e350e7d246fa93aee1975), [commit](../commit/56ee5c774f63e499d50643dac24419ecd09a62c7), [commit](../commit/6717eb0b1c5827fd1555130c95050676dad3c9fa), [commit](../commit/328990da1d6ea29355be596c08fcdae2f10e8384), [commit](../commit/14a08dd2c5ba31d60298b0f49b3231b5223b8fab), [commit](../commit/1fda25decc9dab12febb64a2daa54dd061643d1d), [commit](../commit/edd0173475c9b5c57b43c7fcc6d88f0a98da0123), [commit](../commit/00124178643b2a082484d586cac98057d789bd90), [commit](../commit/d0d6054b2be630d801d35968d2457a2438b7f673), [commit](../commit/70ee8dee579ce581b47d493b751434dedddd2f18), [commit](../commit/b57642c60069422591b647360fdf9b4998ef1704))
* Enable Chrome Frame for all versions of IE
 + IE 10 has dropped those IE tags that went inside of comments, so it excluded IE10+
* Inform end user of the CSS Column bug (unless they are using Firefox where it works)
 + Provide option to toggle columns
 + Not offered in browsers that don't support CSS3 columns
 + Drop code to put tool-tips at the top of scan images on the all scans page in chrome
 + Point out that they work if Firefox
 + remember setting
* Add missing dash in the file name when a copy of the server is downloaded (footer link)
* Add 'shortcut icon' (favicon) to the print page
* Rotation previews now work in IE9+
 + IE9 does not get the animation
* Open help & support in new tab/window
* Future proof download.php ability to download the server
* Fix incorrect error messages
 + A few showed up with looking at how bad IE7 worked
* Fix incorrect diagnostic message saying "www-data is not in the lp group"
 + Cause of issue: ``"lp\n" != "lp"``
* Add links to the wiki to the release notes page
* Redo ``download.php``, that thing was a mess
* Added error pages (404 and 403)
 + You can enable more other error pages in [.htaccess](../blob/master/.htaccess), just uncomment them (hope you like cats)<br>included alternatives to the 404/403 error pages
* Add a redirect for /favicon.ico via .htaccess
 + To make it work run:
```
sudo ln -s ../mods-available/rewrite.load /etc/apache2/mods-enabled/
sudo service apache2 restart
```
* Fixed error in bulk zip downloads
 + Turns out that is what made Windows 7 call the file invalid
* Add [basic login page](http://www.zimagez.com/zimage/screenshot-07012013-090138pm.php)
 + Enable on line 7 of [index.php](../blob/master/index.php#L7)
 + No IE8 support at all
 + Stores passwords in a secure manner (md5sums)
 + Secure network transfer of passwords (Requires using https, not that I know how to enable that)
 + Will not stop a 'geek' from getting to the scanner, but it will stop the average computer user in the US
 + Session expires after 24hours (there is no logout button/link, just delete the cookie)<br/>Check your browser's session cookie policy<br/>Max session length is on line 8 of [index.php](../blob/master/index.php#L8)
 + No email address required, just a name and password
* Redo the save settings back-end (which fixed a bug)
* Overhaul the imgur uploader
 + Add album support
 + Obsolete imgur key (you couldn't even get version 2 keys anymore as far as I know)
 + Add imgur file manager
* Rearrange configure page
 + Sorry, it may take some getting used to
* Drop redundant code running at page load on the scan page (before scan and after scan)
* Add missing data validation in the paper manager
* Add page for phpinfo
* Spell out the file format name
* Fix single page pdf download size bug
 + Please don't be wrong again
* Better PDF downloading (3 options for both single and multi page)
* Long server names are now trimmed to not cover the logo in the header
* Security upgrades/fixes (mostly fixed issues that were impossible to encounter)
 + Some were theoretically exploitable, upgrade is highly recommended
* Display all numbers under contrast, rotate, etc.
* Scroll bar for imgur uploads codes is now at the top of the codes so you don't hit cancel by mistake
 + If something goes wrong making that happen it reverts to the old way
* Fixed adding parallel scanners
* Add 'Invert Selection' button to 'Bulk Operations'

[PHP Scanner Server 1.3-6](http://www.mediafire.com/?d10l4vl5kl20zkq) ([commit](../commit/6badd8038ea0a3dd383455982014277ab8985228), [commit](../commit/b2c43afb2e02532381da356941fd1a9dcdd10fb4), [commit](../commit/b2c43afb2e02532381da356941fd1a9dcdd10fb4), [commit](../commit/e57494c09003540899a7566c7bf19cd1f1f20eaf), [commit](../commit/dfd9a80da62677f7bafe7b2e058f35bb1eebe055), [commit](../commit/87cccef5d77146d268cd75f452883b11d5cf9ac8), [commit](../commit/9d1b756d2208003b966d8dc07ea6f6205a4782c6), [commit](../commit/f5f2a5cf005ea4aac21be445ca9b55a1987f9282))
* Auto update checker (can be disabled at the top of [index.php](../blob/master/index.php#L6))
* Fix possible error caused by libusb scanners not being plugged in
* Update Imgur icon
* Replace the 'PDF Operations' on the all scans page with 'Bulk Operations'
 + **Windows 7 can't open a bulk zip download using it's stock software, worked fine using peazip**
* Fix issue with Bulk PDF downloads that results in blank pages in some situations
 + If you want to patch 1.3-5:<br>[in download.php on line 39](../blob/140e2012c899b75b5ca0c242a3ca652aa4778454/download.php#L39) ``shell_exec($cmd."/tmp/$file")`` -> ``shell_exec("$cmd+repage /tmp/$file")``
* Email now supports insecure email services
* Email prefix is now auto-configured
* Drop early implementation of border-radius in the css ( ``-moz-``, ``-webkit-``, and ``-o-``)
 + It has been [supported](http://caniuse.com/border-radius) standard for some time now
* Disable Brightness and Contrast previews (Illogical max %, it is literally over 9000)
 + 0% works as expected
 + 100% works as expected
 + 200% is not right it acts closer to what 110% should be
* Fix IE bugs, now IE8 will tell you X feature can't be used when you try to
 + Also made tool tips work in browsers that don't support rgba like IE8
 + Without chrome frameIE8 is works better than it did before
* Use CSS black magic and invented the inverted border radius
* Bring back my long lost ``.htaccess`` file
* Disable CSS columns in IE10
 + Breaks Images and cuts off tool-tips like webkit does
 + Demo: http://iv-calc.99k.org/CSS3_COLUMN_DEMO/
* Spelling fixes

[PHP Scanner Server 1.3-5](http://www.mediafire.com/?ecswc6zyckn2pkz) [[committed](../commit/59e953d8acf0ed6ff098d74da55ee8ef975d192b), [committed](../commit/80c9a5b83f488241dd2d842d6838b0c671cc369c)]
* Update deprecated code in imgAreaSelect's jquery.min.js (Firefox Nightly told me about the issue)
* Implement Rotate preview in browsers that support it (IE is not one of them)
 + Crop is applied before rotate, rotate is disabled onscreen while slowing the rotation preview
* Implement Brightness and Contrast previews (Webkit based only)
 + https://developer.mozilla.org/en-US/docs/Web/CSS/filter
* Implement workaround for CSS column issue on scans page in webkit based browsers
 + The issue hides the tool-tip on the scan preview image
 + Still cuts the edge of the Email tool-tip off
* Better tool-tip for paper sizes menu on scan page
* Fix issue with duplex/ADF scanning caused by stupidity (mine for the record)
* Prevent user from scanning a region without a preview of the scanner bay

[PHP Scanner Server 1.3-4](http://www.mediafire.com/?yiue5da8qq91d5v) [[committed](../commit/ad68035d923c185b88864a9467eebbc62ccfd3b8)]
* Grammar fix on the 'Scanner List' page ``"The $SOURCE supports"`` -> ``"The '$SOURCE' source supports"``
 + ``$SOURCE`` can be ADF, Flatbed, Normal, Auto, Transparency, Negative, etc.
* Different scanner sources can have different values for mode, width, and height (even on the same physical bay @.@)
 + Reorder Scanner options
 + Changes to the 'Scanner List' page
* When deleting all scans do it will real php, not the shell
* Add size info to full scan
* Fix bug with cropping: ``+repage`` goes before ``-crop`` not after
* Add a few more sample scanners (it is a dev feature)
* Add metric measurements to the bay sizes on the 'Scanner List' page via tool-tip
* Add tool-tips to the options on the scan/edit pages
* Change rotate options
* Make old scan deleter to not delete half a file set (Preview + Scan = Set)
* Change default time from 1hr to 24hrs in cleaner.php
* Fix various spelling errors

[PHP Scanner Server 1.3-3](http://www.mediafire.com/?b8m118olo11r4az)
* Fix 1st box header on the 'Access Enabler' page [[Committed](../commit/8e96b3f0dc0ce5e23dd3f434d6694f53b4bd31d4#inc/enabler.php)]
* Make sure required directories exist, if not attempt to create and inform user of issue if needed [[Committed](../commit/2be3efc762e3cb4dea27745a14911f7c22698969#index.php)]
* Add confirm prompt to delete scanner setting [[Committed](../commit/5b758e3548b9880cc4f3cdefd1a509d61ea7a5e1#diff-0)]
* Fix issue with loading saved settings caused by adding the source menu [[Committed](../commit/5b758e3548b9880cc4f3cdefd1a509d61ea7a5e1#diff-2)]
 + Also includes a edit that changed the variable name so something more logical
* Fix issue deleting scanner settings with a ``&`` in the file name [[Committed](../commit/5b758e3548b9880cc4f3cdefd1a509d61ea7a5e1#diff-0)]
* Don't use [eval](http://www.w3schools.com/jsref/jsref_eval.asp) to load saved settings [[Committed](../commit/5b758e3548b9880cc4f3cdefd1a509d61ea7a5e1#diff-1)]
* Add update checker to the 'Configure' page [[Committed](../commit/140e2012c899b75b5ca0c242a3ca652aa4778454)]
* Workaround for libusb based scanners using a non-static device paths [[Committed](../commit/284b33b89826a73d9d5b03548fa5f47042e4fe52#diff-1)]
* Allow user to view help data for each scanner source from the 'Device List' page [[Committed](../commit/be336f5d8878ef6029be1940ed9032339f97408a)]
* Fix missing scanner resolutions (DPI) values due to variation caused by having a Flatbed and ADF scanner on the same hardware [[Committed](../commit/131f8cbcf770e8d5120a2355b0e8489dd2375fd1)]
* Add Duplex support (Double sided scanning) [[Committed](../commit/be336f5d8878ef6029be1940ed9032339f97408a)]

[PHP Scanner Server 1.3-2](http://www.mediafire.com/?j9rajg557xg8px5)
* Fix bug that occurs if the number of configured scanners changes (affected users currently on the scanner page during the change)
* Add change log link to README
* Enhancement for the 'Scanner udev Rule Maker'

[PHP Scanner Server 1.3-1](http://www.mediafire.com/?2jzcbu752cuar5u)
* Scans are deleted from the 'Scanned Files' without reloading the page (unless you are using certain unsupported browsers)
* Now ask for confirmation before deleting individual scans
* Minor touch ups in the code that have no effect on functionality
* Added confirmation prompts to delete all scans, paper settings, and scan settings on the 'Configure' page
* Paper sizes are no longer lost when you change scanners if you did not detect paper sizes
* Added tool tips in the paper size drop-down menu containing metric measurements
* Changed Dpi to DPI in the quality menu
* Support scanners that do not accept a ``--source`` parameter
* Generate a debug console when a page exits from a detected error
* Fix error handling that used old scan file location
* <s>Fix missing scanner resolutions (DPI) values due to variation caused by having a Flatbed and ADF scanner on the same hardware</s>
* Fix errors caused by not having a paper.conf file (it can be generated on the 'Configure' page)
* Fix file name (PHP-Server-Scanner-[version].tar.bz2 -> PHP-Scanner-Server-[version].tar.bz2) (Again)
* Add new access enabler: Scanner udev Rule Maker (better than the old one for USB scanners)

[PHP Scanner Server 1.3-0](http://www.mediafire.com/?2g9rew466e126ik)
* Fix file name (PHP-Server-Scanner-[version].tar.bz2 -> PHP-Scanner-Server-[version].tar.bz2)
 + Line 19 of download.php, it is a easy fix if you want to patch version 1.2-9
  * ``sudo sed 's/-Server-Scanner-/-Scanner-Server-/' -i /path/to/download.php``
  * EDIT: Somehow this change got lost in the update prior to release
* Auto config email port and host based on email address
* Add support for document feeding scanners
* Add basic support for multi-page PDF download
* Add scanning option 'Source' (by product of adding ADF support)
* Add developer feature for simulating scanners that you don't have (Line 5 of index.php)
* Fix where it always said you appear to have over 1 scanner (some how 2 lines got swapped)
* Update phpmailer to 5.2.6
* Increase the low disk space warning setting to 2GB from 100MB (free space is measured)
* Add support for a couple more languages in tesseract that are in Ubuntu 13.04
* No longer jumps to top on the scans page when you click on a pdf download button

[PHP Scanner Server 1.2-9](https://github.com/downloads/GM-Script-Writer-62850/PHP-Scanner-Server/ADF-develmental-copy-of-1.2-9.tar.bz2)
* Typo fixes in README (Along with a couple minor update)
* Updated Scanner Access Enabler from 1.2 to 1.4 (**This will not update your installed version**)
* When no scanner is found it will check if www-data is in the lp group and tell you to read the release notes if it is not
* Added tip in debug console for commands with suppressed output (sudo -u www-data [command])
* Less work for me next time the Scanner Access Enabler gets a update
* Fixed escape sequence issues in debug console (found issues with backslashes)
* Added random [fortunes](http://i.imgur.com/sZSGz.png) to the debug console (can be disabled at the top of index.php)
* Languages for tesseract are now auto-detected and dynamically created
* Debug messages (the Print_Message function in index.php) now works when inserted before the header.php
* Changes to dependencies
 + extra languages in tesseract are now optional
 + added fortune and cosway (optional)
 + noted additional dependencies (basic system ones that are likely in all minimalist linux installs)