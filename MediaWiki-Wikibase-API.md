**HELP: Get_the_contents_of_a_page**

Note: Page versions are needed minus MediaWiki parsing, localised content Templates, etc.

Issue: #139 https://github.com/TIBHannover/climate-knowledge-graph/issues/139

How to: https://www.mediawiki.org/wiki/API:Get_the_contents_of_a_page

## API

https://test.kewl.org/w/api.php

## Standard API wikitext

https://test.kewl.org/w/index.php?title=IPCC:Syr:Longer-report&action=raw

## Parse API wikitext and HTML

https://test.kewl.org/w/api.php?action=parse&page=IPCC%3ASyr%3ALonger-report&prop=wikitext&formatversion=2&format=json

https://test.kewl.org/w/api.php?action=parse&page=IPCC%3ASyr%3ALonger-report&prop=text&formatversion=2&format=json

## Additional APIs

Target page parts

https://www.mediawiki.org/wiki/Extension:TextExtracts

Exchange text, removing localised content: Templates, local links, etc

https://www.mediawiki.org/wiki/Extension:InterwikiExtracts

The book extension also oututs HTML

https://www.mediawiki.org/wiki/Extension:PdfBook

---

