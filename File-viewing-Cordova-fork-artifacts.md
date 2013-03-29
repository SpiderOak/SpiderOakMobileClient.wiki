Tommy implemented fixes for cordova Filetransfer.download arguments, to enable proper binary file downloads on earlier Android versions (which don't support xhr2). Until the Cordova 2.6.0 release, when Tommy's developments will be integrated, fetch [the artifacts as a zip file](https://spideroak.com/browse/share/devgeeks/spideroak) (navigate into the SpiderOak folder, then hit the *Download* button by the Cordova folder), and follow these instructions to situate the artifacts:

1. Unzip the Cordova archive somewhere
2. Replace ./platforms/android/libs/cordova-*.jar with the one in "libs" (will be 2.5.0 until we can pull master with the changes)
3. replace ./platforms/android/assets/www/cordova.js with the one in "assets/www/"