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
- **Back applies the filters and the sort order:** there is no need to go down to Apply. Close leaves without changing anything.
- **Active filters are visible:** the Filter button is coloured and shows how many are active, with Clear filters right next to it.
- **Search inside long filter lists**, such as tags. The chosen values stay at the top.

### Collections
- **Collections open like a library**, with sorting, filters, search, views and shuffle. The original page is still available with the About button.
- **Folders of collections:** three or more collections that start with the same word are grouped, for example "BFI Collections". This only changes the display: nothing is modified in Jellyfin.
- **Select mode:** tick several titles, across several searches if needed, then add them to a collection, create a new one, or remove them from the collection that is open.
- **Delete collections:** tick one or more in select mode. The films stay in the library.
- **On the page of a film or series:** a list of all collections with ticks, to add it or remove it.

### Ratings
- **Star button** on the page of a film or series to give, change or remove a personal rating from 1 to 10. It needs the [User Ratings plugin](https://github.com/illmouse/Jellyfin.Plugin.UserRating) on the Jellyfin server, and stays hidden without it.
- **Sort by any rating:** my rating, or each source found by the [MDBList Ratings plugin](https://github.com/Druidblack/Jellyfin.Plugin.MDBList_Ratings), such as IMDb, Rotten Tomatoes, Metacritic, Letterboxd or Trakt. The first sort reads the ratings of the whole library; they are then kept on the device for three weeks.

### Navigation and playback
- **Previous and next arrows** at the top of a film opened from a library, a collection or filtered results. Press Up to select them, then left or right.
- **Continue Watching: Minimum Time** (Settings > Home): a film only appears once it was watched up to 5, 10, 15, 20, 30, 45 or 60 minutes. The default is 15. Episodes always appear.
- **Receiver Connected Through the TV (ARC)** (Settings > Playback): sends stereo or Dolby Digital 5.1 only, for a receiver that gets its sound from the TV. Off by default.

### Corrections
- Sorting by critics rating now works.
- The Collections tab of a library is no longer empty while films are filtered.
- The order and visibility of the sidebar items apply to every sidebar style, not only the one they were chosen in.
- Tags that contain a comma, such as "paris, france", are no longer split in two by the filter.

### App
- Installs next to the original Litefin: its own name (My Litefin), banner and identifier (`org.litefin.app.custom`).
- The message about a new version looks at the releases of this project.
- The new texts are available in English and French.

## Requirements
- Jellyfin 12. Other versions have not been tried.
- An account that is allowed to manage collections, for the collection tools.

## Version history

### 28 December 2026: sidebar, sorting and filters in collections
- Added: left and right on the remote go to the previous or next film while the arrows are selected.
- Changed: Back applies the sort order, as it does for filters. Close leaves without changing anything.
- Changed: a collection remembers its filters, like a library.
- Changed: sidebar items the server does not offer are listed last in the settings, marked as not available.
- Fixed: libraries hidden in the settings no longer appear in the Libraries menu of the Modern Collapsed and floating layouts.
- Fixed: Discover and Helper Discovery no longer come back after being hidden.
- Fixed: inside a collection, filters by 4K/HD/3D, video type, subtitles, trailer, extras, language and person had no effect.
- Fixed: the Blu-ray and DVD filters had no effect in any library.

### 28 December 2026: ratings, arrows and clearer filters
- Added: sort by my rating or by any MDBList source.
- Added: previous and next arrows on the page of a film.
- Added: select and delete collections; sort, search and view buttons in the Collections tab.
- Added: minimum time for Continue Watching, and an audio setting for a receiver connected through the TV.
- Changed: Back applies the filters, Clear filters is next to Filter, and active filters are shown on the button.
- Fixed: empty Collections tab in Movies; sidebar order ignored outside the Classic layout.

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
- `src/utils/RatingsIndex.js`: collects and stores the ratings used for sorting
- `src/utils/ResumeFilter.js`: minimum time for Continue Watching
- `tests/AdvancedFilter.test.js`, `tests/LocalItemQuery.test.js`, `tests/RatingsIndex.test.js`, `tests/AndroidAudioProfile.test.js`: tests

**Modified**
- `src/pages/LibraryPage.js`: search, filters, collections as libraries, select mode, sorting by ratings
- `src/pages/DetailsPage.js`: star button, collections menu, previous and next arrows
- `src/api/ApiClient.js`: calls for ratings and collections, minimum time for Continue Watching
- `src/api/profiles/AndroidProfile.js`, `src/utils/PlayerSettings.js`, `src/pages/settings/tabs/PlayerTab.js`: receiver connected through the TV
- `src/pages/settings/tabs/HomeTab.js`, `src/pages/settings/controllers/`: new Home setting
- `src/utils/SidebarLayoutManager.js`, `src/components/Sidebar.js`, `src/pages/settings/tabs/SidebarTab.js`, `src/styles/modern/sidebar.css`: one order for every sidebar style, hidden items stay hidden
- `src/utils/VersionChecker.js`, `webpack.config.cjs`: build number and update message
- `src/utils/CardRenderer.js`: badge of the collection folders
- `src/styles/library.css`, `src/styles/details.css`: styles
- `src/locales/en-us.json`, `src/locales/fr.json`: texts
- Android name, banner and identifier

</details>

## License
Litefin is published under the [Mozilla Public License 2.0](https://github.com/MoazSalem/litefin/blob/HEAD/LICENSE), and so are these changes.
