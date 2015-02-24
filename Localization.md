# SpiderOak Mobile Client App Localization Maintenance #

- This is a work-in-progress - the document, as are the translations procedures, themselves.

<!-- doctoc: https://github.com/thlorenz/doctoc,
     Get it: npm install -g doctoc
     Use it: doctoc Localization.md -->
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Activity-oriented Instructions](#activity-oriented-instructions)
  - [Editing app strings](#editing-app-strings)
    - [Editing - Wrapping literal strings in qq()](#editing---wrapping-literal-strings-in-qq)
      - [Elaborate localized string example](#elaborate-localized-string-example)
    - [Editing - maintaining text translations in language-specific files](#editing---maintaining-text-translations-in-language-specific-files)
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

We use [html10n.js](#translation-facility-html10njs) to implement our app's language localization.

### Editing app strings ###

In our app, localization strings entails:
* [Wrapping any literal strings the `qq()` function call](#editing---wrapping-literal-strings-in-qq) (`qq()` is our succinct alias for `html10n.get()`),
* [Maintaining translation mappings](#editing---maintaining-text-translations-in-language-specific-files) from the wrapped text, as keys, to equivalent, translated strings in each of the language files.

#### Editing - Wrapping literal strings in qq() ####

We use the explicit API call everywhere, even in templates, to avoid complications managing contention between html10n's template syntax and the `dotjs` syntax of our templates.

* `qq()` is our succinct alias for `html10n.get()`. (We don't use `_` because we already used that for [underscore.js](http://underscorejs.org/).)
* The text passed to `qq()` is a literal key used to find the localized version.

Some literal terms are bracketed for programmatic substitutions, within the key and translated text.

* Bracketing distinguishes special terms for various purposes:
    * For brand-specific customizations, like "SpiderOak Blue" or a brand name in place of "SpiderOak", pass the brand-substitution value, `s(...)`, as the localization parameter value.
    * For contextual state, like `server` and `statusCode`, pass the static value as the localization parameter value.
    * For trade strings that should not be translated, like `ShareRoom` and `Zero-Knowledge`, bracket them to signal to translators that they should not be changed. We will include only English resolutions of these translations, so they only the English versions appear in the localized text.
        * (When we implement drastically different languages, like ideograph-based ones, we could provide language-specific refinements that include both the English versions and a language-specific equivalent, like `Zero-Knowledge (零知识)` for Chinese. This would be easy to implement by including such entries for the terms among that language's translations.)
* Use `{{` / `}}` curly brace pairs to bracket special terms in the translated text. That's what `html10n.get()`  uses to do the parameter substitutions.
* Use `[\[` / `]]` square brackets around the corresponding terms in the key text. This bracketing clearly distinguishes the terms while avoiding collisions that curly braces would present with the bracketing used by `dotjs`, our general templating mechanism.

Not all characters are accepted for the special terms!

- Accepted characters: `A-Z`, `a-z`, `_` underscore, `-` dash, and `.` dot.
- Spaces are *not* allowed. The *resulting translations* can include spaces, of course.
- So use CamelCase or accepted_punctuation for phrase-like special terms, to be similar to keep as similar to the English result as you can without using spaces.

* (The [html10n javascript API instructions](https://github.com/SpiderOak/html10n.js#javascript-api) has further details.)

##### Elaborate localized string example #####
This example embodies many aspects of the above instructions. Also see the many examples in the existing translations.

* E.g., app.js includes (as of this writing) this dialog with a localized string:

         spiderOakApp.dialogView.showToast({
           title: qq("Server changed to [[standardServer]]",
                     {standardServer: standardServer}),
           duration: 2000
         });

* E.g., the Spanish translation for the wrapped text includes:
  * The source key: "Server changed to [[standardServer]]"
  * The translation: "Servidor cambiado a {{standardServer}}"
* Assuming standardServer == `spideroak.com`, here's the translated result:
  * `Servidor cambiado a spideroak.com`

#### Editing - maintaining text translations in language-specific files ####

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

### Establish a new translation language ###

Some language translations differ from others by only a fraction of the strings, so that the translations file needs to only include the strings that depart from the primary. See [Add a new translation language which refines an existing one](#add-a-new-translation-language-which-refines-an-existing-one).

Other translations files must contain the comprehensive set of strings, being either independent or primary for a language code: [Add a new, independent or primary translation language](#add-a-new-independent-or-primary-translation-language)

#### Register a new translation file into the app's master index ####

In either case, the new files will be situated in `www/locales` and:

* entries for the new file need to be included in the master index, `www/i18n.json`. Follow the conventions for the existing entries in the new one you create.

#### Add a new, independent or primary translation language ####

Ask the translators to return a new XLIFF .xml file for the translation:

* Based on the current XLIFF vesion of the master source, `xliff/en-GB.xml`
  * Be sure to update the XLIFF version of that file the translator gets is current by following the instructions in [Convey current versions of strings for translation](#convey-current-versions-of-strings-for-translation).
* Situate the new xliff file in the `xliff/` subdir.
* Use **xliff-to-json** to produce the new json file from the new xliff file
* Hook up the new .json file [Register a new translation file into the app's master index](#register-a-new-translation-file-into-the-apps-master-index) for instructions hooking the new translation file into the master index.

(A handy command to create a new .json file that is a copy of the master en-GB.json but with empty translation target string, from when I was considering that avenue for initiating a new translation:

    cat en-GB.json | sed -e 's/^\([^\"].*": "\)[^\"]*",$/\1",/' > xx-YY.json

)

#### Add a new translation language which refines an existing one ####

For example, American English - `en-US` - is a refinment of Great British English - `en-GB` - so that `en-US.json` contains only those strings that differ from the ones in `en-GB.json`. If the local language is `en-US`, that value will be included by virtue of `navigator.language`, and `en` will also be (see `src/helpers/localizer.js`). `en` is mapped to `en-GB.json` by `www/i18n.json`.

* See [Register a new translation file into the app's master index](#register-a-new-translation-file-into-the-apps-master-index) for hooking up a new translation file.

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
