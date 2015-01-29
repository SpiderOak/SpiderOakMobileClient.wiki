# SpiderOak Mobile Client App Localization Maintenance #

<!-- doctoc: https://github.com/thlorenz/doctoc,
     Get it: npm install -g doctoc
     Use it: doctoc Localization.md -->
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Activity-oriented Instructions](#activity-oriented-instructions)
  - [Change or add app strings](#change-or-add-app-strings)
    - [App string example with brand-customized parameter](#app-string-example-with-brand-customized-parameter)
  - [Add Language](#add-language)
  - [Change the way app locality is detected](#change-the-way-app-locality-is-detected)
  - [Coordinate with translators](#coordinate-with-translators)
    - [Instructions for the translators](#instructions-for-the-translators)
    - [Convey current versions of strings for translation](#convey-current-versions-of-strings-for-translation)
    - [Receive and incorporate translated strings from trasnlators](#receive-and-incorporate-translated-strings-from-trasnlators)
- [Implementation Specifics](#implementation-specifics)
  - [JSON source strings](#json-source-strings)
    - [Translation facility: html10n.js](#translation-facility-html10njs)
  - [JSON source string files organization](#json-source-string-files-organization)
  - [Source strings externalization for translator coordination: XLIFF](#source-strings-externalization-for-translator-coordination-xliff)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Activity-oriented Instructions ##

### Change or add app strings ###

See the example at the bottom of this section for an embodiement of these instructions, or the myriad examples in our existing translations.

* Apply app string changes or additions to `www/locales/en-US.json`
  * See [Convey current versions of strings for translation](#convey-current-versions-of-strings-for-translation) for conveying the changes to the translator.
  * See [Add Language](#add-language) for adding a new translation language.
* Use `window.qq()` - or, just `qq()` - as an succinct alias for `html10n.get()`.
* Use the explicit [JavaScript API](https://github.com/SpiderOak/html10n.js#javascript-api) form, everywhere, for obtaining translated strings
  * (We use the explicit API form in templates, rather than [the tag-attributes method](https://github.com/SpiderOak/html10n.js#example), to avoid complexity interspersing with, and colliding with, dot.js syntax.)
* Use the entire English text of the source string as keys
  * And where there will be curly "{{...}}" parameter substitution brackets in the translation strings, use "\[\[...\]\]" square brackets in the source. (This also is necessary to avoid dot.js syntax collisions.)
* For White-label custom string substitutions:
  * Have a parameter substitution in the string for the custom string,
  * and pass the custom substitution as the value for the parameter substitution.

#### App string example with brand-customized parameter ####
  * app.js includes (as of this writing) this dialog with a localized string:

           spiderOakApp.dialogView.showToast({
             title: qq("Server changed to [[standardServer]]",
                       {standardServer: standardServer}),
             duration: 2000
           });

  * The Spanish translation includes:
    * This source key: "Server changed to [[standardServer]]"
    * This translation: "Servidor cambiado a {{standardServer}}"
  * Assuming standardServer == `spideroak.com`, here's the translated result:
    * `Servidor cambiado a spideroak.com`

### Add Language ###

  ***

### Change the way app locality is detected ###

See the code described in [Translation facility: html10n.js](#translation-facility-html10njs).

### Coordinate with translators ###

#### Instructions for the translators ####

* We will provide the translations we already have as XLIFF .xml files
  * One file per language.
* The parts of the strings that should not be changed in the translation: 
  * HTML syntax (tags and tag attributes) should not be preserved as-is
  * The strings within "[[...]]" square brackets should be preserved in the translated versions, but the square brackets should be replaced by "{{...}}"
* When in doubt, please see already done items for plenty of examples, or feel free to ask us for guidance.

#### Convey current versions of strings for translation ####

* Use `grunt xliff:from_json` to produce a full set of the translation files in the `xliff` subdirectory.
  * It's a good idea to commit the 

#### Receive and incorporate translated strings from trasnlators ####

## Implementation Specifics ##

### JSON source strings ###

#### Translation facility: html10n.js ####

- [html10n.js](https://github.com/SpiderOak/html10n.js)

- our own fork, for bug fixes and custom tailoring

- html10n hookup in `src/helpers/localizer.js`
  - via the `window.localizer.prepareHtml10n()` function.
    - Invoke this function in the `spiderOakApp.ready()`, early.
  - See the function documentation and code for full details.
  - Tries the values of navigator.language and navigator.userLanguage
    - Followed by the fall-back default "en-US".
  - Aliases `html10n.get()` to `window.qq()`, which is what we use in code.
    - We only use explicit call form, `.qq()`
      - Not using html10n tag attributes inclusion form in templates
      - to avoid templating collisions with dot.js

- change language on-the-fly: use browser developer console to change language:
  - while app is running: `html10n.localize("es")`
  - some things, like login page, will re-render immediately
  - some will require leaving the page and returning
  - some will re-render only after logging out or hitting the menu-sheet "log-in", including:
    - the menu sheet
    - the preliminary page

### JSON source string files organization ###

- Master file: `www/i18n.json`
  - Index that identifies mappings from various 
JSON source string nuances:
- dot.js requires that "/" forward slash is escaped with "\" backslash in templates,
  - but those "\" backslashes aren't seen in the JSON externalizations
  - and so aren't needed at all in the source string files.
  - good thing, because e.g. xliff conversions necessarily drop them,
  - which would lead to round-trip discrepancies if they're included in the JSON versions.

### Source strings externalization for translator coordination: XLIFF ###

- Using [grunt-xliff](https://github.com/alex-seville/grunt-xliff).
- Grunt commands to convert JSON to and from XLIFF, XLIFF files to `xliff/`
  - See `xliff/README.md` for instructions
  - including foilbles
    - 'languages' doesn't work as far as I can tell
    - but that's better for us.
