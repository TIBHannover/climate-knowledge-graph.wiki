## Manual, help, FAQ, and wikitext

* https://www.mediawiki.org/wiki/Manual:Contents
* https://www.mediawiki.org/wiki/Help:Contents
* https://www.mediawiki.org/wiki/Manual:FAQ

See also, basic intruductions: https://workingwithmediawiki.com/book/ 

## MediaWiki

#### Content admin

* Categories used for tracking: https://www.mediawiki.org/wiki/Help:Tracking_categories

#### Files and images

##### Files setup (Images)

1. Enable upload: https://www.mediawiki.org/wiki/Manual:Configuring_file_uploads php.ini `file_uploads = On ` and LocalSettings.php `$wgEnableUploads = true; # Enable uploads`
2. Enable licence:

### Checklist

| Item  |  Status |  Tested by and date | Test link |
|---|---|---|--- |
| File upload  | Works  |  Simon 2026-02-10 | [File:Turin.jpg](https://test.kewl.org/wiki/File:Turin.jpg) |
| Licence enables  |   |   | |

##### Images

https://www.mediawiki.org/wiki/Help:Images

#### Formatting 

https://www.mediawiki.org/wiki/Help:Formatting

#### Managing Pages, etc.

* Cache - https://www.mediawiki.org/wiki/Manual:Purge `http://example.org/wiki/Main_Page?action=purge`

Add this to URL to purge cache: `?action=purge`

#### Categories

##### Help 

Basics

* Categories are used for Tags in MediaWiki. See: https://workingwithmediawiki.com/book/chapter5.html
* https://www.mediawiki.org/wiki/Help:Categories

Notes

* There are special categories used for content admin (tracking) https://www.mediawiki.org/wiki/Help:Tracking_categories
* Categories can be hidden




## Wikibase

### Labels and description

Instructions for CKG style guide (how to use them).

Rule of thumb: The combination of Label, Description, and Aliases are to provide understanding of what the data object is. Keep label as a short title or name of item. Descriptions are for context. Preferably reusing a source title/name and information for the the fields - this makes job easier and keeps information cleaner.

NB: Check related schemas and assemble a sample set of comparisons fo implementation for Wikidata.

#### Label - A label should be a concise name for an item.

If it needs to be longer than a few words, it is recommended to use the description field to provide additional context rather than extending the label itself.

#### Description

* Provides context.
* Alias: And codes needed for cataloguing or identifying items can go in Alias.

#### Use case: Report and report chapters

* Wiki: Project Books schema used as guidance
* Label 5 words or so
* Labels use publishers DOI report or chapter title as retreived by API, unless the titles are not satisfactorily fomatted. Reports use responsible party + title of report, and Chapters - title of chapter. Issue #181
* Description is: Report - title of report ; Chapters (Sections) responsible party + title of report

### Schemas used

* Book - https://www.wikidata.org/wiki/Wikidata:WikiProject_Books
