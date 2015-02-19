# SpiderOak Mobile Client App Localization Maintenance #

- This is a work-in-progress - the document, as are the translations procedures, themselves.

Pending Notes:

- Syntax provisions to describe:
  - Parameter bracketing
    - Square vs curly:
      - Bracket Source parameters using "[["/"]]" square brackets
      - Bracket Source parameters using "{{"/"}}" curly brackets
    - Accepted parameter characters:
      - `A-Z`, `a-z`, `_` underscore, `-` dash, and `.` dot.
      - Spaces are *not* allowed.
      - ... but the source strings don't need to be the same as the targets
      - ... so use camel case or accepted punctuation for phrase-like parameters.
  - Bracket strings that are not intended to be translated.
    - E.g. `[[Zero-Knowledge]]`
    - We will only need (null-change) "translations" for them in the fall-through base en-GB
    - ... *except* in those cases where we want to provide a cue, particularly in languages with different characters sets.
      - E.g., if/when we do Chinese, we might include this translation for `Zero-Knowledge`:
        - "Zero-Knowledge": "Zero-Knowledge (零知识)"

<!-- doctoc: https://github.com/thlorenz/doctoc,
     Get it: npm install -g doctoc
     Use it: doctoc Localization.md -->
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Activity-oriented Instructions](#activity-oriented-instructions)
  - [Change or add app strings](#change-or-add-app-strings)
    - [Elaborate localized string example](#elaborate-localized-string-example)
  - [Establish a new translation language](#establish-a-new-translation-language)
    - [Register a new translation file into the app's master index](#register-a-new-translation-file-into-the-apps-master-index)
    - [Add a new, independent or primary translation language](#add-a-new-independent-or-primary-translation-language)
    - [Add a new translation language which refines an existing one](#add-a-new-translation-language-which-refines-an-existing-one)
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

### Editing app strings ###

Localized strings in our application entail a few distinct elements:

* The literal text in code or templates, including any parameters for variable substitutions
    * We use the explicit API form, even in templates
        * `qq()` is our succinct alias for `html10n.get()`
        * in templates, use `{{= qq(...)}}`
    * In the text keys (the strings which are passed to `qq()`), enclose words which are to be subject to substitution as parameters, in `[[`/`]]` doubled square brackets.
        * The target translated strings, where the substitutions actually happen, will have the parameters bracketed using `html10n`'s `{{`/`}}` curly braces.
        * We don't use curly braces in the key strings in order to avoid collisions with `dot.js` template syntax.
        * To handle [white-label substitutions](https://github.com/SpiderOak/SpiderOakMobileClient/wiki/White-label-App-Customization#Application_text_substitutions), make the white-label substitution expressions values of `html10n` parameters. For example:

            > qq("About [[SpiderOak]]", {"SpiderOak": s("SpiderOak")})

* The `.json` translations files, used by the app to map app string keys to locality translations
    * One language per file
    * Located in `www/locales` subdir
* The XLIFF `.xml` files, for conveying translations to and from the translators
    * Located in `xliff` subdir
    * Derived from JSON versions using `grunt xliff:from_json`
    * Produce `.json` files from XLIFF using `grunt xliff:to_json`
        * This will overwrite the JSON versions, so be sure their content is committed or already represented in the XLIFF versions (eg, for a round-trip normalization)
    * "Round trip normalization": Before committing `.json` changes, do a round trip, from the JSON files to the XLIFF `.xml` files then back to JSON.
        * This way, you can check in the corresponding XLIFF changes simultaneously
        * And you also normalize the JSON files to the output produced by the XLIFF-to-JSON process, to avoid spurious whitespace differences from hand-edited lines in the JSON versions.

[The example](#elaborate-localized-string-example) at the bottom of this embodies most aspects of these instructions. And see the many examples in the existing translations.

* Apply app string changes or additions to `www/locales/en-GB.json`
    * See [Convey current versions of strings for translation](#convey-current-versions-of-strings-for-translation) for conveying the changes to the translator.
      * See [Add Language](#add-language) for adding a new translation language.
* Use `window.qq()` - or, just `qq()` - as a succinct alias for `html10n.get()`.
* Use the explicit [JavaScript API](https://github.com/SpiderOak/html10n.js#javascript-api) form, everywhere, for obtaining translated strings
  * (We use the explicit API form in templates, rather than [the tag-attributes method](https://github.com/SpiderOak/html10n.js#example), to avoid complexity interspersing with, and colliding with, dot.js syntax.)
* Use the entire English text of the source string as keys
  * And where there will be curly "{{...}}" parameter substitution brackets in the translation strings, use "\[\[...\]\]" square brackets in the source. (This also is necessary to avoid dot.js syntax collisions.)
* For White-label custom string substitutions:
  * Have a parameter substitution in the string for the custom string,
  * and pass the custom substitution as the value for the parameter substitution.

#### Elaborate localized string example ####
  * E.g., app.js includes (as of this writing) this dialog with a localized string:

           spiderOakApp.dialogView.showToast({
             title: qq("Server changed to [[standardServer]]",
                       {standardServer: standardServer}),
             duration: 2000
           });

  * E.g., the Spanish translation includes:
    * This source key: "Server changed to [[standardServer]]"
    * This translation: "Servidor cambiado a {{standardServer}}"
  * Assuming standardServer == `spideroak.com`, here's the translated result:
    * `Servidor cambiado a spideroak.com`

### Establish a new translation language ###

Some language translations differ from others by only a fraction of the strings, so that the translations file needs to only include the strings that depart from the primary. See [Add a new translation language which refines an existing one](#add-a-new-translation-language-which-refines-an-existing-one).

Other translations files must contain the comprehensive set of strings, being either independent or primary for a language code: [Add a new, independent or primary translation language](#add-a-new-independent-or-primary-translation-language)

#### Register a new translation file into the app's master index ####

In either case, the new files will be situated in `www/locales` and:

* entries for the new file need to be included in the master index, `www/i18n.json`. Follow the conventions for the existing entries in the new one you create.

#### Add a new, independent or primary translation language ####

I think the best way to do this will be to ask the translators to return a new XLIFF .xml file for the translation:

* Based on the current XLIFF vesion of the master source, `xliff/en-US.xml`
  * Be sure to update the XLIFF version of that file the translator gets is current by following the instructions in [Convey current versions of strings for translation](#convey-current-versions-of-strings-for-translation).
* Situate the new xliff file in the `xliff/` subdir.
* Use **xliff-to-json** to produce the new json file from the new xliff file
* Hook up the new .json file [Register a new translation file into the app's master index](#register-a-new-translation-file-into-the-apps-master-index) for instructions hooking the new translation file into the master index.

(A handy command to create a new .json file that is a copy of the master en-US.json but with empty translation target string, from when I was considering that avenue for initiating a new translation:

    cat en-US.json | sed -e 's/^\([^\"].*": "\)[^\"]*",$/\1",/' > xx-YY.json

)

#### Add a new translation language which refines an existing one ####

For example, American English - `en-US` - is a refinment of Great British English - `en-GB` - so that `en-US.json` contains only those strings that differ from the ones in `en-GB.json`.

* See [Register a new translation file into the app's master index](#register-a-new-translation-file-into-the-apps-master-index) for instructions hooking the new translation file into the master index.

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
