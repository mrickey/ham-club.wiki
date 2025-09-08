# Big Picture Items
* Develop a mobile app that would give club members easy access to club information...on their phone
* Each club would control their information in the app
* The app will periodically check the club website for updates
* Develop the app using Flutter so it will be easy to create iOS and Android apps
* Full support for large screen devices (tablets and Chromebooks)
* Instead of each club creating their own app, they can use this app.


# Major Capabilities
* Please remember this is is from some brainstorming, no functionality promises are being made.
* Repeater List
* Access to club calendar (.ics files)
* List of nets (is this redundant with the calendar?)
* URLs or Links to club resources (name/value pairs)
  * website
  * portals (like reflectors or other dashboards)
  * social media
  * reference material (club handbook, etc.)
* VoIP info (Echolink, IRLP, AllStar, Hams Over IP, Amateur Wire)
* Club Logo

# Initial Thoughts
* The club would prepare a file, likely a JSON file, that would be hosted on their website (or other location)
* The app would load that file and store the information locally
* The app would be able to load a file like this for multiple clubs
* The app will present the information
  * list of repeaters
    * filter by modes
    * order by proximity
  * repeater map
  * calendar of events
  * Links

# Future ideas
* Wordpress plug-in
  * Shortcodes
    * Show a repeater list
    * Show a repeater map
  * admin section to maintain the file
* logging for nets
  * special mode for simplex nets
* Chat app



