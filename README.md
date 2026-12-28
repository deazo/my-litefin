# My Litefin

A personal version of [Litefin](https://github.com/MoazSalem/litefin), the Jellyfin client by MoazSalem, made for an Nvidia Shield and its remote control. The changes were written with the help of Claude.

This is an unofficial project. It is not supported by the author of Litefin, so please don't report problems with this version to him.

**Based on:** the newest release of Litefin. [BUILDS.md](BUILDS.md) lists every build and the version it was made from.

## What is different from the original

### Search and filters
- **Search by field:** the Search button in a library asks for a field first (title, director, actor, genre, tag, year...), then for its value.
- **Advanced filters:** several rules combined with "match all" or "match any", in the style of Plex. Each rule has a field, a comparison (is, is not, contains, is at least, in the last...) and one or more values.
  - Fields: title, anything, genre, tag, director, actor, writer, producer, country, year, decade, my rating, community rating, critics rating, watched status, collection, studio, parental rating, runtime, date added, date played, resolution, audio language, subtitle language.
  - The number of results is shown before applying, and can be limited.
  - Filters can be saved under a name. They are kept on the device.
- **Country filter** in the filter menu, which Jellyfin itself does not offer.
- **Search inside long filter lists**, such as tags. The chosen values stay at the top.

### Collections
- **Collections open like a library**, with sorting, filters, search, views and shuffle. The original page is still available with the About button.
- **Folders of collections:** three or more collections that start with the same word are grouped, for example "BFI Collections". This only changes the display: nothing is modified in Jellyfin.
- **Select mode:** tick several titles, across several searches if needed, then add them to a collection, create a new one, or remove them from the collection that is open.
- **On the page of a film or series:** a list of all collections with ticks, to add it or remove it.

### Ratings
- **Star button** on the page of a film or series to give, change or remove a personal rating from 1 to 10. It needs the [User Ratings plugin](https://github.com/illmouse/Jellyfin.Plugin.UserRating) on the Jellyfin server, and stays hidden without it.

### Corrections
- Sorting by critics rating now works.
- Tags that contain a comma, such as "paris, france", are no longer split in two by the filter.

### App
- Installs next to the original Litefin: its own name (My Litefin), banner and identifier (`org.litefin.app.custom`).
- The message about a new version looks at the releases of this project.
- The new texts are available in English and French.

## Requirements
- Jellyfin 12. Other versions have not been tried.
- An account that is allowed to manage collections, for the collection tools.

## Version history

### 28 December 2026: automatic updates
- Added: a nightly check for new releases of Litefin. When there is one, these changes are added to it and a new version is built.
- Added: a build number. Version 2.13.0.7 is build 7, made from Litefin 2.13.0.
- Changed: made from Litefin 2.13.0 (previously 2.12.0).

### 27 December 2026: first version
- Everything listed above.

<!-- To add a version, copy this block above the latest one:

### DATE: short title
- Added:
- Changed:
- Fixed:

-->

## How it is built
This project does not contain a copy of Litefin. It holds:

| File | Purpose |
|---|---|
| `my-changes.patch` | Every change made to the original source code |
| `.github/workflows/build.yml` | Downloads the newest release of the original, adds the changes, and builds the app |
| `BUILDS.md` | List of all builds, filled in automatically |

A new build starts when Litefin publishes a release (checked every night) or when `my-changes.patch` is updated. If a new Litefin no longer fits with the changes, nothing is published, the last working version stays available, and an issue is opened here. The finished app is published under **Releases**, for 64-bit (`arm64`) and 32-bit (`arm`) devices.

<details>
<summary>Files changed in the original source</summary>

**Added**
- `src/components/AdvancedFilterModal.js`: advanced filter window
- `src/components/CollectionModal.js`: window to add to or remove from collections
- `src/utils/AdvancedFilter.js`: fields, comparisons and matching of the rules
- `src/utils/LocalItemQuery.js`: country filter, title search and folders of collections
- `tests/AdvancedFilter.test.js`, `tests/LocalItemQuery.test.js`: tests

**Modified**
- `src/pages/LibraryPage.js`: search, filters, collections as libraries, select mode
- `src/pages/DetailsPage.js`: star button, collections menu
- `src/api/ApiClient.js`: calls for ratings and collections
- `src/utils/VersionChecker.js`, `webpack.config.cjs`: build number and update message
- `src/utils/CardRenderer.js`: badge of the collection folders
- `src/styles/library.css`, `src/styles/details.css`: styles
- `src/locales/en-us.json`, `src/locales/fr.json`: texts
- Android name, banner and identifier

</details>

## License
Litefin is published under the [Mozilla Public License 2.0](https://github.com/MoazSalem/litefin/blob/HEAD/LICENSE), and so are these changes.
