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
    - [Editing app literal strings](#editing-app-literal-strings)
      - [Editing app literal strings - Examples](#editing-app-literal-strings---examples)
      - [Editing app literal strings - Details](#editing-app-literal-strings---details)
    - [Editing - maintaining text translations in language-specific files](#editing---maintaining-text-translations-in-language-specific-files)
  - [Establish a new translation language](#establish-a-new-translation-language)
    - [Register a new translation file in the app's master index](#register-a-new-translation-file-in-the-apps-master-index)
    - [Add a new, independent or primary translation language](#add-a-new-independent-or-primary-translation-language)
    - [Add a new translation language which refines an existing one](#add-a-new-translation-language-which-refines-an-existing-one)
  - [Change the way app locality is detected](#change-the-way-app-locality-is-detected)
  - [Coordinate with translators](#coordinate-with-translators)
    - [Instructions for the translators](#instructions-for-the-translators)
    - [Convey current versions of strings for translation](#convey-current-versions-of-strings-for-translation)
    - [Receive and incorporate translated strings from trasnlators](#receive-and-incorporate-translated-strings-from-trasnlators)
- [Implementation Specifics](#implementation-specifics)
  - [Translation facility: html10n.js](#translation-facility-html10njs)
    - [html10n.js hookup](#html10njs-hookup)
    - [Language code provisions](#language-code-provisions)
  - [Translation Files](#translation-files)
    - [Organization of JSON source files](#organization-of-json-source-files)
  - [XLIFF externalization for translator coordination](#xliff-externalization-for-translator-coordination)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Activity-oriented Instructions ##

We use [html10n.js](#translation-facility-html10njs) to implement our app's language localization.

### Editing app strings ###

In our app, localizing strings entails:
* [Editing app literal strings](#editing-app-literal-strings)
* [Adding or adjusting translation entries for our primary language(s)](#editing---maintaining-text-translations-in-language-specific-files)
    * After which we [Coordinate with translators](#coordinate-with-translators) to get corresponding updates to our translations
* When new languages are added or existing mappings changes, [Maintaining translation mappings](#editing---maintaining-text-translations-in-language-specific-files) from the wrapped text, as keys, to equivalent, translated strings in each of the language files.

#### Editing app literal strings ####

##### Editing app literal strings - Examples #####

For the impatient, here are a few examples:

<table style="width: 720px">
<tr>
<th> Localized string in code </th>
<th> Localized string in templates </th>
</tr>
<tr>
<td>
<pre>
qq("Server changed to [[server]]",
   {"server": standardServer});
</pre>
</td>
<td>
<pre>
&lt;div class="title">
  {{= qq("About [[SpiderOak]]",
         {"SpiderOak": s("SpiderOak")})
  }}
&lt;/div>
</pre>
</td>
</tr>
<tr>
<td>
Spanish rendering: <blockquote> Servidor cambiado a spideroak.com </blockquote>
</td>
<td>
Spanish rendering: <blockquote> Acerca de SpiderOak Blue </blockquote>
</td>
</tr>
<tr>
<td>
<li> Based on the Spanish translation language file mapping the key <code>"Server changed to [[server]]"</code> to <code>"Servidor cambiado a {{server}}"</code>
<li> and <code>standardServer</code> having the run-time value <code>"spideroak.com"</code> when the expression is evaluated
</td>
<td>
<li> We do an explicit API <code>qq()</code> call (rather than library package's tag-attributes method) within <code>doT.js</code>'s "evaluate this" <code>{{=</code> / <code>}}</code> brackets.
<li> The custom-brand-resolved string, <code>s("SpiderOak")</code>, happens to resolve in the build to <code>"SpiderOak Blue"</code>, and is included by being passed for the value of the <code>{{SpiderOak}}</code> substitution parameter.
</td>
</tr>
</table>

See the following section for full details.

##### Editing app literal strings - Details #####

* `qq()` is our alias for the `html10n.get()` API call.
  * We don't use the default alias, `_`, to leave it for [underscore.js](http://underscorejs.org/).
  * We use the explicit API call even in templates to avoid the mess of interleaving `doT.js` and `html10n.js` template syntax.
* The text passed to `qq()` is a literal key that is used to find the localized version in each of the supported languages.

* Special localized-string terms are bracketed for programmatic substitutions, using different bracket characters within the translation key and the translated target text.

    * Terms within brackets are not to be translated. The translators understand that the bracketed strings are to be included unchanged - with their brackets - the the translated strings.
    * Our localization software provides the means to resolve those bracketed strings to values that we arrange, in a couple of ways - bracketing is used to distinguish special terms for various purposes:
        * For brand-specific customizations, like the app title being "SpiderOak Blue" in Blue builds, or a brand name in place of "SpiderOak": pass the brand-substitution value, `s(...)`, as the localization parameter value. E.g.: `qq("Learn more about [[SpiderOak]]&raquo;", {SpiderOak: s("SpiderOak")})`
        * For contextual state, like `server` and `statusCode`, pass the static value as the localization parameter value. E.g.: `qq("Service host changed to [[server]]", {server: newServer})`
        * For trade strings that should not be translated, like `ShareRoom` and `Zero-Knowledge`, bracket them to signal to translators that they should not be changed. We will include only English resolutions of these translations, so only the English versions appear in the localized text.
            * We gather entries for all non-translated strings in a particular JSON translation file, which is not passed to the translators - see [Organization of JSON source files](#organization-of-json-source-files)
            * (For very different languages, like ideograph-based ones, we could provide language-specific refinements, e.g. so they translate to a phrase that includes both the English version and a language-specific equivalent, so it is more natively recognizable - like, for Chinese, `Zero-Knowledge (零知识)`.)

* Most special characters are not allowed for bracketed terms!
    * Accepted characters: `A-Z`, `a-z`, `_` underscore, `-` dash, and `.` doT.
    * In particular, special terms cannot contain any whitespace.
    * Use CamelCase or accepted_punctuation for phrase-like special terms.
* The characters used to bracket key string terms are different than those used in the translation target strings. However, the special terms, themselves, are the same in the key and the localized text.
    * Use <code>[[...]]</code> square brackets around the corresponding terms in the key text. This bracketing clearly distinguishes the terms while avoiding collisions that curly braces would present with the bracketing used by `doT.js`, our primary templating machinery.
    * Use <code>{{...}}</code> curly brace pairs to bracket special terms *in the translated text*. That's where `html10n.get()` needs them, to actually do the parameter substitutions.
    * Hence, in code and in the localization files, all the translation *key* strings use <code>[[...]]</code> square brackets to distinguish special terms, while the localized results, and only those, use <code>[[...]]</code> curly brace pairs.

The [html10n javascript API instructions](https://github.com/SpiderOak/html10n.js#javascript-api) has further details on our translation machinery.


#### Editing - maintaining text translations in language-specific files ####

Overview: Our edits are generally in `www/locales/en-GB.json`, `www/locales/en-US.json`, and `www/nontranslate.json`.

* Strings that should *not* be translated go in `www/nontranslate.json`
    * Explained in the non-translated strings topic of the [Organization of JSON source files](#organization-of-json-source-files) section
* The `.json` language-specific files, used by the app to map app string keys to locality translations
    * One language per file
    * Located in `www/locales` subdir
    * Each file includes a JSON object which maps the English key strings to the respective target language strings.
        * The source and target strings can include bracketed terms, which are to be preserved, unchanged, in the target strings, as described in the [Editing app literal strings - Details](#editing-app-literal-strings---details) section.
    * In general we edit only the `en-GB.json` and `en-US.json` files. The other languages files are derived from XLIFF files which we get from the translators.
        * (We do make changes to other JSON language files when we are alerted to corrections. For them, we need to do a round-trip to XLIFF and back, to comprehensively check in the changes.)

* The XLIFF `.xml` files, for coordinating translations with the translators.
    * Located in `xliff` subdir
    * Derived from JSON versions using `grunt xliff:from_json`
    * Produce `.json` files from XLIFF using `grunt xliff:to_json`
        * This will overwrite the JSON versions, so be sure the JSON content is already committed, or already represented in the XLIFF versions (eg, for a round-trip normalization, see next).
    * "Round trip normalization": Before committing `.json` changes, e.g. to the English strings, do a round trip conversion from the JSON files to the XLIFF `.xml` files then back to JSON.
        * This way, you can check in the corresponding XLIFF changes simultaneously
        * In the process you also normalize the JSON files to the output produced by the XLIFF-to-JSON conversion, thereby avoiding subsequent spurious whitespace differences for the hand-edited lines in the JSON versions.

* Apply app string changes or additions to `www/locales/en-GB.json`
    * The translators are tracking differences from prior versions, so we can change existing entries in-place, to communicate revisions.
    * Just append new strings to just above the last entry.
    * Make sure you're using the right characters for bracketing parameters in source (<code>[[...]]</code>) vs. target (<code>{{...}}</code>) strings.
    * See [Convey current versions of strings for translation](#convey-current-versions-of-strings-for-translation) for conveying the changes to the translator.
    * See [Add Language](#add-language) for adding a new translation language.

### Establish a new translation language ###

We can get a 

We have yet to fully resolve how best to arrange our coordination with the translators when dealing with languages that represent small variations from other languages. We have established our practices for dealing with languages that constitute wholly new additions, and for dealing with English variations, so I'll detail those provisions so we can best adapt their techniques to the new situation, as it clarifies.

1. When adding a completely new language, we:
    * Determine the proper code for the language
    * Ask the translator to send a new XLIFF file for the language code
    * [Add an entry to the master index](#register-a-new-translation-file-in-the-apps-master-index) for the derived JSON file that will be produced by `grunt xliff:to_json`.
2. 

        * We use an unqualified language code unless the language is a variation on another language we already have.
        * In the latter case, we need to decide whether one or the other languages is going to act as a primary, and add the secondary as an explicitly qualified variant.
        * For example, we might have `es` and `es-MX` as a secondary variant.

In all of the cases, we need to ensure that the added language is [accounted for in the master index of translations]

To add languages which 
Some language translations differ from others by only a fraction of the strings, so that the translations file needs to only include the strings that depart from the primary. See [Add a new translation language which refines an existing one](#add-a-new-translation-language-which-refines-an-existing-one).

Other translations files must contain the comprehensive set of strings, being either independent or primary for a language code: [Add a new, independent or primary translation language](#add-a-new-independent-or-primary-translation-language)

#### Register a new translation file in the app's master index ####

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

#### html10n.js hookup ####

* Our code for `html10n.js` in `src/helpers/localizer.js`
    * `window.localizer.prepareHtml10n()` does most of the work
        * It invoked early in `spiderOakApp.ready()`
        * Registers the active languages, via `html10n.localize()`
            * See [Language code provisions](#language-code-provisions)a
        * Binds a "go" function to trigger on html10n `localized` event
            * including setting the `moment.js` locale
            * and setting some critical document language characteristics
- debugging: can use browser developer console to change language on the fly:
     - E.g., while app is running: `html10n.localize(["es", "en"])`
     - A few things will not be re-rendered until traversing to the login page:
         - the menu sheet
         - the preliminary page
     - some things, like login page, will re-render immediately
     - some will require leaving the page and returning

#### Language code provisions ####

The app's language configuration has some important intricacies.


The `html10n.localize()` array argument provides, in effect, a "search-path" for resolving localized strings, with the prospective sources earlier in the path taking precedence over the latter ones. 

We prime the html10n machinery (see [html10n.js hookup](#html10njs-hookup)) to use the local language (as reported by the browser), if available, and fall-through to `en-GB`. Strings not provided by one translation, in a particular session, may be provided by one that has lower precedence in that session. Some strings are only provided by a special pseudo-translation, included in all sessions.

Here are the specifics:

1. The first-precedence language prospect is the one identified by the local language code as conveyed by either `navigator.language` or `navigator.userLanguage`.
2. Any language prospects for which we have no translation are skipped. However, if the skipped code is a qualified one (e.g., `es-MX`), then, by #3, the unqualified code (e.g. `es`) is still tried.
3. Any language prospect that has the form of a qualified language code - for example, `en-GB` is for the English language qualified by the Great Britain country code - is implicitly followed by the unqualified language code.
    * Thus, e.g., `es-ES` and `es-MX` will both also include `es`.
4. Finally, `www/nontranslate.json` is included at the end of all translation source load paths, so the (identity) resolutions of the strings are available in all cases.

Item 3, implicitly including the non-qualified version of a language code, in effect immediately after the qualified version, enables some important features:

* Because of this, for those languages for which we have only one variant, they're registered under just the unqualified code. At least in this early stage, that applies to most of our language entries: `de`, `es`, `fr`, `pt`, and `ru`.
* Only our English variants are currently qualified, because we *have* variants within a major (`en`) code.
* Since more English variants derive from the "Commonwealth English" `en-GB`, that is our fall-through language.
    * Thus, the `en-GB` fall-through is used for any locations for which we lack any other translation.
    * Plus, our `en-US` translation actually only includes the strings that differ from the `en-GB` tranlsation, since the `en-GB` translation, as fall-through, will be used for any strings not satisified by `en-US`.
* Other, non-English translations with multiple variants can use a similar scheme, where the full translation occupies the unqualified slot, and the minor variant is registered with full qualification. For example, if `es-MX` has just a few differences from `es-ES`, then `es-ES` could be registered as just `es`, and the `es-MX` need include only the strings that are distinct from `es-ES`. Since `es` is implicitly included immediately after `es-MX`, then the items missing from `es-MX` will be resolved via `es` ==> `es-ES`.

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
