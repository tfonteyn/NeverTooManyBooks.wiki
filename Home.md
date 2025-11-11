# First time users

- You should configure the list of search-sites (data sources for searches) to reflect your usual book-genre. Go to "Settings", under the "Search" category, "Websites". Enable/disable and move them up or down the priority list. This can also be adjusted at any time on search-screens from their options-menu.

- From the same "Websites" screen, tap the settings icon on top of the page, and on the next page choose "Amazon" and update the Amazon URL used for searches to your local/preferred site. Make sure it's a fully valid URL including the **https://** part.

- If you have no need for any specific fields, go to "Settings", scroll down to the "Advanced" section, and select "Field Visibility" and disabled any fields you don't care about. 

- The lending-facility can also be enabled/disabled in the "Advanced" section.

- If you're migrating from the app "Book Catalogue", please see [importing-from-book-catalogue](https://github.com/tfonteyn/NeverTooManyBooks/wiki#importing-from-book-catalogue)

# Styles
Styles are a very powerful way of customizing the main book list. Access them from the main menu panel "Booklist Styles".
There are two types: "Built-in" and "User-defined". You cannot change a built-in Style. Instead you duplicate it, give it a custom name and edit that copy.
There is A LOT of customization possible. I'll add examples here as and when I get specific questions, but the best thing is just to experiment with them.
Note that Styles are set for each bookshelf. So you can sort/style each bookshelf individually.

### All Styles versus Preferred Styles.
By default no styles are _preferred_ and the Styles option menu (icons in the task-bar of the main screen) will show all of them.
Once you add/modify a Style, it will be flagged as _preferred_.
Open the menu panel and select "Booklist Styles" (read the 'tip').
Select or deselect styles (using the check-box on each row) and move them up/down with the "2-bars" icon button.
Selected styles are _preferred_ and will show in the options menu providing a shorter/easier menu.
The _greyed_ row will be the actual selected Style; which obviously you can change on the book list using the options menu again.

### Default Style settings versus User-defined Style settings.

The defaults are used by all built-in Styles and can be modified through "Settings", scroll to the "Style" category, and select "Edit default settings".
When you modify a Style, i.e. **clone** a Style to customize it to your individual taste/needs, you will get a copy of the default settings **at that time**. In other words, the settings are **copied** and **not** inherited. Modifying a default **will** affect all built-in Styles, but will **not** affect already created User-defined Styles.

### Show a book in the list under all of its authors.
Suppose you added a book with 2 or more authors. By default you will only see the primary author in the book list.
Open the menu panel and select "Booklist Styles" (read the 'tip').
If you haven't done this before, the top one is the default "Author, Series". Either long-click or use the menu button on the row (3-dots) and choose 'duplicate'. Modify the name to something that suits you. Click OK and read the 'tip'.
Scroll down... to the setting: "Show books with multiple authors"
Switch that ON and you get "under each owner".
When returning to the book-list, you will now see all authors on individual rows, and that single book will appear once under each.

### Sorting by field on the book-level
In the style settings, under "List", the option "Sorting" allows flexible asc/desc sorting on a per-field basis. This allows books to be custom sorted within the style-group they belong to.
There is an important fact to remember though: any fields you sort on, **must** also be (manually) enabled in the setting "Book Details shown in the list".
This may become an automatic setting in a future version.

### Track your reading progress / Read|Unread status

By default you can flag books as _Read_ or _Unread_ (and set start/end dates).
If you want to keep more details on your reading-progress you can configure individual styles to either present the _Read|Unread_ flag, or to allow you to enter a raw percentage, i.e. _0..100%*_, or a percentage based on the current and total pages, e.g. _page 56 of 345_ .
To choose locate the switch under "Track your progress" in the Style settings.

From the main book-list, you use the Book (popup) menu to quickly set _Read|Unread_ while from the Book details you get, depending on the above configuration, access to the detailed reading-progress fields. 

# Filters

Filters are available from the main book list screen in the options menu.
They are set and stored on a Bookshelf, i.o.w. different bookshelves can/will have different filters. They allow you to tune which books will be shown in the current Bookshelf list.
You can for example set a filter to only show Books in a specified format (e.g. Hardcovers), books in a specific edition (e.g. First Edition) and many more options. Filters are always combined as a logical **AND** for now.

