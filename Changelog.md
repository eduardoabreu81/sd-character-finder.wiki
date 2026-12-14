# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-character-finder/releases).

## v0.8.2 - Runs On reForge

- **Runs on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge)** - the Results, Recent and Favorites lists keep their 600-pixel height on reForge (Gradio 6), which ignored the old setting and let them grow with every row; A1111, Forge and Forge Neo are unchanged

## v0.8.1 - Status and List Fixes

- **Status stays clear after a search** - it showed the wildcard name of the first result (e.g. *frieren*); that name now fills **Wildcard name (.txt)** under Advanced, as when you pick a character
- **The list starts at the top after a new search** - a short list after a long, scrolled one opened scrolled down, hiding its first results; the same for a new page and the Recent and Favorites lists

## v0.8.0 - New Layout and an Extra Networks Tab

- **List, card and picture side by side** - the results stay on the left, the character card in the middle and the picture on the right, kept in view while the page scrolls; no more scrolling down past the whole list to see who you picked, and back up to pick another
- **Fits any screen** - three columns on a wide screen; on a medium one, the list beside the picture with the card under it; on a phone, the list, and a tap opens the picture and the card, with **Send** and **Add** fixed at the bottom, **← Results** back to the list where you left it and **‹ ›** to the previous or next character
- **A tidier list and card** - the list shows the name and the work; the filters, the extra Danbooru tags and the advanced options (lookup tag, wildcard export) stay folded until you open them; the character's name is the card's title, with **Favorite** beside it
- **Character Finder in Extra Networks** - Settings → SD Character Finder → *Where the Character Finder is*: **Extra Networks** puts it in a **Character Finder** tab after Lora and JSON Builder, in txt2img and img2img; there **Send** and **Add to prompt** write to the prompt of the tab you are in and stay there. **Own tab**, the default, keeps it where it was. Reload UI after the change
- The **Artists** tab follows the same layout

## v0.7.1 - Python 3.12+ and MIT License

- **No more warning on Python 3.12+** - the Artist tab no longer prints a `SyntaxWarning` about `\(` when the WebUI starts
- **MIT LICENSE file** added to the repository
- **The banner shows the current catalogue** - 39,000+ characters and 19,800+ artist styles. The catalogue itself is unchanged and still downloads from the v0.7.0 release

## v0.7.0 - Canonical Character Catalogue v2

- **🧬 MAJOR UPDATE — Canonical Catalogue!** Characters are no longer flat rows per source. **39,006 canonical characters** across 39,007 variations now hold **59,508 immutable source representations**, so one character carries its Danbooru, e621, and AnimaDex prompts side by side.
- **Source-Faithful Prompts** ⭐ — Every representation keeps its own prompt, trigger, image, rank, and URL. Switching source never rewrites punctuation or escaping.
- **Smarter Search** — Matches canonical names, official character aliases, original work titles, Western/common aliases, and prompt tags. Official English work titles are displayed while original and Japanese titles stay searchable.
- **Honest Availability Filters** — Confirmed multi-source characters, reviewed exclusives, and source-only candidates are kept distinct instead of being presented as equivalent.
- **e621 Series from Official Exports** — 1,762 of 3,000 e621 representations now resolve to a real work using the official daily exports, replacing a heuristic that mislabelled publishers and generic tags as franchises.
- **Verified Integrity & Recovery** ⭐ — The catalogue is checked against a manifest (SHA-256, schema, SQLite integrity, record counts) on every startup, with one-click verified redownload when that check fails.
- **Forge-Safe Updates** — Packaged databases are never held open at runtime, so Forge's in-app Git updater can replace them on Windows.
- **Per-Source Prompt Overrides** — Local prompt edits are saved per source in `data/user_overrides_v2.json`; provider prompts stay immutable and restorable.

## v0.6.2 - AnimaDex Integration

- **New Source: AnimaDex** — Added 36,492 Anima characters and 15,879 Anima artists to the bundled database.
- **Real Catalogue Numbers** — The extension now ships **39,503 unique characters** (20,016 Danbooru + 3,000 e621 + 36,492 AnimaDex) and **19,817 unique artists** (6,024 Danbooru + 4,032 e621 + 15,879 AnimaDex) after deduplicating overlaps.
- **Source Filter Expanded** — Characters and Artists tabs now include an **Anima** source filter alongside Danbooru and e621.
- **AnimaDex Token Settings** — Added `AnimaDex export token` and `AnimaDex site base URL` settings so users can update the catalogue with their own personal token.
- **Artist Tag Prefix** — Anima artists are tagged with `@artist_name`, matching the prompt format expected by NoobAI/Illustrious models.
- **Single-Image Artist Cards** — Artist cards and preview panel adapt when only one cover image is available (Anima provides one thumbnail per artist).

