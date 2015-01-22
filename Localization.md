# SpiderOak Mobile Client App Localization Maintenance #

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Activity-oriented Instructions](#activity-oriented-instructions)
  - [Change or add app strings](#change-or-add-app-strings)
    - [Change or add app strings in templates](#change-or-add-app-strings-in-templates)
    - [Change or add app strings in code](#change-or-add-app-strings-in-code)
  - [Change or add app strings](#change-or-add-app-strings-1)
  - [Coordinate with translators](#coordinate-with-translators)
    - [Deliver current versions of strings for translation by translators](#deliver-current-versions-of-strings-for-translation-by-translators)
    - [Receive and incorporate translated strings from trasnlators](#receive-and-incorporate-translated-strings-from-trasnlators)
- [Implementation Details](#implementation-details)
  - [JSON source strings](#json-source-strings)
    - [Translation facility: html10n.js](#translation-facility-html10njs)
  - [JSON source string files organization](#json-source-string-files-organization)
  - [Source strings externalization for translator coordination: XLIFF](#source-strings-externalization-for-translator-coordination-xliff)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Activity-oriented Instructions ##

### Change or add app strings ###

#### Change or add app strings in templates ####

  ***

#### Change or add app strings in code ####

  ***

### Change or add app strings ###

  ***

### Coordinate with translators ###

#### Deliver current versions of strings for translation by translators ####

  ***

#### Receive and incorporate translated strings from trasnlators ####

## Implementation Details ##

### JSON source strings ###

#### Translation facility: html10n.js ####

- [html10n.js](https://github.com/SpiderOak/html10n.js)

- our own fork, for bug fixes and custom tailoring

- html10n hookup in `src/helpers/localizer.js`
  - *** precedence / fall-through
  - *** normalize langs to lower-case names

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
- only using explicit call form, `.get()` embodied in our app as `.qq()`
  - Not using html10n tag attributes inclusion form in templates
  - to avoid collision with dot.js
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
