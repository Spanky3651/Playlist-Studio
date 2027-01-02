# 🎵 Playlist Studio

### **[▶ Open Playlist Studio](https://spanky3651.github.io/Playlist-Studio/?utm_source=github&utm_campaign=readme-playlist-studio)**

**A Beat Saber playlist tool and builder that searches [BeatLeader](https://beatleader.com) and [BeatSaver](https://beatsaver.com).**
Filter the ranked catalog by star rating, mapper, NPS and more - or flip to the BeatSaver catalog and build by **tags** (tech, speed, genres) including unranked maps. Curate the maps you actually want, preview them in-app, see your own scores on every map, and export a ready-to-play `.bplist` - all from a single self-contained HTML file.

**On Quest?** The free [Studio Sync](https://github.com/Spanky3651/Studio-Sync) mod sends playlists from Studio straight to your headset, no cable or file copying, and lets you edit the ones already on it. [Set it up](https://spanky3651.github.io/Playlist-Studio/?utm_source=github&utm_campaign=readme-playlist-studio#studio-sync) or see *[Studio Sync](#studio-sync-quest-mod)* below.

![Playlist Studio interface](screenshot.png)

---

## Overview

Playlist Studio turns live map data into curated Beat Saber playlists. Instead of dumping every map that matches your filters, it works like a shopping cart: search, add the good ones to **Your Playlist**, reorder and cover it, then export. A **source switch** at the top of the filters chooses where you're searching - **BeatLeader** (the ranked catalog, with stars, PP and your scores) or **BeatSaver** (the whole catalog, browsable by **tags**, including unranked maps). Already know exactly which maps you want? Paste their **BSR codes** into **Quick Add** and skip searching entirely. It runs entirely in your browser as one HTML file - no install or build step, and no account.

> Scores and PP come from **BeatLeader**. You can also merge your **ScoreSaber** play history so the played and FC filters cover both leaderboards (ScoreSaber pp is shown, never mixed into BeatLeader pp). Tag browsing and Quick Add map lookups use **BeatSaver** (which is CORS-friendly, so those need no relay). Your BeatLeader score badges still show on BeatSaver-sourced maps you've played, since they match by hash.

## Features

### Two catalogs: BeatLeader & BeatSaver
A segmented **source switch** sits at the top of the filter column:

- **BeatLeader** - the ranked/scored catalog. Star ratings, PP, ranked status, and everything tied to your connected profile. Best for building ranked grind sets.
- **BeatSaver** - the entire map catalog, browsable by **tags**. Best for unranked lists, style packs, and anything not on a leaderboard.

Switching sources swaps in the relevant filters (the BeatLeader-only Map style, Star Rating and PP Range panels give way to the **Tags** panel and BeatSaver sort) and clears the current results, but keeps your playlist. Your choice is remembered between visits. NPS, BPM, mapper, game mode, difficulty, Quick Add, covers, and export all work identically in both modes.

### Browse by tag (BeatSaver)
In BeatSaver mode, the **Tags** panel filters the whole catalog by BeatSaver's own tags - this is where **poodle / tech / midspeed** style lists come from. The full official tag set is here: 8 **style** tags (Tech, Poodle, Dance Style, Speed, Balanced, Challenge, Accuracy, Fitness) and the complete **genre** list, plus a custom-tag box for anything else.

- Each chip is **tri-state**: click once to **require** a tag, again to **exclude** it, again to clear.
- Sort by **Rating** (the default, best-liked first), **Relevance, Curated, or Latest**, with an optional **curated-only** toggle.
- **Hide auto-lighting maps** - a one-click toggle to drop maps whose lighting was auto-generated (credited as *"Auto Lighter by …"* / *"Autolighter"*). The note maps are real; only the lighting is auto-made, so flip it on when those clutter your results.
- **Min rating and Uploaded-within filters** - set a rating floor (BeatSaver's weighted up/down score, in %) to skip poorly-rated maps, and limit to maps uploaded in the past week, month, 3 or 6 months, or 1, 2 or 3 years to surface fresh stuff.
- If a search only matches auto-generated maps, it says so and offers to show them.
- Combine tags with the shared **NPS / BPM / duration / mapper** filters to dial in exactly the pack you want (e.g. Tech, unranked, 7+ NPS, sorted by Rating).
- Unranked maps have no stars or PP, so those show as **UR** and the star/PP filters simply don't apply here.

### Search & filter (BeatLeader)
- **Star-rating** range and **ranked status** (ranked / unranked / nominated / qualified / all)
- **Level chips** - the star range starts wide open (0-15★). One tap sets it: Learning (0-4★), Comfortable (4-7★), Pushing (7-10★), Top (10★+) or All, plus **My level** once your profile is connected, which is your comfort-to-stretch band worked out from your top plays
- **Song / keyword** search - words match in any order across song, artist and mapper, and a small typo still finds it
- **Mapper** box with an **Only / Hide** switch - add as many names as you like, as chips. Only shows just those mappers' maps. Hide drops their maps, songs by an artist with that name and auto-lighting credits. Works in BeatSaver mode too
- **Map style** - Acc, Tech, Midspeed or Speed, using BeatLeader's own style for each ranked map
- **Game mode** - Standard, One Saber, No Arrows, 90°/360°, Lightshow, Lawless
- **Optional difficulty filter** (Easy → Expert+) - off by default so every difficulty comes through until you want to narrow it
- **At least this many diffs** - keep only maps with 2, 3, 4 or 5+ difficulties
- **NPS, NJS, duration and BPM** bounds, and every row shows the map's NPS and NJS (note jump speed)
- **PP range** - keep only ranked maps worth a target PP at your accuracy and speed (see below)
- **Sort by** - **Song name** (the default, A to Z), Artist, Stars, Tech, Acc, Pass, NPS, NJS, Duration, BPM, **PP at your target accuracy** or **AccSaber complexity**, from the **Sort** bar right above the results (your plays open newest-first) or the **Ranked Status & Sort** panel. A **Show** filter next to it narrows the list to ranked, unranked or AccSaber maps
- **Adjustable scan depth** - pull anywhere from 300 up to 20,000 maps per search (quick-pick chips: 300 / 1k / 2.5k / 5k / 10k / Max). The default is **1,000**, and your pick is remembered. If a search stops at the limit, a note says how many maps matched and offers a one-off **Scan all**
- Live client-side filtering: tweak a value and the match count updates instantly, no re-search
- Press **Enter** in any filter to search; the Search button flags when your filters have drifted from your last pull
- **Filters stay put** - they survive a page refresh and only clear when you reset them
- **Collapsible filter panels** - collapse the boxes you don't use to keep the sidebar tidy; your layout is remembered between visits

### Quick Add - by BSR code, link, hash or playlist link
Already know the maps you want? Skip searching. Paste one or more **BSR codes**, **BeatSaver links** (`beatsaver.com/maps/…`), or 40-character **map hashes** - separated by spaces or commas - and Quick Add looks each up on BeatSaver and drops it straight into **Your Playlist**. Paste a **playlist link** instead (a `beatsaver.com/playlists/…` page, a hosted Playlist Studio link or any link to a `.bplist` file) and it loads the whole playlist, asking whether to merge or replace if Your Playlist already has songs. BeatLeader playlist links aren't supported yet; download those and drop the file in. Purpose-built for **tournament pools** and shared code lists, where maps arrive as a list of `!bsr` codes rather than something you'd hunt for by filter.

### Build a playlist
- Two-panel builder: **Search Results → Your Playlist** (the playlist is what gets exported)
- Add one at a time, **Add all**, **Add top N**, or **⚄ Random** (on phones these live under **+ Add** in the Search Results header)
- **Name** it right at the top of Your Playlist. A new list you haven't named shows a suggested name from its maps (like "Unplayed 5.3-8.3★ (Oct 27)"), and the first download or send keeps that name so it doesn't change later. Playlists you open from a file, the library, a share link or your headset always keep their own name.
- Exported playlists say they were built with Playlist Studio and link back to it in the description (only while the description is the automatic one)
- **Reorder** by dragging or with ▲▼, remove, and **Warm-up** in Tools to order it easy → hard
- **Sort** menu - shuffle, spread hard maps so none are back to back, or sort by stars, NPS, NJS, BPM, length, name, artist or mapper. With a profile connected you can also put your lowest accuracy, unplayed or oldest played maps first
- **Filter in results** - show the playlist in Search Results, so every filter works on it
- **Undo and redo** any change to Your Playlist (adds, removes, reorders, shuffles, sorts, imports) with the **Undo** / **Redo** buttons or **Ctrl+Z** / **Ctrl+Y**. The **Added** message has its own **Undo**, and undo never goes back past the moment you opened the playlist (**Undo clear** brings back what was open before it)
- **Clear playlist** empties the list and resets its name, cover and sync to a fresh start - with a one-tap **Undo clear** if you didn't mean it (Ctrl+Z brings the name and cover back too). While you're editing a headset playlist, **Done editing** closes it instead
- **Clear results** - a separate button that empties the results and resets your filters to defaults (your playlist is kept)
- **One row per song** - collapse duplicate difficulties to keep one entry per song
- **Hide added** - a toggle above the results that hides maps already in Your Playlist, so you only see what you haven't picked yet (great for working through a big search without re-seeing your choices). Maps drop out the moment you add them and come back if you remove them.
- **Skip maps from a playlist file** - load another `.bplist` and hide its songs from the results too, so you can build a "new stuff only" set that skips everything in a playlist you already have.
- **Fill to N min** - top up Your Playlist with maps from the current results until it reaches a target length (handy for a set of a specific duration). Respects your Hide added and Skip maps from a playlist file choices.
- Build a single playlist from several different searches
- Live totals: song count, runtime, star range + average, and average NPS

### Your scores & history (connect a BeatLeader profile)
Paste your BeatLeader profile URL or ID and Playlist Studio syncs your play history - public data, no login - so you can see and build around what you've actually played:
- **Build from my plays** - one button turns *every map you've played* (ranked or unranked) into the results list, with no search or import needed. Then narrow it with the **Your plays** filters and cherry-pick the ones you want into your playlist. Perfect for "make me a set of everything I haven't full-comboed yet." (The first time, it does a quick one-off re-sync to grab the song details.)
- **Top plays → playlist** - load your top 25, 50, 100, 250 or 500 plays by PP as results
- **Score badges on every map** - your accuracy with a green **FC** / blue **passed** / dashed **NEW** marker and your rank
- **"Your plays" filter right above the results** - an **All / Unplayed / Played** switch, with **FC'd / Not FC / Near-FC / No Fail** under Played, so "hide everything I've already played" is a single click where you're actually looking. Near-FC means at most 2 misses and bad cuts combined. (Not connected yet? The bar shows a one-tap link to connect.)
- **Modifier** and **More** chips - keep only maps whose best score used a modifier (or none), or filter by when you last played and by "my accuracy below X%"
- **Practice context on every row** - on maps you've played, the row shows your best score and how long ago (tap it to watch the replay), and for ranked maps how much raw pp you'd gain by reaching your target accuracy (e.g. **+44pp at 95%**)
- **Merge your ScoreSaber plays** - **+ ScoreSaber plays** (at the bottom of the profile card, until you have used it once) pulls your ScoreSaber history into the same played / FC index. After that first pull, score syncs refresh ScoreSaber too, so the filters and Build from my plays cover both leaderboards. Charts that are on BeatLeader keep BeatLeader's data; ScoreSaber-only plays carry an **SS** tag
- **Last played** (under **More**) - narrow to maps you've played within the last week, month, 3 months, 6 months or year, or ones you *haven't* touched in over 3 months, 6 months, 1 year or 2 years (great for rebuilding a set worth revisiting)
- **Sort by you** - my accuracy, my rank, date I played, or improvement potential
- **Your best in the preview** - accuracy, misses (and the would-be FC accuracy), rank, date, and a link to watch the replay
- **Playlist readout** - "you've FC'd 4 of 15 here, 91% avg"
- Scores are cached in your browser and sync on their own while Studio is open, with a note when new ones come in. **Sync scores** does it right away

### For You
Connect your profile and a **For You** card sits at the top of the results column with five one-click starts, all built on your own plays: **Top pp gains** (unplayed ranked maps that would add the most pp), **Rank-up plan** (opens the planner), **Practice set** (maps you've played but haven't FC'd), **Revisit** (maps you haven't played in over 6 months) and **No Fail retries** (maps you failed with No Fail on and haven't passed since). Not connected yet? The card offers a one-tap connect instead.

**No Fail retries** works for ranked and unranked maps. BeatLeader only marks a score NF when No Fail actually kicked in, so a best score that still says NF is a map you haven't passed since. Rows show an **NF** badge with that run's accuracy. Pair it with **Last played: over 6 months ago** to find the ones you couldn't pass back then, or **Show: Ranked / Unranked** to split them.

### Player stats card
**Stats** in the profile card opens your BeatLeader, ScoreSaber and AccSaber ranks side by side, with rank movement, the gap to the next player, your accuracy over time by star range or AccSaber category, recent scores with in-app replays, and a share link (`?stats=<id>`). **+ Add** on any recent score drops that map into Your Playlist, and **Build from top 50 plays** loads that player's best plays as results, which is handy on a friend's shared link. On someone else's card, **Maps [name] beats you on** compares their top 300 ranked plays with yours and loads the maps where their accuracy is higher, closest gaps first, with their accuracy shown next to yours on each row.

**Compare with a player** sits in the account menu on your name in Your Profile. Put in another BeatLeader player (or tap a clanmate or someone you compared lately) to see a head to head: rank, pp, average ranked accuracy, ranked plays and top play, who wins on the ranked maps you've both played, split by star range, and your closest fights. Three buttons turn it into playlists in Search Results: **Maps [name] beats you on** (closest gaps first), **Their best maps you haven't played** (highest pp first) and a **Snipe list** of maps where you're under 0.5% behind.

### Clan maps (BeatLeader Global Map)
In a BeatLeader clan? Its tag shows as a chip under your name in **Your Profile**. Tap it to open the clan view. On every ranked map, a clan's total is its members' best scores sorted by pp, each worth 80% of the one above, and the highest total owns the map. Only your first clan gets your scores. The view has three lists, all built from BeatLeader's live clan data:
- **Defend**: maps your clan holds by a thin lead, ranked by how much of that lead *your* realistic run would add. Maps where your clan has few scores are where one run moves the number.
- **Capture**: maps another clan owns, with the exact score and accuracy you'd need (no modifiers or Slower Song), where you'd land in your clan's list, and the clanmate who is closest, including "replay without SS" chances.
- **Pile on**: maps your clan can take with one to four more good scores, the same list for everyone in the clan. The ones that suit you come first, with how much your run would add, how many good scores are left and an **Add all** button. After you play one, it shows what your run added.

Your realistic run is your 75th percentile accuracy on no-mod ranked scores near each map's stars, only where you have enough plays to judge. The header shows your clan's rank, maps held, how many members count for it, the net change since yesterday and, from your second visit, the maps gained and lost since your last one. In more than one clan? Pick another one to see it as a what-if. Your usual filters still apply to Defend and Capture, and rows add to Your Playlist like any other result.

### Your AccSaber missions
The AccSaber view has two sides, **You** and **Clan**. Open it from the AccSaber chip in **Your Profile**. You don't need to be in a clan to use the You side.

- Your card at the top of both sides shows your level, your XP to the next one, the XP you gained in the last 24 hours, and your overall rank in the world and your country. The frame around your avatar and your title are what you have equipped on AccSaber, so they change when you swap them there. With no border equipped, the frame uses your title's colors or your clan's.
- **Sign in to AccSaber** (optional) to see your own dailies, weeklies, event missions and clan mission card, grouped by when they reset, with the XP each one pays and how hard AccSaber rates it (Easy to Extreme). It's a read-only sign in through accsaber.com. Sign out, or remove Studio's access, from the menu on your name.
- Your **essence** shows at the top of both sides, no sign in needed. Tap it to open the AccSaber market.
- Missions that name a map show your best next to the score to beat, with a **Likely / Stretch / Long shot** call, and **+** adds the map to your playlist. The others offer map picks that count toward them.
- **Milestones** has its own tab: how many you've finished, the five closest to done, and every milestone by set with your progress and XP. On a phone you can swipe through the tabs, from **You** on into the **Clan** side and back.
- During an AccSaber event, the **Event** list also shows the community missions (optional), with everyone's progress, your share, how many of your clan helped and who helped with each, clanmates first. Finished missions fold into one **Finished** row that opens to the full list by week, and a repeating mission counts its runs in one entry.
- **Map of the Day** sits in the **Today** list with how many players have passed it and the XP it pays so far. Once you've passed it, it moves to the bottom with your score. The **passed** button shows who played it, clanmates first, with today's score next to their best.

Milestones and the Map of the Day are public data, so they work without signing in.

### AccSaber alerts
Tap the bell in the AccSaber view to get notifications on that phone or computer, even with Studio closed. Studio's server checks AccSaber every 5 minutes. On iPhone, add Studio to your Home Screen first. Pick the ones you want:

- **Missions**: near miss, mission done, community mission done (if you helped), your clan card, milestone done, last call, morning lineup, level up and new AccSaber maps. Turning these on asks for one more read-only AccSaber approval, for the server.
- **Clan**: getting hit or broken, your guard coming back, war news and the Monday recap, clan mission done, clan mission needs you, and an enemy one hit from breaking.

### AccSaber clan: season race, wars and missions
In an AccSaber clan? Its chip in **Your Profile** shows your clan's season rank and opens the **Clan** side, which has **Missions**, **Roster** and **Wars** tabs. AccSaber clans don't own maps. They earn standing from three weekly clan missions (and, during a season, from wars), so **Missions** shows this week's three with live progress, who has helped, what you need to do to count, and map picks that move each one:
- **New scores** (Clan scores, Everyone sets scores, and the Standard, Tech and True Acc pushes): ranked AccSaber maps you haven't cleared near your usual complexity, plus old scores below your usual accuracy. A first clear or a better score both count.
- **Clan playtime**: short maps near your level, played or not, since every finished play counts.
- **Clan XP drive**: short first clears, because a first clear pays the full XP bonus. It shows about how much XP each one pays you.

Your usual level comes from your own AccSaber scores in each category. Picks stay at or below the top of the range you've cleared, and maps you've only played with Slower Song are pushed down because AccSaber doesn't count SS runs. **Roster** ranks your clan's members, by season XP unless you pick another sort.

The top of the Clan side shows your clan's season rank and standing, and how far you are from the clan above. With no war on, **Wars** has a **War ready** card with your skill and who you'd be allowed to target.

When your clan is in a war, the chip turns red and a banner appears under your name (it shows from the countdown until the war ends, and never otherwise). The **Wars** tab then shows:
- **The board**: both sides' stake left, damage per hour for the last day, your guard, who has hit you, the latest hits, and the enemies you can hit, closest to breaking first.
- **War maps**: the war's maps ranked by the best hit you could land at your usual accuracy. A hit lands on an enemy whose score you beat, or who has no score there, if their skill is at least 80% of yours. Each map shows how many enemies you beat, your biggest hit, enemies with no score, and chips. Damage numbers are estimates from the war's own rules.

During the prep countdown the war maps are already listed, so you can practice them before hits count.

### Preview before you commit
- Tap a song's cover for **Song info**: the map's details, your best score, the preview, the PP calculator, and buttons to add it to Your Playlist or one of your headset playlists.
- ▶ on any row opens an in-app preview - the map rendered in [ArcViewer](https://allpoland.github.io/ArcViewer/) (notes + audio) plus a BeatSaver audio clip, with links out to BeatSaver and the full viewer.

### Maps like this

Open a ranked map's preview and hit **Similar** to pull up ranked maps that play like it. Candidates are scored on mapper, star rating, NPS profile and the tech-vs-speed mix, then listed best match first with a match percentage, ready to add. A fast way to turn one map you love into a whole set.

### PP calculator (ranked maps)
Work out exactly what a score is worth before you grind it, using BeatLeader's current PP formula (PPv4).

![PP calculator](pp-calc.png)

- **"What would 95% give me?"** - every ranked result and playlist row shows a raw-PP estimate for a target accuracy you set once (in the **PP Range** panel). Unranked maps show nothing, because PP doesn't apply to them.
- **Full calculator per map** - open any map and dial in an exact accuracy (type it or tap 90 / 95 / 97 / 99 / 100). You get the raw PP plus the **pass / acc / tech** breakdown so you can see where the points come from.
- **Speed modifiers** - toggle **SS** (Slower), **FS** (Faster) or **SF** (Super Fast). BeatLeader re-rates a map at each speed, so the calculator swaps in that speed's pass/acc/tech ratings: FS/SF push the rating (and the PP) up, SS pulls it down. Modifiers a map isn't rated for are greyed out.
- **Accuracy reference row** - a quick 90 → 100% PP ladder for the selected speed, so you can eyeball how much each extra tenth of a percent is worth.
- **Sort by PP** - set **Sort by** to **PP @ target acc** to rank the whole result set by earning potential.

### Filter by PP

![PP Range panel](pp-filter.png)

The **PP Range** panel turns all of that into a real filter - "only show me maps worth grinding."

- Set your **target accuracy** and **speed** once (No modifier / SS / FS / SF), then give a **PP range** - a minimum, a maximum, or both. Only ranked maps whose estimated raw PP lands in that band survive; unranked maps drop out while a bound is set.
- That same accuracy and speed drive the **≈pp badge** on every row (shown once your profile is connected or the PP Range panel is open) and the **PP sort**, so what you filter on is exactly what you see - flip to **FS** and the whole list re-evaluates at Faster Song, badges and all.
- A map that isn't rated for the chosen speed is skipped by the range filter (it has no PP at that speed to compare).
- The PP range, accuracy, and speed all save into **filter presets**, so "6★+ tech that pays ≥300pp at 96% FS" is one click away next time.

The math is a port of [BeatLeader's own PPv4 code](https://github.com/BeatLeader/beatleader-website), checked against real scores. Every map has its own accuracy curve, based on its predicted accuracy, how many sliders it has and how short it is, so 98% is worth more on some maps than others. It reports **raw (unweighted) PP** - the value of the play itself, before your profile's weighting. The pass, acc and tech numbers add up to the total, like on BeatLeader.

### Rank-Up Planner (ranked grinders)

Tell it a goal - a flat PP gain, or a target total PP - and Playlist Studio works out the fewest ranked maps that get you there. It learns your accuracy curve the same way **Top pp gains** does, projects the weighted PP each map would add, and greedily picks the most efficient set until the goal is met. You get a projected new total PP and an estimated new global rank, the exact maps with their individual PP gains, and a one-tap **Add all** into Your Playlist. Needs your BeatLeader profile connected. The PP math matches BeatLeader's; how accurate you'll be on a map you haven't played, and the new rank, are estimates.

### AccSaber pools
The **AccSaber Pools** panel (next to For You) loads every ranked AccSaber chart straight from AccSaber, with its category (True Acc, Standard, Tech) and complexity, easiest first. Pick a category, then use the **Your plays** chips to find the charts you haven't played or FC'd and add them.

### Covers & export
- Auto-generated neon cover art - **25 procedural styles and 13 accent palettes**, picked from a live thumbnail grid - drawn from your title and star range. The styles include a set of **Beat Saber–themed** designs: **Note Cubes**, **Saber Slash**, **Bombs**, **Obstacles**, **Note Highway**, **Cut Spark** and **Saber Trails**, alongside the abstract neon ones (Pulse, Grid, Waveform, Spectrum, Vortex, Aurora, and more).
- **Title + subtitle overlay** with adjustable **text position** (Bottom / Center / Off) and **text color** (White / Black / Gold / Green / Blue / Red). The legibility scrim flips automatically - dark behind light text, light behind dark - so the title stays readable on any art.
- **Shuffle art** reshuffles the pattern for a fresh take on the same style.
- **Custom images** - upload your own cover and your title/subtitle overlays it exactly like the generated ones. Every image you upload is saved to a reusable **icon library** so you can reapply it to other playlists (click to reuse, one tap to remove).
- **Covers travel with playlists** - save a playlist and its cover comes back with it on load, whether it's a procedural design or your own uploaded image.
- Exports a spec-compliant `.bplist`: PascalCase difficulty names, embedded Base64 cover, difficulties merged per song, and your play order preserved.

### Studio Sync (Quest mod)
[Studio Sync](https://github.com/Spanky3651/Studio-Sync) is a free mod for Beat Saber on Quest that links your headset to Studio, so playlists go straight onto it with no cable or file copying.

It stays out of the way for PC players. The **Studio Sync** tab in **Save and send** shows up when you're on the Quest browser, when you pick **Quest (USB)** under **Download**, or when you open it from **How it works** or the **Share** tab. *Not on Quest? Hide Studio Sync* tucks it away again. Link straight to it with [`#studio-sync`](https://spanky3651.github.io/Playlist-Studio/?utm_source=github&utm_campaign=readme-playlist-studio#studio-sync).

1. **Install the mod.** Download the `.qmod` from the panel (it always points at the [latest release](https://github.com/Spanky3651/Studio-Sync/releases)). On a PC or Android phone, open [ModsBeforeFriday](https://lauriethefish.github.io/ModsBeforeFriday/) in Chrome or Edge and plug in your Quest, choose **Upload Files** and pick the file. It adds PlaylistCore, BSML and SongCore for you. QuestPatcher works too.
2. **Link your headset.** In game open the **Mods** tab beside song select, pick **Studio Sync** and press **Link**, then type the 6-character code into the panel.
3. **Send playlists.** Build one and press **Send to Quest** in the panel. On the next sync the mod also downloads any songs you don't have (Studio Sync 0.6.0 and later; you can turn this off in its tab).

From then on:
- The headset is the source of truth. **On your Quest** lists every playlist on it (the ones you choose to share in the mod's **Sharing...** list). Each row shows the playlist's cover, its song count and any status; **Edit** is on the row and everything else is under its **•••** menu.
- **Send to Quest** writes the playlist you're building onto the headset as a normal playlist file and keeps it in Playlist Library, linked to that file. With more than one headset linked, pick one or **All headsets**.
- **Add playlist** (next to each headset's name) sends `.bplist` files from your computer straight to that headset, or drop the files on its list. If one with the same name is already there, Studio asks: **Replace it** (the old version is kept as a backup), **Add as a second one**, or **Skip**.
- If a headset already has a playlist with the same name, Studio asks first: **Replace it** (the headset keeps the old version as a backup) or **Send as new**. A new playlist never overwrites a file; if the name is taken on the headset it's saved as "Name (2)" and Studio follows it there.
- **Tap a playlist** to see its maps without opening it (the change still on its way, if there is one).
- **+ adds to**: in the Search Results header, pick one of your headset playlists and **+** sends a map straight into it (**✓** takes it out), no Edit needed. On a computer you can also drag a result onto a headset playlist. Pick **Your Playlist** to go back to building as usual. Tapping a song's cover has the same choice: **+ Existing playlist** lists your headset playlists, and **+** on one adds the map at the picked difficulty.
- The **•••** menu also has **Rename**, **Download .bplist** (the newest copy, as a backup or to share) and, with more than one headset linked, **Copy to** the other headset.
- A playlist that carries a sync link (its `syncURL`, the one PlaylistManager's in-game **Sync** button uses) gets **Sync from** *its site* at the top of its **•••** menu. Studio reads the link and sends that version to the headset, showing how many songs were added and removed. The old version is kept as a backup, so **Restore a backup** brings it back. Only https links work.
- **Add a sync link…** (or **Change sync link…** when it has one) in the same menu writes a link into a playlist that's already on the headset, or takes it off with **Remove link**.
- **Storage** (Studio Sync 0.8.0 and later): a card above the list shows the headset's songs, how much space they take, how many aren't in any playlist and the free space, with a **Clean up songs** button. Favorites are never cleaned up.
- **Favorites** (Studio Sync 0.9.2 and later) is pinned above a headset's playlists when the mod shares them. **Open** lists your in-game favorites with your best score under each song (accuracy, pp and when you played it; misses and leaderboard rank on unranked maps; or Not played yet) and a heart on each to unfavorite or favorite it. The list's sort menu covers the song (name, artist, mapper), your scores (best accuracy, most pp, last played, not FC'd first, not played first) and the map (stars, longest, highest BPM, BeatSaver rating, newest upload, not downloaded first). The hearts on songs in Your Playlist, in Search Results and in a headset playlist's song list do the same for that headset. Changes go one song at a time, so hearts changed in game and in Studio both stay. Its **•••** menu has **Show in Search Results** (every filter and the Your plays chips then work on them), **Make a playlist from favorites** (or only the ones not played yet, not FC'd yet or ranked), **Cancel the waiting changes**, **Clean up** (unfavorites songs that aren't downloaded or are gone from BeatSaver, after asking), **Get the missing songs**, **Copy favorites to** another headset (adds only), **Download favorites .bplist** and **Restore from a backup**. In Search Results, the **♥ Favorites** chip in the Your plays bar shows only your favorites (and stacks with the other chips), and **Favorites** in the sort puts them first. **Prune** can keep or remove favorites from Your Playlist, and **Stats** counts them. **Add favorites** above Your Playlist adds them all to the list you're building, and a headset playlist's **•••** menu has **Add all songs to favorites**. If the game is reset and the favorites come back empty, Studio offers to restore its last copy. When favorites aren't shared (the **Favorites** switch under **Sharing...** in the mod), the hearts and these options stay hidden.
- **Edit** opens a headset playlist in Your Playlist. Whatever you're editing saves itself: changes go to the library and to the headset a couple of seconds after you stop, and the headset replaces its copy on the next sync, keeping a backup. While it's open, **+ adds to** shows its name. **Done editing** closes it, so you can start a new playlist.
- Nothing gets replaced by surprise. If the playlist changes somewhere else while you edit it (in game, in another browser, or from a script using your library key), Studio pauses saving and asks: use the newer version, or keep yours. A playlist with a change still on its way to the headset opens as that change.
- **My order**: drag a playlist by the grip at the start of its row (or focus the grip and use the arrow keys) to put a headset's list in your own order. It's saved with your library, so every browser shows the same order, and a playlist that's new on the headset shows up at the top until you place it. With 8 or more playlists, the sort menu also has A to Z and Last changed, and dragging pauses while the filter has text.
- **Restore a backup** in a playlist's **•••** menu lists its backups (the last 3 versions before an edit). Pick one and the headset puts it back on the next sync, backing up the version it replaces so a restore can be undone.
- **Delete** (also in the **•••** menu) removes a playlist from the headset after one confirm. Nothing is erased: the headset keeps it as a backup, and it shows under **Recently deleted** for 30 days with a **Restore** button. Tick **Also delete songs no other playlist uses** to free up the space too. Until the headset syncs, **Undo** takes back a delete, restore or new send. Delete shows once the headset runs Studio Sync 0.5.0 or later.
- Playlists linked through a hosted copy before this get a one-click **Move to headset**. **Manage headsets** shows **Unlink**, which stops syncing a headset, and **+ Link another headset**. The pencil next to a headset's name renames it (a new headset starts out as "Quest"), so two Quests are easy to tell apart.

The headset syncs when the game starts, when you return to the main menu, when you open its tab, or with **Sync now**. Your browser holds the library key; the headset holds its own token, and either side can unlink. To use Studio Sync on your phone or another computer, open *Use Studio Sync on your phone or another computer* at the bottom of Studio Sync and scan the QR code with your phone's camera, or copy the key and choose *Use its key instead* in step 2 on the other device. Treat the code and the key like a password.

Covers come from the playlists the headset shares: Studio reads each one once, keeps a small copy in your browser, and only reads it again after the playlist changes.

### Save, reload & import
- **Filter presets** - save filter combos you reuse (e.g. "6★ tech warmup") from the **Presets** button next to Reset, and load one with a tap
- **Playlist Library** - save and reload whole playlists (cover included)
- **Gallery** - **Browse the gallery** loads ready-made playlists in one click: three starter lists for new players (BeatSaver's best-rated maps, each set to an easy, medium or harder difficulty) and the official AccSaber pools, all pulled live so they're never stale. New players also get a link to it from the empty results
- **Library backup** - **Back up library** downloads every saved playlist, preset and saved icon as one file; **Restore backup** merges it back on any computer without overwriting anything
- **Session autosave** - an accidental refresh won't lose your work in progress
- **Import `.bplist`** - open an existing playlist to edit it, from the Library tab, the **Import** button on an empty Your Playlist, or by dropping the file on the page; covers stored as either a data URI *or* raw base64 both load, for broad compatibility with community playlists. While you're editing a headset playlist, the maps go into that playlist, even if you emptied it first
- **Combine playlists** - merge several `.bplist` files and/or saved playlists into one. A song that shows up more than once is kept once, where it first appears (same song and difficulty, or any difficulty if you tick that option), and a live summary shows how many duplicates go. Start a new playlist or add to the one you have, then name it, pick a cover and export like any playlist. Pick several files in **Import .bplist** or drop several on the page to open it with them
- **BeatLeader enrichment** - `↻ Fill data` fills in stars / NPS / duration / cover for imported songs by hash; `★ Refresh ratings` re-checks every song in the playlist to catch rating recalcs

### Refine an imported (or built) playlist
Import a big list, then prune it down in place - no spreadsheet, no re-adding maps one by one. The **Prune** tab runs bulk actions on whatever's in **Your Playlist**, using the same play-history definitions as the search filters.

- **Quick actions** - one tap each: **Remove played**, **Remove FC'd**, **Keep unplayed**, **Keep near-FC**. "Import my playlist, drop everything I've already played, re-export" is a single click.
- **Any criterion, two directions** - pick a criterion and either **Remove matching** or **Keep only matching**:
  - *Play history* - played / unplayed / FC'd / played-but-not-FC / near-miss FC / my accuracy ≥ or < a threshold / not played in over a year.
  - *Difficulty* - star rating inside a min–max range (trim a mixed list down to one band).
- **Live preview** before you commit - "Matches 12 of 80 - Remove leaves 68, Keep leaves 12" - so you always see the result first.
- **One-tap Undo** restores the playlist exactly as it was if a prune wasn't what you wanted.
- Play-history tools need your BeatLeader profile connected (the panel says so and disables them until it is); the star-range tool works on any map with a rating - run `↻ Fill data` first if imported maps show no stars.

Typical uses: refresh a grind list by dropping everything you've now FC'd, thin a huge import down to just unplayed maps, keep only your sub-90% plays to practice, prune stale maps you haven't touched in a year, or cut a 10★ playlist down to the 7–8★ band.

### Playlist stats

A collapsible **Playlist Stats** panel gives you a quick read on the shape of whatever is in Your Playlist: song count, total runtime, average stars, average PP and mapper count, plus a star-rating histogram, an NPS spread curve, and a tech-vs-speed balance bar. All computed in your browser from the maps you have added, with no extra calls.

### Warm-up

**Warm-up** reorders Your Playlist into a smooth difficulty climb, so a set plays like a real practice session instead of a random pile. Order by stars or NPS, choose warmup-to-peak or peak-to-cooldown, see a live preview of the curve, and apply it in one tap.

### In-game sync (optional)
Keep a playlist you host online, and refresh it inside Beat Saber with [PlaylistManager](https://github.com/rithik-b/PlaylistManager)'s **Sync** button - no re-importing. This writes a `syncURL` into the exported file's `customData`; when the mod sees it, the playlist gets a Sync button that re-downloads the file from your address. **Off by default** - it lives under **Hosted link** in the **Share** tab of Save and send, and does nothing unless you set it up.

- **Your own host, or Studio's.** Paste your own address and nothing is uploaded - the app only writes the address you paste. Or hit **Host this playlist** and Studio keeps a copy for you and fills in the address (see *Hosted sync* below).
- **One box** - open **Use my own host instead** under Hosted link and paste the URL your `.bplist` will live at (e.g. `https://mysite.com/playlists/mix.bplist`). Whatever you type goes straight into `customData.syncURL`; a live hint confirms it's a valid link.
- **Round-trips on import** - open a `.bplist` that already has a `syncURL` and the box fills itself back in.
- Your URL is remembered in your browser, so re-publishing is just: edit → export → re-upload to the same spot.

> The URL must point at the **raw file** (not a web page) and stay constant. If you move or rename the hosted file later, existing copies stop syncing - keep the same path and just overwrite the file to push an update.

#### Hosted sync
No website? Open the **Share** tab and hit **Host this playlist** under Hosted link. Studio stores a copy on the Playlist Studio relay and writes its address into the file. Load the file on your headset once, then the in-game **Sync** button pulls every update. **Update hosted copy** pushes changes and **Stop hosting** deletes it. Each hosted playlist has a private edit key kept in your browser (and in library backups). Lists expire 180 days after their last update unless a headset keeps syncing them.

### Share by link

Pack your whole playlist into a single link with **Share Playlist**. The maps, title and author are encoded straight into the URL, so there is no hosting and no account - anyone who opens the link imports the set instantly. Great for tournament pools and sending a playlist to a friend. Paste a shared link into the import box to load it, and opening a share link loads the maps and then tidies the URL. If a headset playlist is open, it's saved and closed first, and **Undo clear** reopens it.

### Made for mobile too
- A fixed bottom **tab bar** - **Filters / Results / Playlist** with live count badges - switches between the three views so you're not scrolling one endless column. You can also swipe left or right to change tabs, and each one remembers where you were. A search jumps you straight to **Results**, the **Search** button floats within easy reach while you filter, touch targets are enlarged, and map previews go full-screen.
- The desktop two-column layout is untouched; the mobile treatment only kicks in on small screens.
- **Install it like an app.** In Chrome or Edge, choose **Install app** from the menu (on iPhone, **Add to Home Screen** in Safari). It gets its own icon and opens in its own window. On a computer, Playlist Studio links you click open in that window, and you can double-click a `.bplist` to open it in Studio (Chrome asks the first time). Links and files go to the window that's already open, so you never end up with two Studios, and with maps already in Your Playlist a share link or file asks **Merge** or **Replace** first.

### Beat Saber flair
- The logo crosses its sabers on load, a saber **slash** sweeps across on every search, and the Search button and logo carry a slow idle glow.
- **Falling blocks** - a switch in the footer drops red and blue note blocks behind the app. It's off by default and remembered.
- Everything is smooth with **no flashing or strobing**, and it all stays off if your device has *reduce motion* turned on.

### Clear feedback while it works
- Long scans are impossible to miss: the Search Results panel shows a Beat Saber equalizer with a **live "N of M maps" counter** and a progress bar, a slim neon bar sweeps across the top of the page, and the Search icon spins until the pull completes.

## Getting started

**Just open it.** Go to **[Playlist Studio](https://spanky3651.github.io/Playlist-Studio/?utm_source=github&utm_campaign=readme-playlist-studio)** in any modern browser. Nothing to install and no account.

**Or run your own copy.** Download **`index.html`** and open it in Chrome, Edge or Firefox - the styles, cover generator, exporter and app logic are all inlined. You can also fork this repo and turn on GitHub Pages (*Settings → Pages → deploy from `main`*), then open `https://<user>.github.io/<repo>/`. Searching, building and exporting work the same. Hosted playlists, Studio Sync, AccSaber sign in and alerts only work on the official site, because Studio's server only accepts those from there.

## How the connection works

BeatLeader's API doesn't send cross-origin CORS headers, so a browser can't call it directly from a file or a third-party site - it fails with *"Failed to fetch."* Playlist Studio gets around this by sending read-only public requests through its own relay. If the relay doesn't answer, it tries two public CORS relays (allorigins and codetabs), then a direct call. There's nothing to configure.

The relay is a Cloudflare Worker (`relay-worker.js` in this repo). As a relay it only passes on BeatLeader, BeatSaver and ScoreSaber. It also runs hosted playlists, Studio Sync and the AccSaber alerts, using a KV namespace bound as `PLAYLISTS`, a Durable Object bound as `RUSH` and a 5-minute cron. It deploys with Wrangler from the `worker` folder (`npx wrangler deploy`; the settings are in `worker/wrangler.toml`). AccSaber sends CORS headers, so Studio calls it directly.

If you run your own CORS relay and would rather use it, point the app at it under **Ranked Status & Sort → Advanced: custom relay**. (Map previews use BeatSaver and ArcViewer directly - both are CORS-friendly, so they need no relay.)

**BeatSaver mode needs no relay at all.** BeatSaver *does* send CORS headers, so tag searches (and Quick Add lookups) call it directly from your browser - which is why the relay settings disappear when you switch to the BeatSaver source.

## Installing a playlist in Beat Saber

1. Export the `.bplist` from Playlist Studio.
2. Drop it into your Beat Saber `Playlists` folder - on PC that's usually `…\Steam\steamapps\common\Beat Saber\Playlists\`.
3. In-game, refresh your song list. The [PlaylistManager](https://github.com/rithik-b/PlaylistManager) mod loads the playlist. The file lists the songs but doesn't contain them, so open the playlist and use PlaylistManager's download button to grab any you don't have.

New to mods? The [BSMG wiki](https://bsmg.wiki/) walks you through installing them on PC and Quest.

### On Quest
No cable at all: install the **Studio Sync** mod and send playlists from the Studio Sync panel (see *Studio Sync (Quest mod)* above).

With a cable: open **Download** under Save and send, pick **Quest (USB)** and hit **Send to Quest**. Plug the headset into your computer with a USB cable and use Chrome or Edge. The first time, put the headset on after you pick it and accept **Allow USB debugging?** (tick **Always allow from this computer**). The browser gets its own approval, separate from SideQuest or adb, so it shows up once even if those already work. Studio finds your PlaylistManager folder, writes the playlist there and lets go of the headset afterwards so SideQuest and adb keep working. If it says the headset hasn't answered, another tab or app that talks to the Quest (HSV Config Generator, MBF, SideQuest, adb) is holding the connection: close it, unplug and replug the cable, and try again. Restart Beat Saber to see a new playlist. Prefer SideQuest? Download the `.bplist` and copy it to `ModData/com.beatgames.beatsaber/Mods/PlaylistManager/Playlists` on the headset.

### Keeping a playlist in sync

Want the playlist to update itself in-game whenever you change it? Set up a **Hosted link** in the **Share** tab before exporting (see *In-game sync* above):

No hosting of your own? Use **Host this playlist** instead of steps 1 and 2.

1. Pick where you'll host the file and let the helper build the `syncURL`, then export.
2. Upload the exported `.bplist` to that address.
3. Import it into the game once (steps above). PlaylistManager now shows a **Sync** button on that playlist.
4. To push a change later: edit it in Playlist Studio, re-export, and overwrite the file at the **same** address. Hit **Sync** in-game to pull it - the playlist (songs, title, cover) updates in place.

## Privacy

- No account and no cookies. Page views are counted with [GoatCounter](https://www.goatcounter.com/), a privacy-friendly counter. Studio also counts which features get used, and when you connect a BeatLeader profile it counts that public profile name and the time you connected (the last 60 connects are kept), so the developer can see who uses Studio and when. Studio remembers which profile is yours (the one connected in your browser on the most days); when you connect someone else's profile to look them up, it's counted as a lookup by your profile instead, so the stats page can show it under your name rather than as a new player.
- Presets, saved playlists, saved cover icons, your filters and working session, your connected profile + synced scores, and your AccSaber sign in are all stored in your browser's local storage. Playlists stay there unless you send one with **Studio Sync** or choose **Host this playlist**, which stores that one playlist (songs, title, cover) on the Playlist Studio relay until you hit **Stop hosting** or it expires.
- API requests hit BeatLeader, BeatSaver, ScoreSaber and AccSaber (public data), with BeatLeader and ScoreSaber going through the relay (or one of the two public relays if it's down). These are anonymous, read-only requests.
- **AccSaber sign in** is optional and read-only: it covers who you are and your missions. If you turn on alerts, the relay keeps your browser's notification address, your public AccSaber id and your alert choices. For mission alerts it also keeps its own read-only AccSaber sign in for you, encrypted. Turning alerts off on your last device deletes it.
- **Send to Quest** with a cable talks to your headset straight from your browser; the playlist never leaves your computer.
- **Studio Sync** sends the playlists you choose to the relay for your linked headset to pick up. Linking uses a one-time code, not an account. The relay also keeps each headset's mod version and which days it synced. While a BeatLeader profile is connected in Studio, the relay keeps that public profile name and id with your linked library, so the developer can see who uses Studio Sync. When the mod shares your favorites, the relay keeps their song hashes and a few earlier copies so they can be restored. When its panel is showing, Studio asks GitHub once per visit for the latest mod release so the download link stays current.

## Built with

Vanilla HTML, CSS and JavaScript - no framework and no build tooling. The single `index.html` inlines the stylesheet, the canvas cover generator, the `.bplist` exporter, and the application logic.

- Map data - [BeatLeader](https://api.beatleader.com) (ranked catalog, scores, PP) and [BeatSaver](https://beatsaver.com) (full catalog, tags)
- Map previews - [BeatSaver](https://beatsaver.com) + [ArcViewer](https://github.com/allpoland/ArcViewer)
- Export format - [PlaylistManager](https://github.com/rithik-b/PlaylistManager)
- Extra stats, history and missions - [ScoreSaber](https://scoresaber.com) and [AccSaber](https://accsaber.com)
- Quest transfer - [ya-webadb](https://github.com/yume-chan/ya-webadb) (adb 2.6.4, adb-daemon-webusb 2.3.2, adb-credential-web 2.1.0), built into the page as one matched release

## Adding gallery entries

The gallery reads `gallery/index.json`. Each entry has a `name`, a `description`, an optional `author` and `tags`, and one source: `"type": "url"` with a live `.bplist` link (the host must allow CORS), `"type": "file"` with a `.bplist` saved in the `gallery/` folder, `"type": "share"` with a Playlist Studio share code, or `"type": "beatsaver"` to build a live list from a BeatSaver search: `query` holds the search parameters (for example `{"sortOrder": "Rating", "curated": true}`), `pick` the notes-per-second window used to choose one Standard difficulty per map (`{"minNps": 1.5, "maxNps": 3.5}`), and `count` how many maps to take.

## More tools

Other free Beat Saber projects by MSploit:

- **[ReeSaber Studio](https://spanky3651.github.io/ReeSaber-Studio/?utm_source=github&utm_campaign=readme-playlist-studio)** - A visual preset editor for the ReeSabers mod, with a live 3D preview and `.json` / `.reesaber` export.
- **[HSV Config Generator](https://spanky3651.github.io/HSV-Config-Generator/?utm_source=github&utm_campaign=readme-playlist-studio)** - A visual editor and live simulator for HitScoreVisualizer configs, with push-to-Quest over USB.
- **[Studio Sync](https://github.com/Spanky3651/Studio-Sync)** - A Quest mod that links your headset to Playlist Studio, so playlists you build in the browser land in Beat Saber with no cable.
- **[Flick Saber](https://flicksaber.com/?utm_source=github&utm_campaign=readme-playlist-studio)** - A two-thumb rhythm game for your phone that plays custom maps from BeatSaver.
- **[Beat Saber Games](https://beatsabergames.com/?utm_source=github&utm_campaign=readme-playlist-studio)** - Community Beat Saber games and events.

## Credits

Made by **MSploit** - [BeatLeader profile](https://beatleader.com/u/76561199153577883)

Not affiliated with Beat Games, BeatLeader, BeatSaver, ScoreSaber or AccSaber.

## License

Released under the [MIT License](LICENSE).
