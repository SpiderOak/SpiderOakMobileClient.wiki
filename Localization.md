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
      - [Example: Localized strings in code](#example-localized-strings-in-code)
      - [Example: Localized strings in templates](#example-localized-strings-in-templates)
      - [Editing - Wrapping literal strings in qq() - Details](#editing---wrapping-literal-strings-in-qq---details)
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
  - [Translation facility: html10n.js](#translation-facility-html10njs)
  - [Translation Files](#translation-files)
    - [Organization of JSON source files](#organization-of-json-source-files)
  - [XLIFF externalization for translator coordination](#xliff-externalization-for-translator-coordination)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Activity-oriented Instructions ##

We use [html10n.js](#translation-facility-html10njs) to implement our app's language localization.

### Editing app strings ###

In our app, localizing strings entails:
* [Wrapping any literal strings the `qq()` function call](#editing---wrapping-literal-strings-in-qq) (`qq()` is our succinct alias for `html10n.get()`),
* [Adding or adjusting translation entries for our primary language(s)](#editing---maintaining-text-translations-in-language-specific-files)
    * After which we [Coordinate with translators](#coordinate-with-translators) to get corresponding updates to our translations
* When new languages are added or existing mappings changes, [Maintaining translation mappings](#editing---maintaining-text-translations-in-language-specific-files) from the wrapped text, as keys, to equivalent, translated strings in each of the language files.

#### Editing - Wrapping literal strings in qq() ####

##### Example: Localized strings in code #####

For the impatient, here's a representative example:

       spiderOakApp.dialogView.showToast({
         title: qq("Server changed to [[server]]",
                   {"server": standardServer}),
         duration: 2000
       });

with an overview of how it works:

* The text is within the `qq()` call is used to retrieve the locality-specific version of the string, and then the indicated substitution is done for the parameter, `server`.
* The object with key "server" maps the name to the value of the variable, named `standardServer`, from the current run-time context.
* The Spanish translation, e.g., for the wrapped text includes:
  * The source key: "Server changed to [[server]]"
  * The translation: "Servidor cambiado a {{server}}"
* Assuming `standardServer` == "spideroak.com" when the expression is evaluated, here's the translated result:

  *Servidor cambiado a spideroak.com*

##### Example: Localized strings in templates #####

Here's an example of localized text in our templates:

          <div class="title">
            {{= qq("About [[SpiderOak]]", {"SpiderOak": s("SpiderOak")})}}
          </div>

* We use the explicit API call even in templates, rather than [the tag-attributes method](https://github.com/SpiderOak/html10n.js#example), to avoid the mess of interleaving `doT.js` and `html10n.js` template syntax.

  Basically, we just do a regular `qq()` call within `doT.js`'s "evalutate this" `{{=` / `}}` brackets.
* In this example, we're passing a custom-brand-resolved string, `s("SpiderOak")`, as the value of the `[[SpiderOak]]` substitution parameter.
* Notice, too, that special terms within the localized string are distinguished using "[[...]]" square brackets. The square brackets are also to avoid collisions with `doT.js` use of curlies. Curlies are used in the language-specific result strings, on the other hand, so `html10n.js`can actually do the parameter substitution.

That's the essentials for formatting localized strings.

##### Editing - Wrapping literal strings in qq() - Details #####

Here are the details, in their full glory.

* `qq()` is our alias for the `html10n.get()` API call.
  * We don't use the default alias, `_`, because that's already well used by [underscore.js](http://underscorejs.org/).
* The text passed to `qq()` is a literal key that is used to find the localized version, in each of the supported languages.

* Special localized-string terms are bracketed for programmatic substitutions, within both the key and the translated text.

    * Our translators understand that terms within brackets are not to be translated by them - they are left unchanged within the translated phrases that they provide.
    * Our localization software provides the means to resolve those bracketed strings to values that we arrange, in a couple of ways.
    * Bracketing is used to distinguish special terms for various purposes:
        * For brand-specific customizations, like "SpiderOak Blue" or a brand name in place of "SpiderOak", pass the brand-substitution value, `s(...)`, as the localization parameter value. E.g.: `qq("Learn more about [[SpiderOak]]&raquo;", {SpiderOak: s("SpiderOak")})`
        * For contextual state, like `server` and `statusCode`, pass the static value as the localization parameter value. E.g.: `qq("Service host changed to [[server]]", {server: newServer})`
        * For trade strings that should not be translated, like `ShareRoom` and `Zero-Knowledge`, bracket them to signal to translators that they should not be changed. We will include only English resolutions of these translations, so they only the English versions appear in the localized text.
            * We gather entries for all non-translated strings in a particular JSON translation file - see [Organization of JSON source files](#organization-of-json-source-files)
            * (For very different languages, like ideograph-based ones, we could provide language-specific refinements, eg so they translate to a phrase that includes both the English version and a language-specific equivalent - like, for Chinese, `Zero-Knowledge (零知识)`.)

* Only some characters are allowed for bracketed terms!
    * Accepted characters: `A-Z`, `a-z`, `_` underscore, `-` dash, and `.` doT.
      * In particular, special terms cannot contain any whitespace.
    * Use CamelCase or accepted_punctuation for phrase-like special terms.
* The characters used to bracket key string terms are different than those used in the resulting localized strings. However, the special terms, themselves, are the same in the key and the localized text.
    * Use "[[...]]" square brackets around the corresponding terms in the key text. This bracketing clearly distinguishes the terms while avoiding collisions that curly braces would present with the bracketing used by `doT.js`, our primary templating machinery.
    * Use "{{...}}" curly brace pairs to bracket special terms *in the translated text*. That's where `html10n.get()` needs them, to actually do the parameter substitutions.
    * Hence, in code and in the localization files, all the translation *key* strings use "[[...]]" square brackets to distinguish special terms, while the localized results, and only those, use "{{...}}" curly brace pairs.

The [html10n javascript API instructions](https://github.com/SpiderOak/html10n.js#javascript-api) has further details on our translation machinery.


#### Editing - maintaining text translations in language-specific files ####

Overview: Our edits are generally in `www/locales/en-GB.json`, `www/locales/en-US.json`, and `www/nontranslate.json`.

* Strings that should *not* be translated go in `www/nontranslate.json`
    * Explained in the non-translated strings topic of the [Organization of JSON source files](#organization-of-json-source-files) section
* The `.json` languages files, used by the app to map app string keys to locality translations
    * One language per file
    * Located in `www/locales` subdir
    * In general we edit only the `en-GB.json` and `en-US.json` files. The other languages files are derived from XLIFF files by which the translators convey their translations.
        * (We occasionally apply corrections directly to the translations.)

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
* The translators will track changes in the `en-GB` version (conveyed to them via 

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
* Use `grunt xliff:to-json` to produce the new json file from the new xliff file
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

### Translation facility: html10n.js ###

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
      - to avoid templating collisions with doT.js

- change language on-the-fly: use browser developer console to change language:
  - while app is running: `html10n.localize(["es", "en"])`
  - some things, like login page, will re-render immediately
  - some will require leaving the page and returning
  - some will re-render only after logging out or hitting the menu-sheet "log-in", including:
    - the menu sheet
    - the preliminary page

### Translation Files ####

* We edit [JSON source files](#organization-of-json-source-strings-files)
    * The JSON sources are what `html10n.js` uses to produce translations
    * Some of the JSON sources are used to derive [XLIFF externalizations which we use to coordinate with translators](#xliff-externalization-for-translator-coordination)

#### Organization of JSON source files ####

- Master file: `www/i18n.json`
    - Index that identifies mappings from language codes to actual files.
    - In addition to the basic mappings, we use those mappings to identify the primary translation for a language code that has varying country-qualified codes.
        - For example, `en-GB` is the preferred code for `en`.
        - This means that we don't have to provide individual aliases for, e.g., the many commonwealth English variants, like `en-AU`, `en-CA`, ..., since `en` is implicitly included, after the country-qualified code, automatically.
        - And non-commonwealth English variants - `en-US` - needs to only contain the strings that are different from those in the `en-GB` collection. Those that are the same will be gotten from the `en` entry that is implicitly included, automatically, after the `en-US` entry.

- Non-translated strings file: `www/nontranslate.json`
    - Any strings which are not supposed to have non-English translations
        - E.g. `Zero-Knowledge` and `ShareRoom`
    - This file consists of entries for these strings, with the translation being identical to the string itself.
    - This file is not included among those from which the translator's XLIFF files are derived.
    - The file is included as the last item on the `html10n.localize()` array, so that bracketed references to the non-translated strings are resolved from it.
    - Hence we don't have to warn the translators not to make exceptions for the non-translated strings - the only instances they see of the strings are bracketed, and they're generally not supposed to translate bracketed strings.

- Language files, in `www/locales/*.json`
    - **FILL THIS IN**

JSON source string nuances:
- doT.js requires that "/" forward slash is escaped with "\" backslash in templates,
  - but those "\" backslashes aren't seen in the JSON externalizations
  - and so aren't needed at all in the source files.
  - good thing, because e.g. xliff conversions necessarily drop them,
  - which would lead to round-trip discrepancies if they're included in the JSON versions.

### XLIFF externalization for translator coordination ###

- Using [grunt-xliff](https://github.com/alex-seville/grunt-xliff).
- Grunt commands to convert JSON to and from XLIFF, XLIFF files to `xliff/`
  - See `xliff/README.md` for basic usage instructions
  - including foilbles:
    - The 'languages' target doesn't work, as far as I can tell.
    - But that's just as well, for our concerns.
* To produce XLIFF files for translators:
    * `grunt xliff:from_json`
    * Derive `xliff/*.xml`, one for each .json in `www/locales/*.json`
    * BEWARE that this will *overwrite* the corresponding .xml files in `xliff` - be sure you've incorporated the translators last batch of changes before doing this.
    * Any time you derive the XLIFF files from the JSON ones:
        * Before checking in the JSON changes, do the reverse conversion, from XLIFF to JSON (see the next superior outline topic), in order to normalize the JSON sources to the layout produced by the XLIFF conversion. This will reduce superfluous change records.
        * Check-in the changes to the XLIFF files, preferably along with checking in the corresponding JSON changes, to keep their histories in sync.
* To incorporate changes in XLIFF files received from translators:
    * `grunt xliff:from_json`
    * Derive `www/locales/*.json`, one for each `xliff/*.xml`
    * BEWARE that this will *overwrite* the corresponding .json files in `www/locales/*.json`
        * This means you really want to "round-trip" (see above) and check in any JSON source changes made locally *before* starting to incorporate changes from translators
        * ... so that we have clear audit-trail for internally originated and externally received changes
        * ... and can thereby clearly reconcile collisions, when necessary.