## v0.6.1 - Artist Tab Reliability & Polish

- **Unified Module Structure** — Characters and Artists now live inside a single **SD Character Finder** tab with internal sub-tabs (matching the CivitAI Browser pattern), cleaning up the top-level tab bar.
- **Pagination Fixed** — Prev/Next and page jump now work correctly in the Artists tab. The root cause was Gradio `.then()` chains not passing updated `gr.State` values between handlers.
- **Settings Now Reflect Live** — Changes to artist gallery columns, thumbnail size, and results-per-page in WebUI Settings are picked up immediately on the next search or page change.
- **No More Image Cropping** — Artist cards switched to `object-fit: contain` so images display fully at any thumbnail size, with a clean dark background for letterboxing.
- **Status Field Fixed** — The Status textbox no longer shows the raw artist tag after clicking **Add to txt2img**; it correctly displays the confirmation message.

## v0.6.0 - Artist Style Discovery

- **🎨 MAJOR UPDATE — Artist Style Browser!** Discover and apply **19,800+ unique artist styles** (6,024 Danbooru + 4,032 e621 + 15,879 AnimaDex). Browse visually, add the artist's tag with one click, and watch the magic happen — your generation's art style transforms instantly.
- **Dual-Preview Cards** ⭐ — Every artist shows two side-by-side examples (e.g., *Tifa Lockhart* and *Harry Potter* both rendered in that artist's unique style) so you can instantly see how their drawing technique looks applied to different subjects before adding it to your prompt.
- **Separate Settings** — Artists have their own pagination limit, thumbnail size, and column count settings independent from characters.
- **Security Improvements** — Fixed potential vulnerabilities in gallery rendering and image downloads.

## v0.5.3 - Hotfix: Startup Crash & Database Lock

- **Startup Crash Fix** — Fixed a `NameError` crash that prevented the Gradio extension from initializing on remote WebUI instances (like RunPod) after the recent pagination updates.
- **Database Lock Fix** — Disabled WAL mode and added an automatic cleanup routine for orphaned `.db-wal` and `.db-shm` files. This permanently prevents the `database disk image is malformed` error that occurred when updating the extension via `git pull` on remote servers.
- **Gallery History Click** — Fixed issue where clicking a character in the "Recently Viewed" list wouldn't load their details.

## v0.5.2 - History Pagination, Auto-Select & DB Series Rescue

- **DB Series Rescue** — Automatically fixed 709 popular characters (including Konosuba, JoJo, Re:Zero) that were missing their franchise metadata entirely by extracting and standardizing their 2nd copyright tag.
- **Recently Viewed Extended** — Increased history retention limit from 20 to 100 characters and added independent, fully functional pagination controls exclusively inside the "Recently Viewed" tab.
- **Auto-Select Search Results** — Submitting a search now automatically selects and loads the preview image and attributes of the first resulting character, saving you an extra click.

## v0.5.1 - Global Pagination & Forge State Saving

- **Global Pagination** — Pagination controls (top and bottom) are now truly global, existing outside the "Search Results" tab. This allows seamless page navigation across any visible tab (Search, History, etc.) without losing context.
- **Forge State Saving** — Added permanent `elem_id` hooks to all key inputs (Search, Series, Dropdowns). This allows AUTOMATIC1111/Forge's native "Save UI Defaults" feature to reliably serialize and restore your exact filter state across reboots.
- **Search Reset Fixes** — Fixed a bug where clicking "Clear Search" or "Clear All" would break the Series dropdown by setting it to `None`. It now correctly resets back to the `"All"` state.

## v0.5.0 - Favorites, History & UI Polish

- Added visual and database-backed "Favorites" marking logic (`data/favorites.json`).
- Added full "Recent Searches" and "Favorites" isolated tabs.
- Custom Svelte DOM styling to patch Gradio 4 Dataframe artifacts (hidden drag rows, clean outlines).
- Completely removed startup automatic scraping from UI entrypoints. `data/characters.db` serves as authority unless updated actively by git/scripts.
- Custom `-webkit-scrollbar` UI overrides integrated with WebUI's core variable themes.

## v0.4.2 - Background Scraping Removed

- Extracted automated scraping triggers on extension load. Fixed startup freezing loops dynamically.

## v0.4.1 - Reliability, Dedupe Control & Startup Sync

- Added `Add to txt2img: Deduplicate incoming tags` option to native WebUI Settings.
- `Add to txt2img` now supports both modes: deduplicated append and raw append.
- Improved startup auto-scrape consistency for both Danbooru and e621 sources.
- Hardened SQLite runtime behavior (WAL, busy timeout, synchronous normal).
- Improved gallery performance by reusing requests session and caching data URIs in memory.

## v0.4.0 - Unified Database, e621 Support & UX Boosts

- **e621 Integration** — Unified database now includes 3,000+ e621 characters alongside Danbooru.
- **Source Filter + Badges** — Added Danbooru/e621/both filtering and visual source badges.
- **Recently Viewed Panel** — Added quick-access history for the most recently opened characters.
- **Advanced Multi-Term Search** — Search now applies AND logic for multiple keywords.
- **Background Auto-Scraper** — Startup recovery flow for missing/incomplete datasets.

## v0.3.2 - Gallery Customization & Auto-Switch

- Added WebUI settings for gallery thumbnail size and cards per row.
- Added automatic tab switch to `txt2img` when using Send/Add actions.

## v0.3.1 - Stable Gallery Cards + Expandable Preview

- **Custom Card Gallery** — Replaced Gradio Gallery rendering with a custom HTML card grid for predictable desktop/mobile behavior.
- **Reliable Card Selection** — Clicking a card now consistently loads character data and tags.
- **Large Expandable Preview** — Side preview now includes an in-image hint (`Click to expand`) and opens a large modal/lightbox when clicked.
- **Safer Pagination Control** — Results-per-page is configurable in Settings with a stable range (`5..30`, hard cap at `30`).

## v0.3.0 - Visual Search Gallery Mode

- **Visual Browser** — Added a brand new "Gallery View" tab to the search results! You can now toggle between seeing results as a compact List or a visual Grid showing thumbnails of all characters simultaneously. Powered by safe, fast CDN links (no Danbooru rate-limits!).

## v0.2.3 - Gradio 3 Backward Compatibility

- Fixed an issue causing crashes on Forge Classic due to unsupported js keyword arguments by enforcing _js when invoked under older Gradio runtimes.

## v0.2.2 - Forge Classic Startup Fix (Part 2)

- **Settings Parser Fix** — Explicitly mapped `float` config values to Gradio Slider components to prevent startup crashes on older or parallel forks (e.g. Forge Classic) where global UI parsing failed during boot.

## v0.2.1 - Forge Classic Startup Fix (Part 1)

- **Settings Parser Fix** — Explicitly mapped `float` config values to Gradio Slider components to prevent startup crashes on older or parallel forks.

## v0.2.0 - Beautiful Layout, Categories & Logic Override

- **Sleek UI Remaster** — Fully remade the interface taking advantage of horizontal layout capabilities. The character attributes and thumbnail now sit cleanly on the left while results populate on your right.
- **Categorical Extra Tags** — Now, clicking "Fetch Extra Tags" neatly sorts all live-fetched Danbooru attributes into distinct checkboxes (Character, Series, General, Meta).
- **NovelAI Tag Ordering** — The algorithm behind tag injections now flawlessly forces ideal syntax orders (`1girl`, `character`, `series`, `everything else`) for much stronger promping results.
- **User Overrides Persistence** — Your local changes to labels and DB saves now persist accurately to a local `user_overrides.json`, keeping you completely safe from `git pull` overwrites when updating the tool!
- **Target Folder Cleaner** — Cleaned up wildcards output. The extension now grabs its default Wildcard backup location directly from a global WebUI Setting option!

## v0.1.0 - Huge UX Improvements

- **Add to txt2img Button** — A new action button that intelligently appends tags to your existing prompt without wiping it, automatically preventing duplicate words!
- **Live Danbooru Enrichment** — Added an optional section to fetch extra tags dynamically from Danbooru (like clothes, hair, eyes) with neat checkboxes.
- **Clear Button** — Added a simple one-click reset for your search query and results table.

## v0.0.1 - Initial Release

- **Offline Library** — Shipped with an embedded lightweight database containing 20,016 Danbooru characters.
- **Quick Integration** — Works out of the box with AUTOMATIC1111, Forge, and Forge Classic (Neo).
- **Core Functionality** — Search by name or tag, filter by series, view character cards, and send prompts straight to generation.
