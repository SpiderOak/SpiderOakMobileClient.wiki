White-label customization organizes the tailoring of application packaging and operational customization in application "brand" packages.

``grunt brand`` commands configure your app repository clone for a particular brand, and then Cordova's automated build hooks incorporate custom operational and appearance parameters for that brand in subsequent application builds.

This document describes how to use these features, including the commands, customization data, and procedures by which they are applied.

(We'll use ``./`` to denote the repository clone's root directory.)

## Selecting Among Application Package Brands

The ``grunt brand`` commands set or reveal the currently selected brand context of your clone. That context persists until you change the with another ``grunt brand`` setting command (or you manually alter the symlink by which the setting is implemented):

* ``grunt brand``: indicate the currently selected brand, according to the value of the symlink ``./custom/brand``, and also indicate the selection of available brand configurations according to the directories present in ``./custom/brands/``.
* ``grunt brand:<brand name>``: Configure the app repositor clone so that its ``./custom/brand`` symlink points to the desired brand packaging in the subdirectory of ``./custom/brands/`` named ``<brand name>``. It's an error if there is no such subdirectory.
* ``grunt brand:-``: Iff the app repository clone has no currently configuration, then configure it for the default (SpiderOak) brand. If there is a valid, established brand, this informs you of that fact, and what it is. (This is command is used at the end of ``npm install``, so that installing ensures there is some brand configuration, without disrupting the current one, if any.)
* ``grunt brand:!``: Reassert the current brand configuration, going through the whole process, including reconstituting the cordova platforms, etc.

If the none of the ``./custom/brands`` subdirectories have the specified brand name, then an error is emitted, and also a listing of the subdirectories.

If the ``grunt brand:...`` command causes changes of the brand configuration (or reasserts the current one), then the project manifests for the various platforms are synthesized from templates and interpolation of brand-specific values.  Then the cordova platforms are reconstituted, so that they reflect those brand-specific values.

The structure of adjustments to the respective platform-specific manifests is specified by the ``./custom/brand_elements.json`` file. It refers to brand-specific values specified by the currently-configured ``./custom/brand/project_config.json``.

The ``./custom/brand_elements.json`` is an array whose top-level elements are, themselves, arrays that each specifies the interpolations for each platform manifest or other cordova-platform configuration file. The format these manifest specifications is:

 * The path of the manifest file, relative to the repository root
 * An array of interpolations specifications, each of which identifies:
   1. The particular ``./custom/brand/project_config.json`` field into which the value will be interpolated
   2. The tag of the manifest file identified by this path specification.
      The path specification is interpreted according to the type of the manifest file - an elementtree XPath-style path for XML files, and a PList field for plist files.
   3. An optional attribute identifier, for XML manifests where the value is to be interpolated into the targeted tag attribute, rather than its text content.

The ``./custom/brand/project_config.json`` fields are named by element (i.) in the ``./custom/brand_elements.json``, mentioned just above. They identify the particular brand-specific values to be interpolated into the manifests. Here are the fields:

 * ``whatsthis``: Informal description of the file, for human readers
 * ``projectName`` The single-word label for the project - no white-space or punctuatino.
 * ``description`` Very brief, one-sentence description of the software.
 * ``identifier`` The reverse-domain notation, globally-unique software identifier. This identifier will be used for all platform builds *except* Android and iOS, which, for legacy reasons, have their own, distinct identifier fields.
 * ``androidIdentifier``: the reverse-domain notation identifier specifically for the Android platform builds.
 * ``iosIdentifier`` The reverse-domain notation identifier specifically for the iOS platform builds.

(Having the manifest structure of manifest changes specified in ``./custom/brand_elements.json``, separate from and referring to the specific values to be interpolated in ``./custom/brand/project_config.json``, means that we generally will not have to change already existing interpolation specifications when new brands **or** platforms are added. The only time we will need to go back and change already existing ``./custom/brands/<brand name>/project_config.json`` is when a new platform requires a new field type.)

``./custom/brands/`` is where the ``grunt brand:<brand name>`` command looks for the named brand directory. That's the place to gather the various brands for which you want to build your application. Copy, clone, or symlink directories containing your various brands' artifacts within it.

The package manifests are synthesized when the ``grunt brand:<path>`` command is issued. The other, operational and appearance brand-specific settings are fetched from brand configuration files and applied when application builds are done. The rest of this document describes these operational and appearance brand configurations.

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

**NOTE WELL**: Do **not** customize app strings by making changes to <code>www/customAppStrings.json</code>, but instead make changes to a copy that you put in <code>custom/brands/<brand name>/customAppStrings.json</code>.  Then the content-file substitutions facility, described [below](White-label-App-Customization#application-content-file-substitutions), will substitute the custom copy for the default ``www/customAppStrings.json`` in the build, at build time.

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
  * ``Phase`` - defaults to ``build``, for standard build configurations, or ``package`` for manifest-related actions to take in preparing the package for building.
  * Either ``FileName`` or the combination of ``SourceFileName`` and ``TargetFileName``: the name of the file as it exists in the ``GetCustomElementsFrom`` folder and the target folder. ``FileName`` is used when the name is the same in both places. If it needs to have different names, use ``SourceFileName`` and ``TargetFileName``, respectively.
  * ``TargetFolder``: where in the build tree, relative to the respective platform roots, the target file belongs.
  * ``Format``: Description of the file content medium, for the integrator (the facility doesn't check)
  * ``Purpose``: More info for the integrator
  * ``Platforms``: To which platforms the custom content belongs

``custom_config.js`` overrides default application configuration. It replaces the standard ``custom_config.js`` file, which in turn is used to extend the default ``www/config.js`` file.  Thus, it replaces any settings in the standard custom_config.js, and overrides only those settings from the standard ``config.js``.