# Identifiers

Books and authors can have Identifiers assigned to them. They consist of a "key" (e.g "goodreads", "asin", ...) and a "value" (a number or alphanumeric code). They represent an id for the book/author as used by an external website. The app has about 2 dozen of them build in, but new ones can be added automatically as fetched during a book search, or manually by the user. When available, menus will show up providing "View on..." links to take you to the book/author on that site.
<br>From "Settings" you have access to an editor for the Identifer key, name and the urls. **EDIT CAREFULLY!** The 'site' URL is informational only. The book and author url's **SHOULD NOT BE MODIFIED** unless you are absolutely sure of what you are doing. They act as direct links to a specific book/author on the site. Here is an example:

    https://openlibrary.org/books/%s

The "%s" is a placeholder for the actual Identifier value.
As an example, suppose a book has an "openlibrary" identifier with value "OL26456609M", then the link becomes:

    https://openlibrary.org/books/OL26456609M

When in doubt, do not change them, or log an [issue](https://github.com/tfonteyn/NeverTooManyBooks/issues) and ask for advice.    

# Tags

From "Settings" you have access to an editor for all tags used.
It also allows you to construct rules which will automatically substitute tags with one or more other tags, or delete them from new books altogether.
Some useful examples are builtin.

# Barcode scanning

Starting from version 7.8.0, the camera will by default use a linear zoom of 30% and has auto-focus enabled.
For most devices this should result in faster scanning.

If there is a need to tune these, you can access "Settings", scroll down to the "Edit" section, and choose "Barcode Scanner".
Options available:
- "Zoom Control" can be enabled, which will result in showing a slider to manually adjust the zoom while scanning.
- "Auto-focus" can be switched off if desired.

Whether you need either of these options, will depend on your device camera.



# Importing & Exporting

## Importing from Book Catalogue

Importing a Book Catalogue "bcbk" backup file is supported after converting the "bcbk" file (which is a "tar" archive) to a "zip" file. 
- Use any application (easiest on a PC/Mac) which can open "tar"files and save "zip" files.
- When zipping, make sure the "INFO.xml", "books.csv" and all cover files are at the top level of the "zip" file.
- Preference and style files cannot be imported; don't add them (they will be ignored).
- Import the resulting zip into NTMB; it will get recognized automatically.

## Importing from Goodreads

Go to the Goodreads [Import/Export](https://www.goodreads.com/review/import) page and export your collection to a CSV file.
Then simply use the standard "Import" menu option in NTMB to import that CSV file. Note that images will need to be added manually, or by using the "Update books" / "Update fields" menu options.

## Using the "Synchronize deleted books" option during import.

Starting in 4.5.0, each time you delete a book its internal unique identifier is stored in a "deleted-books" list. This allows using 2 or more devices to properly synchronize such deletions.
But this also means that when you delete a book inadvertently, and restore a previous backup, it will **stay** deleted even after the import.
To prevent this and force the import of such a deleted book, two manual steps are needed:
- Go to "Settings", scroll to the bottom, and select "Maintenance". From the menu, select "Clear the deleted books history"
- Go to "Import", select the file/backup you want to import, and make sure to **disable** "Synchronize deleted books" before starting the import.
A future version will simplify this.

## Why is there a manual backup option ?

The data itself is backed up by the usual Android & Google services. But the cover images are excluded for the simple reason that they would likely and quickly exceed the default quotas of those backup services. Hence the need for a manual backup.
Secondly, it's the easiest way to sync your collection between multiple device; just make a backup, and import it on the other device and vice versa.

# Data source notes

Not all sources are listed here, only those which needs some clarification.

## Bibliotece.pl

The site is not actually listing books: i.e. paper, audio, ebook, ...
It is listing works: a "title", which can represent multiple books.
(This is similar to LibraryThing)
This may cause the following fields to list more or incorrect data for _your_ specific edition.
- Searching by title may return the wrong ISBN number.
- There may be multiple publishers listed.
- The publication dates may be incorrect.
- the list of tags is the combined list of all editions. 
  See the section on [tags](#tags) above for possible mitigations.
- the cover image may be incorrect. Correct this manually.

# FAQ

## ISBN versus Barcode

All search-sites support ISBN lookup; some also support 'Barcode'. The latter is specifically for books where the barcode MAY be different from the ISBN (yes, this happens).

## I can't add images. I tap on the "camera" icon and nothing happens.

You need to long-press the icon/image, then a menu will pop-up with all options on how to add/edit/delete images. 

## Setting read-start and read-end dates.

- Either on the list or the book details screen (NOT in edit-mode), tap the "read" status button and the book will be marked "read" and the end-date will be 'today'.
- In edit-mode for a book:
  - tap the "read" status button and the behaviour is as above.
  - tap "read-start-date" to select any date; this does not affect the end-date or the status
  - tap "read-end-date" and select a date **range** "start -> finish" + the status is set to 'read'.

## What is this "Is complete" flag I see on Authors and Series?

It's a very simple flag you can use to indicate you have all books you want from a particular Author. Similarly for the Series: you have all books in that Series. Both will show as a double check-mark in lists allowing you to quickly view this status.

## Network issues

- This application will make DNS lookups and use http/https to connect to internet sites. If you have any firewall, DNS (e.g. personalDNSfilter) or other blockers make sure to add this app to the permitted list.
- Slow network access? Adjust time-outs for individual web-sites: "Settings/Websites", and tap the settings button on the top of the screen.

## Clearing all data / starting with an empty database
Make sure you close NeverTooManyBooks. Go to the Android system settings, and select "Apps" and navigate to the list of installed apps. Find this app, and open the details (depends on android version and device on how this is called and where exactly it is). It should have a line "Storage", click that and you should see a button "clear data" : this will clear ALL data related to the app. Careful! Then open (or install) again and it should be a clean/new install.

## Android permissions.

Other than (obviously) internet access to fetch book-data, you will be prompted to grant the app permission to use the camera which is needed to scan barcodes. This is all most users will need.

When using the lending-functionality, there is an **optional** permission requested to access your contacts. When lending out a book, you can type in the name of the person you lend the book to, or, when granted permission, you can select from the list of your contacts.
Keep in mind this is **only** used for this purpose, and is entirely **optional**. Please see the [the source code](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/dialogs/entities/lender/EditLenderDelegate.java) for all details.

## NeverTooManyBooks contains ACRA - is this a tracker?

No. The integrated [ACRA](https://www.acra.ch/) framework catches unexpected errors, retrieves [some context data and log files](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/App.java#L132) but in <strong>no</strong> circumstances sends this data anywhere. Should a fatal error occur, a dialog will be shown prompting you to save the crash-report to your <strong>local device storage</strong> only. It is then entirely up to the user to 1) log a github issue + 2) inspect or edit the crash-report, and optionally 3) upload the saved crash-report to the github issue.

## Generating a debug report
- Go to "Settings".
- Scroll to the bottom and pick "Maintenance".
- Then pick "Debug report".
- Generally the 'Log files' and 'Settings' should be enabled, but the database options disabled unless requested.
- Tap "Save" to save it to your storage.
- Rest assured: Any password you have in there will be *** out; the report is plain text if you want to inspect it first.
- Next log an [issue](https://github.com/tfonteyn/NeverTooManyBooks/issues) and attach that report.

# Calibre
- By default synchronization with a [Calibre Content Server (CCS)](https://manual.calibre-ebook.com/server.html) is with the main Calibre Library. Simply setup the connection details in settings and map the Library to a Bookshelf. Optionally set a download folder. A menu entry on the main menu provides synchronization control.
- To install the optional code into CCS which provides Virtual Library support,
see [Calibre AJAX extension](https://github.com/tfonteyn/NeverTooManyBooks/blob/dev/app/src/main/java/com/hardbacknutter/nevertoomanybooks/sync/calibre/ajax_additions.py). If your CCS is running on Linux then it's straightforward. If you're using the CCS binary on Windows you will need to either run the development CCS or do the compilation manually. Both are [documented](https://manual.calibre-ebook.com/develop.html) but are not suited for casual users. 
My advice is to run your CCS on a raspberry-pi (or similar NAS devices).



