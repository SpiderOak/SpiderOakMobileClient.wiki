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
  - [Revise how app locality is detected](#revise-how-app-locality-is-detected)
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

##### Editing app literal strings - Details #####

* `qq()` is our alias for the `html10n.get()` API call.
    * Not `_` - that's already for [underscore.js](http://underscorejs.org/).
    * We use the explicit API call even in templates to avoid the mess of interleaving `doT.js` and `html10n.js` template syntax.
* `qq()`'s first argument is the string to be localized.
    * It's a key which maps to the localized translation of the string.
    * 
* `qq()`'s key string can include <code>[[</code>...<code>]]</code> bracketed terms.
    * The bracketed terms are targets for programmatic substitutions, satisfied either by:
        * a mapping passed as the second argument to `qq`
        * or by recursive translation of the special term, itself.
    * Translators do not translate the terms within brackets.
        * But they change the brackets to `{{...}}` curly braces instead of squares.
        * The translated-string curly braces are what `html10n.js` actually uses to do substitions for the special terms.
    * Hence, in code and in the localization files, all the translation *key* strings use <code>[[...]]</code> square brackets to distinguish special terms, while the localized target strings, and only those, use <code>{{...}}</code> curly brace pairs.
    * Only a few special characters are allowed in bracketed terms!
        * Accepted characters: `A-Z`, `a-z`, `_` underscore, `-` dash, and `.` doT.
        * In particular, special terms cannot contain any whitespace.
    * The bracketed terms are for a few distinct purposes:
        * For contextual state, like `server` and `statusCode`, pass the value as the localization parameter value.
            * E.g.: `qq("Service host changed to [[server]]", {"server": newServer})`
        * For brand-specific customizations, like the app title being "SpiderOak Blue" in Blue builds, or a brand name in place of "SpiderOak": pass the brand-substitution value, `s(...)`, as the parameter value.
            * E.g.: `qq("Learn more about [[SpiderOak]]&raquo;", {SpiderOak: s("SpiderOak")})`
        * For trade strings that should not be translated, like `ShareRoom` and `Zero-Knowledge`, bracket them to signal to translators that they should not be changed.
            * English-to-English entries for these non-translated strings are collected in a special JSON localization file. This file is not passed to the translators, keeping these localizations English-only.
            * See [Organization of JSON source files](#organization-of-json-source-files) for more details.
            * (For very different languages, like ideograph-based ones, we could provide more natively recognizable, language-specific refinements.
                * E.g. so they translate to a phrase that includes both the English version and a language-specific equivalent - like, for Chinese, `Zero-Knowledge (零知识)`.)


The [html10n javascript API instructions](https://github.com/SpiderOak/html10n.js#javascript-api) has further details on our translation machinery.

#### Editing - maintaining text translations in language-specific files ####

XXX:
    * The basic task is actually simple - edit the `en-GB` (and maybe `en-US`) JSON files, and get revisions from translators.
    * I should also include hints about:
        * editing the JSON
        * recognizing and debugging JSON file load errors
        * normalizing the files with an xliff round-trip
    * most of the rest, below, should go into a implementation-details section.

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

Mostly, we just ask the translators to provide a new language, based on our English master (`en-GB`). Case #2 describes an existing exception, which can serve as a model if we eventually implement others.

1. When adding a new, completely distinct language, we:
    * Determine the proper code for the language. (Use the unqualified code, if you can. Reasons to use a country-qualified code may be best handled by case #2.)
    * Ask the translator to send a new XLIFF file for the language code
    * [Register the derived JSON file in the master index](#register-a-new-translation-file-in-the-apps-master-index)
    * (Ensure that local changes to the translation files are committed or otherwise preserved.)
    * Include the new XLIFF `.xml` file in the `xliff` subdir
    * Run `grunt xliff:to_json` to produce the derived JSON file.
        * Also run `grunt xliff:from_json` before committing changes, to normalize the XLIFF version.
    * Confirm then commit the changes.
2. Sometimes, the new language is just a minor variant on an existing one, with only a few strings that need to be maintained separately. This is so for the `en-US` variant of the Commonwealth English base, `en-GB`.
    * Decide which variant is going to serve as the primary
        * [Register](#register-a-new-translation-file-into-the-apps-master-index) that variant in `www/i18n.json` under the unqualified code
        * [Register](#register-a-new-translation-file-into-the-apps-master-index) the secondary under its explicitly qualified code.
    * For example, we might register `www/locales/es-ES` => `es` and `www/locales/es-MX` => `es-MX`.
    * Include in the secondary language's JSON file only those strings which are different than those in the primary.

#### Register a new translation file in the app's master index ####

In either case, the new files will be situated in `www/locales` and:

* entries for the new file need to be included in the master index, `www/i18n.json`. Follow the conventions for the existing entries in the new one you create.

### Revise how app locality is detected ###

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
