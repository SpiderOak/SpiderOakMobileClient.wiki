The application includes a build-time customization facility by which selected media and configuration elements can be substituted for the standard ones. The eligible substitutions are described by a configuration file, such that any files in a particular directory with names matching one of the entries will be copied to platform build locations, as designated in the configuration entry, at the end of the build preparations phase.

The facility is implemented using a cordova after_prepare build hook script: [.cordova/hooks/after_prepare/customize.js](https://github.com/SpiderOak/SpiderOakMobileClient/blob/master/.cordova/hooks/after_prepare/customize.js)

The key configuration file is json form: [custom/elements.json](https://github.com/SpiderOak/SpiderOakMobileClient/blob/master/custom/elements.json):

The customization repertoire is extended by adding new item entries.

The facility is used by including items with file names (and content) matching one of the entries, in the folder specified by the ``GetCustomElementsFrom`` field, and doing a build.

Here's the format of the ``custom/elements.json`` configuration file:

* ``Purpose``: describe the file
* ``GetCustomElementsFrom``: designate the directory for the custom versions
* ``Items``: an array of the customization candidate elements. Each element consiste of:
  * Either ``FileName`` or the combination of ``SourceFileName`` and ``TargetFileName``: the name of the file as it exists in the ``GetCustomElementsFrom`` folder and the target folder. ``FileName`` is used when the name is the same in both places. If it needs to have different names, use ``SourceFileName`` and ``TargetFileName``, respectively.
  * ``TargetFolder``: where in the build tree, relative to the respective platform roots, the target file belongs.
  * ``Format``: Description of the file content medium, for the integrator (the facility doesn't check)
  * ``Purpose``: More info for the integrator
  * ``Platforms``: To which platforms the custom content belongs

The custom_config.js item provides the means to override default application configuration. It replaces the standard custom_config.js file, which in turn is used to extend the default config.js file.  Thus, it replaces any settings in the standard custom_config.js, and overrides just those settings it includes from the standard config.js.
