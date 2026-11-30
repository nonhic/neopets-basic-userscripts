# neopets-basic-userscripts
Basic userscripts to be used in tampermonkey (tested on Chrome) on neopets dot com to make little things easier. :)

## training-quick-course.user.js
This script creates shortcuts to start training courses at all three schools for each of your pets, with updated code to support the recent security upgrades to the Ninja Training page which makes use of GM.set/getValue to store your chosen pet/course and sets it up accordingly on the course select page.  Should be compatible with or without Premium.

## quick-pet-change.user.js
This script creates shortcut buttons to change your active pet on the various wheels pages and at Ye Olde Fishing Vortex.  It also mutes the wheels by default, which can be disabled if desired.  The script uses the modern Fetch API to make an asynchronous HTTP request of the Quickref page to collect images of all of your pets which are turned into pretty buttons on the target pages, greying out the active pet's image for convenience.  By default, the pet change window opens in a new tab to be compatible with mobile, but this can be changed to a popup window in the settings if you mostly use desktop.
