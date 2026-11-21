# Menus

The entries of the root menu. Some of them can be turned off in the [settings](Settings).

| Entry | What it shows |
|---|---|
| **Search** | Searches the catalog kept on your device (see [Catalog](Catalog)), not the website. *Movie / Show*: by title, by category, by cast or by year. *Episode*: by title or by date. A show the catalog doesn't have yet can't be found: *Tools* > *Update Catalog (new shows)* loads the new ones. |
| **My List** | (2.1) The shows you follow. *My Shows Last Episodes*: the last episode of each show, the latest aired first. *My Shows*: the shows, the last added first. Add a show with *Add to My List* in its context menu (search, GMA Play Home, By Category); *Remove from My List* takes it out. Your list is kept apart from the catalog, so it survives a catalog reset. Setting *Display My List*. |
| **GMA Play Home** | The shelves of the GMA Play home page (latest episodes, trending, the shows of the moment...), in the website's order. Setting *Display GMA.tv's website sections*. |
| **By Category** | The sections of GMA Play (shows, movies, public affairs...) and their shelves, then the shows of a shelf. |
| **My View History** | Shown once you have played something. What you played, the last viewed first. A played episode is flagged as watched in every list. The context menu has *Go to the show*, *Remove from my view history* and *Clear my view history*. |
| **My exported items** | Shown when the export to the Kodi library is on: the shows you exported (see *Export to the Kodi library* below). |
| **Tools** | Shown when *Display Tools* is on (*Advanced* settings), see below. |

## Shows and episodes
Opening a show lists its episodes a page at a time (setting *Episodes per page*). The lists can be sorted from the Kodi sort menu (by date, by title...). From a search result or the view history, *Go to the show* (context menu) opens the show of an episode.

## Export to the Kodi library
With *Enable context menu* on (*General* settings, *Export to Library*), the context menu of a show has *Add to library*: the add-on writes `.strm` and `.nfo` files for its last episodes in the export folder (by default `addon_data/plugin.video.gmatv/library` in the Kodi userdata folder). Add that folder as a video source in Kodi (*Videos* > *Add videos...*, content *TV shows*) and update the library. With *Automatic update* on, the exported shows are checked on a schedule (restart Kodi after changing it) for new episodes; Kodi still has to scan the library to show them.

## Tools

| Entry | Use |
|---|---|
| Install the ready-made catalog | Downloads the ready-made catalog (see [Catalog](Catalog)), then loads the shows that are newer. |
| Update Catalog (new shows) | Loads the shows that are not in the catalog yet, with their episodes. |
| Reset Catalog Cache | Empties the catalog and loads it again from the website (long). Your list and your view history are kept. |
| Check library updates | Updates the shows exported to the Kodi library now. |
| Clean cookies files | Forgets the cookies kept for the website. |
| Quick setup | The first setup menu. |

## Cache
The lists are kept for a while so the menus open fast: the sections of GMA Play and their shelves 6 hours, the shelves of the home page and the shows of a shelf 1 hour, the other answers of the website for the *Cache timeout* of the *Advanced* settings (240 minutes by default). *Enable cache* turns this off.
