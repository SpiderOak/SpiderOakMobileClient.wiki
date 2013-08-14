The application includes a build-time customization facility by which selected media and configuration elements can be substituted for the standard ones. The eligible substitutions are described by a configuration file, such that any files in a particular directory with names matching one of the entries will be copied to platform build locations, designated in the configuration entry, at the end of the build preparations phase.

The facility is implemented using a cordova after_prepare build hook script: [.cordova/hooks/after_prepare/20-customize.js](https://github.com/SpiderOak/SpiderOakMobileClient/blob/master/.cordova/hooks/after_prepare/20-customize.js)

The key configuration file is json form: [custom/elements.json](https://github.com/SpiderOak/SpiderOakMobileClient/blob/master/custom/elements.json):

* 