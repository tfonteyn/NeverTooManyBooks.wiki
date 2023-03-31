### First time users
- Update the Amazon URL used for searches to your local/preferred one by going to "Settings", under the "Search" category, select "More..." then "Amazon" and update the URL. Make sure it's a fully valid URL including the https part.

- You should configure the list of search-sites (search-engines) to reflect your usual book-genre. Go to "Settings", under the "Search" category, "Websites". Enable/disable and move them up or down the priority list. This can also be adjusted on-the-fly on search-screens.

- If you have no need for any specific fields, go to "Settings", scroll down to the advanced section, and select "Field Visibility". The lending-facility can also be enabled/disabled in this section.

- ISBN versus Barcode: All search-sites support ISBN lookup; some also support 'Barcode'. The latter is specifically for books where the barcode MAY be different from the ISBN (yes, this happens).

### Importing from Book Catalogue

Importing a Book Catalogue "bcbk" backup file is supported after converting the "bcbk" file (which is a "tar" archive) to a "zip" file. 
Just use any app which can open tar files and save zip files.
When zipping, make sure the "INFO.xml", "books.csv" and all cover files are at the top level of the "zip" file.
Preference and style files cannot be imported; don't add them (they will be ignored).

### Network issues

- This application will make DNS lookups and use http/https to connect to internet sites. If you have any firewall, DNS (e.g. personalDNSfilter) or other blockers make sure to add this app to the permitted list.

- Slow network access? Adjust timeouts for individual web-sites: "Settings", under the "Search" category, select "More...".

### Advanced
- To install the optional Calibre code which provides Virtual Library support,
see [Calibre AJAX extension](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/sync/calibre/ajax_additions.py)




