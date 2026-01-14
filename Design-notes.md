_**This is a living document and may contain outdated information and broken source code links.**_
_**If you come across such, please feel free to log a new issue.**_


### A very brief summary what is needed to add search-sites.

Searching for books needs a "SearchEngine" which is one or more interfaces from
[SearchEngine](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/searchengines/SearchEngine.java)

Resolving Authors is really the same logic, but kept in a separate class/interface
so cross-use between sites can be done.
[AuthorResolver](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/searchengines/AuthorResolver.java)

There is a list of steps documented to add a "SearchEngine" in the class docs:
[EngineId](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/searchengines/EngineId.java)

A very simple example of a "SearchEngine" is BookFinder. 
The site is not enabled in app releases because it's too limited, but I use it for testing.
[BookFinderSearchEngine](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/searchengines/bookfinder/BookFinderSearchEngine.java)

An example of an Author resolver:
[DatabazeKnihAuthorResolver.java](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/searchengines/databazeknih/DatabazeKnihAuthorResolver.java)

If the site has an API, extend 
[SearchEngineBase.java](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/searchengines/SearchEngineBase.java)

If the site will need scraping the HTML, extend
[JsoupSearchEngineBase](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/searchengines/JsoupSearchEngineBase.java)

But... the real work start using the "selectors" from the [JSoup](https://jsoup.org) library,
in particular the 
[selector-syntax](https://jsoup.org/cookbook/extracting-data/selector-syntax)

May look daunting, but a lot of the code is similar between the engines so can be copied
and adapted. The jsoup selector parsing and extracting (often with regex's) 
is the tedious work. Firefox/Chrome "Inspect page" is your first stop obviously
to understand the page you want to parse.