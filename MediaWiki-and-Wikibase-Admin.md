## Manual, help, FAQ, and wikitext

* https://www.mediawiki.org/wiki/Manual:Contents
* https://www.mediawiki.org/wiki/Help:Contents
* https://www.mediawiki.org/wiki/Manual:FAQ

## MediaWiki

### Checklist

| Item  |  Status |  Tested by and date | Test link |
|---|---|---|--- |
| File upload  | Works  |  Simon 2026-02-10 | [File:Turin.jpg](https://test.kewl.org/wiki/File:Turin.jpg) |
| Licence enables  |   |   | |

### Setup

#### Files and images

##### Files

1. Enable upload: https://www.mediawiki.org/wiki/Manual:Configuring_file_uploads php.ini `file_uploads = On ` and LocalSettings.php `$wgEnableUploads = true; # Enable uploads`
2. Enable licence:

##### Images

https://www.mediawiki.org/wiki/Help:Images



#### Formatting 

https://www.mediawiki.org/wiki/Help:Formatting

#### Managing Pages, etc.

* Cache - https://www.mediawiki.org/wiki/Manual:Purge `http://example.org/wiki/Main_Page?action=purge`

Add this to URL to purge cache: `?action=purge`

## Wikibase