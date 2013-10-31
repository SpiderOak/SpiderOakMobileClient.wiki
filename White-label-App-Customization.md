The application includes (mostly) build-time customization facilities, by which selected text, media, and configuration elements can be substituted for the standard ones. With a few exceptions, the substitutions are done at build-time, and organized so that it is simple to add the custom elements, collectively, to the build, in order to make it easy to maintain the custom elements separately from the application.

## Application Text Substitutions

``src/helpers/customStrings.js`` implements a facility for substituting custom strings for standard ones. It provides a function, abbreviated as window.s(), by which the strings to be replaced are expressed in code and templates.  The subject strings are compared against the collections dictated by some json configuration files, in decreasing order of precedence:

* ``www/customAppStrings.json``
* ``www/appStrings.json``

Subject strings not found in either file are returned as is.

<dl>
<dt> To commission a particular string for customization: </dt>
<dd> Include the default string text and its presentation in <code>www/appStrings.json</code>. That file thereby serves as a comprehensive repertoire of the all the available customizable strings.
</dd>
<dd> Refer to the string in program and template text by using a call to the <code>s</code> function, passing the default form of the string as the parameter.
<ul>
<li> E.g., in regular js code: <code>s("SpiderOak Hive")</code></li>
<li> or in a template: <code>{{= s("SpiderOak Hive") }}</code></li>
</ul>
</dd>

<dt> To provide a version of the string's presentation for a particular custom build: </dt>
<dd> Provide an entry for that string in <code>custom/brand/customAppStrings.json</code>.</dd>
</dl>

**NOTE WELL**: the intended means for customizing strings is not to make changes to <code>www/customAppStrings.json</code>, but instead make changes to a copy that you put in <code>custom/brand/customAppStrings.json</code>.  Then the content-file substitutions facility, described [below](White-label-App-Customization#application-content-file-substitutions), will substitute the custom copy for the default ``www/customAppStrings.json`` on in the build, at build time.

## Application Package (Manifest) Customizations

## Application Content-File Substitutions

This customization facility replaces application settings and media files with ones having particular names found in a particular directory, set aside for the purpose.

Specifically, the eligible substitutions are described by a configuration file, such that:

  * any files in a particular directory
  * with names matching one of the configuration file entries
  * will be copied to platform build locations as designated in the configuration entry
  * at the end of the build preparations phase.

The facility is implemented using a cordova after_prepare build hook script: [.cordova/hooks/after_prepare/customize.js](https://github.com/SpiderOak/SpiderOakMobileClient/blob/master/.cordova/hooks/after_prepare/customize.js)

The content-file substitutions configuration file is json: [custom/elements.json](https://github.com/SpiderOak/SpiderOakMobileClient/blob/master/custom/elements.json):

The customization repertoire is extended by adding new entries.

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
