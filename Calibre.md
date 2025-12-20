### Synchronization
By default synchronization with a [Calibre Content Server (CCS)](https://manual.calibre-ebook.com/server.html) is with the main Calibre Library. Simply setup the connection details in settings and map the Library to a Bookshelf. Optionally set a download folder. A menu entry on the main menu provides synchronization control. You will need to restart the app to make this menu item visible.

### Virtual Libraries on Calibre
To install the optional code into CCS which provides Virtual Library support,
see [Calibre AJAX extension](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/sync/calibre/ajax_additions.py). If your CCS is running on Linux then it's straightforward. If you're using the CCS binary on Windows you will need to either run the development CCS or do the compilation manually. Both are [documented](https://manual.calibre-ebook.com/develop.html) but are not suited for casual users.
My advice is to run your CCS on a raspberry-pi (or similar NAS devices).

Note that this has become partially obsolete as the same functionality can be organised by applying filters on the book-list. Use what suits you best.
