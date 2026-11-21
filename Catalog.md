# Catalog

## Where the catalog comes from
The add-on reads the catalog of GMA Play (the data service behind gmanetwork.com). It has three parts: the **shows** (entertainment, news...), the **movies** and the **public affairs** programs. The videos themselves are on YouTube.

The shows, episodes and cast are kept in databases in the add-on profile (the *userdata* folder of Kodi, `addon_data/plugin.video.gmatv`): `shows.db`, `episodes.db` and `celebrities.db`. They are a cache that can be updated, reset or replaced. Your **My List**, your **view history** and your counters are in a separate database (`userdata.db`) and are not lost when the catalog is reset. The [search](Menus) uses this catalog only.

## First installation
A ready-made catalog (the *catalog seed*, published as the [`catalog-seed` release](https://github.com/cmik/plugin.video.gmatv/releases/tag/catalog-seed) of the repository) is downloaded on a first installation and on an update from a 1.x version (whose catalog can't be used anymore), so the add-on is usable at once. Its checksum and its databases are verified before it replaces anything, the databases it replaces are kept as `.bak`, and the shows that are new since the seed was built are then loaded in the background. It contains no user data.

If it can't be downloaded (no network, GitHub unreachable), a message says so: use *Tools* > *Update Catalog (new shows)* instead. It can be installed again at any time with *Tools* > *Install the ready-made catalog*.

## Staying up to date
*Tools* > **Update Catalog (new shows)** loads the shows that are not in the catalog yet, with their episodes (about a minute). The episodes of a show you open are loaded from the website at that moment, so the latest ones are always listed.

## When something is missing or wrong
1. *Tools* > **Update Catalog (new shows)** for a show that can't be found by the search.
2. *Tools* > **Install the ready-made catalog** to start again from a known catalog.
3. *Tools* > **Reset Catalog Cache** empties the catalog and loads everything from the website again (long).
