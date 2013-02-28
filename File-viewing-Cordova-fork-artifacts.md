Tommy implemented fixes for cordova Filetransfer.download arguments, to enable proper binary file downloads on earlier Android versions (which don't support xhr2). I'm going to [attach the artifacts zip file here](cordova-android-fork.zip), for safe keeping and easy access by others, until the Cordova 2.6.0 release, when his developments will be integrated.

To situate the artifacts:

1. Unzip the archive somewhere
2. Replace ./platforms/android/libs/cordova-.jar with the one in "libs" (will be 2.5.0RC1 until we can pull master with the changes)
3. replace ./platforms/android/assets/www/cordova.js with the one in "assets/www/"