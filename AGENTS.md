# AGENTS.md — instructions for AI assistants working in this repo

This repo is a static website (GitHub Pages, served from the repo root) that
collects image generation prompts and shows what each prompt does to sample
photos. There is no build step. `index.html` fetches `index.json` and renders
everything from it — never hardcode entries into the HTML. The page has two
tabs: Samples (left = original photos, right = generated images, filterable
by keyword, prompt, and the model recorded in each sample's `generations.json`,
which the page also fetches) and Prompts (card catalog with a keyword
search; clicking a card opens a detail view with the prompt text extracted
from its `prompt.md` — the `## The prompt` section — plus a copy button on
the left, and the post images + samples for that prompt on the right). Keep
those data flows working when editing the page: manifest-driven, plain
static files, no frameworks.

## Structure

- `reference/<style-slug>/` — one folder per prompt.
  - The slug is the style's name in kebab-case, **at most 3 words**
    (e.g. `frosted-glass`, `notebook-hand-drawn`).
  - `prompt.md` — required. Must contain: style name (original language and
    English), the creator's name, a link to the source post, the date of the
    post, a summary of the prompt, and an English translation of any
    non-English introduction. Link to the source for the prompt's full text
    rather than transcribing another creator's long prompt wholesale.
  - `post-NN.<ext>` — **all** of the source post's example images, numbered
    in post/set order (`post-01.jpg`, `post-02.jpg`, …), not just the first.
- `samples/<input-slug>/` — one folder per input photo.
  - `input.<ext>` — the input photo.
  - `<style-slug>.<ext>` — the generated output of applying that prompt to
    this input. One output file per prompt, named exactly after the
    prompt's slug.
  - `generations.json` — required. Records every generation for this
    sample (see schema below).
- `index.json` — the manifest. `index.html` renders only what is listed here.

## Fetching a source post — use the browser

Source posts live on creator profiles (e.g. Emerson post on Facebook) that
the Facebook connector/CLI **cannot read**: profile reads return 403
("only readable for the viewer or the viewer's friends") and post reads
return 404, even for public posts. Do not conclude a post is deleted from
those errors, and do not keep retrying the connector for it.

Instead:

1. Use the **live browser signed in to the user's Facebook account**
   (read-only: never post, like, comment, or follow). The user approves
   any sign-in card if one appears.
2. Open the post's photo/set link. For a multi-photo set, step through the
   photo viewer with **Next until it cycles back to the first photo** —
   that count is the set size. Download **every** image, at the highest
   resolution the viewer serves, in set order.
3. Check any companion reel/video for the same style: scrub through it and
   compare its frames with the set images before downloading anything
   extra — reels are often slideshows of the same set (duplicates are
   not downloaded again).
4. Check the creator's feed for the same day for any other post in the
   same style; ignore neighbouring posts in other styles.
5. Save the images as `reference/<style-slug>/post-NN.<ext>` in set order,
   list them all in `prompt.md` and in `index.json` (`reference_images`),
   and **write the post down in the Source post log below** (URLs, set
   ID, image count and order, titles, fetch date, where the prompt text
   lives).

**Only archive posts that have an image set** (rule set by the user
2026-10-22). A style posted only as a reel/video, with no companion
photo set, is skipped — do not file an entry for it. Reels still get
frame-checked when they accompany a set, to catch set-external
examples. (Three reel-only entries were filed before this rule —
`small-illustration`, `out-of-frame`, `clean-illustration`. The first
two were later reconciled with set-bearing postings (Sep 11 and
Sep 12, 2026) and are regular set entries now. `clean-illustration`
never had a set; the user decided on 2026-10-23 to **keep it as its
own entry** — it is the catalog's one standing reel-only exception.)

## Source post log

### frosted-glass — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post, Taipei-based creator profile
  (`facebook.com/profile.php?id=61580979040009`, 13K followers; also on
  Threads as @emersonigpost). He shares AI photo-transformation prompts
  and puts the full prompt in a pinned comment for followers to copy.
- **Style:** Frosted Glass · 磨砂玻璃, posted **Oct 21, 2026**.
- **Photo post:** multi-photo set, set ID `122157741747032634`, entry
  photo https://www.facebook.com/photo/?fbid=122157740547032634&set=pcb.122157741747032634
  — observed at fetch time: 1.1K likes, 274 shares. Its pinned comment
  announces (in Chinese) that the complete frosted-glass GPT prompt is
  in the comment below; the full prompt text lives there and in
  `reference/frosted-glass/prompt.md` we keep a structural summary plus
  this link.
- **Reel:** https://www.facebook.com/reel/1129000273148479 — a 0:24
  slideshow of the same set images (verified at several playback
  positions); no distinct cover image, nothing extra to download.
- **Images:** the set contains exactly **12** photos (viewer cycled back
  to the first after #12), all downloaded at 1086×1448 and saved as
  `reference/frosted-glass/post-01.jpg` … `post-12.jpg`. Set order
  (fbids): 122157740547032634, 122157740325032634, 122157741009032634,
  122157740295032634, 122157740589032634, 122157740649032634,
  122157741219032634, 122157740379032634, 122157740775032634,
  122157741195032634, 122157740883032634, 122157740949032634.
  Poster titles, in order: 1 "Wishes in the Sunlight" (wooden prayer
  plaques), 2 "Global Connections" (stacked shipping containers),
  3 "A Quieter Day" (café interior), 4 "Everyday Journeys" (fuel
  nozzle), 5 "City Contrast" (old houses vs. towers), 6 "Foundation"
  (construction site), 7 "Daily Archive" (apothecary drawers), 8 "Lost
  Summer" (empty pool), 9 "Night Market" (food stall), 10 "Daily Space"
  (café tables), 11 "BBQ Moments" (grill), 12 "Temple Gathering"
  (temple banquet).
- **No other Oct 21 frosted-glass post exists** on the creator's feed —
  that day carried only this photo set and the reel.

### notebook-hand-drawn — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as frosted-glass above).
- **Style:** Notebook Hand-Drawn · 筆記本手繪感, posted **Oct 22, 2026**.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid029Kh69s6qeKzC6MRYN6JPtJUQMFHiP7cY5xE4obf2hWXU1yBzRN1zHDEMqWm2AtfTl&id=61580979040009
  — multi-photo set, set ID `pcb.122158056891032634`; observed at fetch
  time: 187 likes, 14 comments, 31 shares. Its pinned first comment
  (Oct 22, 1:09 AM) carries the full GPT prompt in English with a
  Chinese intro/outro; `reference/notebook-hand-drawn/prompt.md` keeps a
  structural summary plus this link. Example photos credited to Pexels
  in the post.
- **Reel:** https://www.facebook.com/reel/791805547361304 — opens on the
  fishing-boat example, then cycles the same set images; the fishing
  boat is set photo #11, so there is no distinct video-only image.
- **Images:** the set contains exactly **11** photos (the feed preview
  suggested 10 — stepping Next through the viewer cycled back only
  after 11), all downloaded at 1086×1448 and saved as
  `reference/notebook-hand-drawn/post-01.jpg` … `post-11.jpg`.
  Subjects, in order: 1 girl in a wheat field at sunset, 2 path between
  rice fields, 3 red tram by the National Theatre (Prague), 4 koi fish,
  5 spiral staircase from above, 6 produce market stall, 7 woman in red
  through a brick archway, 8 galloping horse, 9 toucan, 10 lemons on
  the branch, 11 fishing boat at sea.

### blue-red-risograph — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Blue-Red Risograph · 藍紅色印刷瑕疵感 (two-color Risograph
  with print-misregistration feel), posted **Oct 20, 2026**.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122157723243032634/
  — multi-photo set, set ID `pcb.122157723243032634`; observed at fetch
  time: ~113 likes. Its first comment carries the full GPT prompt;
  `reference/blue-red-risograph/prompt.md` keeps a structural summary
  plus this link. **No companion reel** was found for this post (the
  same-day "Fresh energy anthem" video is a separate non-prompt post).
- **Images:** exactly **12** photos, all downloaded at 1086×1448 and
  saved as `reference/blue-red-risograph/post-01.jpg` … `post-12.jpg`.
  Subjects, in order: 1 skateboarders at sunset, 2 woman with umbrella
  on a rainy night street, 3 orange tabby cat, 4 lone tree at sunset,
  5 spiral staircase, 6 woman on a round table by a window, 7 white
  wall with blue flower pots, 8 industrial ventilation fans, 9 bearded
  man on a balcony, 10 green bicycle, 11 fisherman in a stormy sea,
  12 man reading a burning newspaper.

### impasto-oil-painting — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Impasto Oil Painting · 厚塗油畫, posted **Oct 17, 2026**.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122157436305032634/
  — multi-photo set, set ID `pcb.122157436305032634`; observed at fetch
  time: ~405 likes, 61 shares. Its pinned comment (7:15 PM) carries
  the full GPT prompt; `reference/impasto-oil-painting/prompt.md`
  keeps a structural summary plus this link.
- **Reel:** https://www.facebook.com/reel/1368785928438401 (637 likes,
  89 shares) — a slideshow of the same set images; no distinct
  video-only image.
- **Images:** exactly **9** photos (the post grid suggested 10 — the
  viewer's Next cycle and a gap-free fbid run confirm 9), all
  downloaded at 1086×1448 and saved as
  `reference/impasto-oil-painting/post-01.jpg` … `post-09.jpg`.
  Subjects with their printed titles, in order: 1 alley crossing
  ("In Between"), 2 blue roadside-stall tables ("Quiet Corners"),
  3 savanna sunset ("GOLDEN HORIZON"), 4 lifeguard tower ("HORIZON"),
  5 tree-lined path ("Passage"), 6 green-door wall ("STILLNESS"),
  7 red convertible at fairy chimneys ("OPEN TERRAIN"), 8 kimono with
  red parasol ("PASSING LIGHT"), 9 black dog with a ball ("FETCH").

### Catalog reconciliation note (2026-10-22)

The profile catalog phase counted the Oct 22 "globe-amaranth /
trolley" set and an "Oct 22 hydrangeas video" as separate unarchived
posts. Both are the **notebook-hand-drawn** post/reel pair already
archived above: globe amaranth and the trolley are its set photos #2
and #3, and "hydrangeas" is the reel's audio title ("I love
hydrangeas" · BlueSKY/Suno AI). When looping the catalog, de-duplicate
by set ID / reel ID before counting a post as new.

### flat-silhouette — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Flat Silhouette · 平面剪影 ("Flat Silhouette Still Life on
  a Dark Ground"), posted **Oct 19, 2026**.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122157583593032634/
  — set ID `pcb.122157583593032634`; observed: 231 likes, 11 comments,
  37 shares. First comment carries the full GPT prompt;
  `reference/flat-silhouette/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/956300350882889 ("Better
  Days · soonflow", 0:28) — mostly the same set images, but its final
  frame shows one extra poster, "BEND" (winding forest road), NOT in
  the photo set and not archived as an image here.
- **Images:** exactly **11** (grid suggested 12; viewer cycle confirms
  11), saved as `reference/flat-silhouette/post-01.jpg` … `post-11.jpg`.
  Subjects with printed titles: 1 wedding couple "VEIL", 2 portrait
  "BREATHE", 3 lighthouse "BEACON", 4 woman with camera "MOMENT",
  5 still life "PALM", 6 cabin "CABIN", 7 swans "SWANS", 8 coffee
  grinder "GRINDER", 9 dried flowers "STEMS", 10 attic room "ATTIC",
  11 waterfall "WATERFALL".

### bright-illustration — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Bright Illustration · 明亮插畫, posted **Oct 16, 2026**
  (marked AI content; example photos credited to Pexels).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122157304473032634/
  — set ID `pcb.122157304473032634`; observed: 648 likes, 28 comments,
  183 shares. First comment carries the full GPT prompt;
  `reference/bright-illustration/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1696345812014944 — cycles
  the same set images; no distinct video-only image.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/bright-illustration/post-01.jpg` … `post-10.jpg`.
  Subjects with printed titles: 1 puddle reflection "AFTER THE RAIN"
  No. 12, 2 maple leaves on windshield "AFTER THE RAIN" No. 18,
  3 skyscrapers "INDER SKY" (as printed), 4 riverside "RIVERSIDE TOWN"
  No. 34, 5 running track "AFTER RAIN" No. 07, 6 roof drips "AFTER THE
  RAIN" No. 27, 7 underpass "PASSAGE", 8 LPG inspection "INSPECTION",
  9 night-market cook "Night Craft" No. 01, 10 brick wall "SURFACE
  MEMORY".

### small-illustration — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Small Illustration · 小插畫, posted **Oct 16, 2026** as a
  **reel-only** post — https://www.facebook.com/reel/2140751013477384
  (0:14; observed: 437 likes, 15 comments, 57 shares). The author's
  comment on the reel carries the full GPT prompt;
  `reference/small-illustration/prompt.md` keeps a structural summary.
- **No photo set exists for this style** (verified by feed adjacency),
  so this entry has no `post-NN` images; the reel's frames (coastal
  city with Guishan Island, matcha tea scene, two women at a
  waterfront, a road through green hills, a coastal train) are video
  stills, not downloads.
- The creator calls this a fine-tuned variant of an earlier 插畫
  prompt style further down the feed — that earlier style is a
  separate catalog entry, still to be read.

### blueprint-cyanotype — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Blueprint · 藍圖 (cyanotype 藍曬), posted **Oct 16,
  2026** (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122157207279032634/
  — set ID `pcb.122157207279032634`; observed: 103 likes, 2 comments,
  13 shares. First comment (4:47 AM) carries the full GPT prompt;
  `reference/blueprint-cyanotype/prompt.md` keeps a structural summary.
- **Companion videos:** reel https://www.facebook.com/reel/1094442029872722
  ("Brew · Luminary Lofi & Jazz Cafe") cycles the set posters; a short
  "dog" video post (photo-form permalink, fbid 122157208755032634)
  shows only set photo #1's poster. No distinct video-only example.
- **Images:** exactly **10** (grid suggested 11; viewer cycle confirms
  10), saved as `reference/blueprint-cyanotype/post-01.jpg` …
  `post-10.jpg`. Subjects: 1 hands cradling a Labrador, 2 Taichung
  Station canopy, 3 rainy bench through wet glass, 4 boat on a calm
  lake, 5 angle grinder sparks, 6 scaffolding workers, 7 butterfly on
  blossoms, 8 cat on a fence, 9 bearded profile at a window,
  10 Parthenon under scaffolding. No printed titles (the prompt
  forbids lettering). Note: an earlier side reading mis-recorded this
  style as reel-only; it has a full photo set, archived here.

### woven-tapestry — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Woven Tapestry · 織 ("Visual Memory Extraction × Minimal
  Jacquard Tapestry"), photo set posted **Oct 14, 2026**, companion
  reel **Oct 15, 2026** (marked AI content; photos credited to Pexels).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122157012969032634/
  — set ID `pcb.122157012969032634`; observed: 144 likes, 10 comments,
  19 shares. First comment carries the full GPT prompt (same caption
  and prompt as the reel); `reference/woven-tapestry/prompt.md` keeps
  a structural summary.
- **Reel:** https://www.facebook.com/reel/2279102152936318 — its 4
  examples all duplicate set photos; no distinct video-only example.
- **Images:** exactly **9** (feed grid suggested 7; viewer cycle
  confirms 9), saved as `reference/woven-tapestry/post-01.jpg` …
  `post-09.jpg`. Subjects: 1 fisherman with net and coracle boat,
  2 angle grinder sparks, 3 mountain sunset behind a fence, 4 foggy
  night street from a car, 5 socket-wrench set, 6 workers painting
  steel pipes, 7 night intersection with cyclists, 8 Coca-Cola bottle
  in dry leaves, 9 vintage sofa before baled cardboard. No titles.

### rough-brushed-lines — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Rough Brushed Lines · 粗糙手抹線條, posted **Oct 14,
  2026** (marked AI content; photos credited to Pexels).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122156855169032634/
  — set ID `pcb.122156855169032634`; observed: 139 likes, 3 comments,
  22 shares. First comment carries the full GPT prompt;
  `reference/rough-brushed-lines/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1940504943576247 — its 9
  examples all appear in the set. Title variant: the aurora poster
  reads "STAY VISIBLE" in the set but "STAY FREE" in the reel.
- **Images:** exactly **12** (grid suggested 13; viewer cycle confirms
  12), saved as `reference/rough-brushed-lines/post-01.jpg` …
  `post-12.jpg`. Subjects with printed titles: 1 tape dispenser "PACK
  WITH CARE", 2 armchair "SIT LATER", 3 pink-streaked portrait "BE
  BOLD", 4 rock climber "KEEP CLIMBING", 5 tennis ball "STAY IN",
  6 iced coffee "SIP SLOW", 7 yellow Fiat 500 "PARK CAREFULLY",
  8 sailboat "KEEP SAILING", 9 rotary telephone "STAY IN TOUCH",
  10 aurora shore "STAY VISIBLE", 11 pour-over coffee "FRESH COFFEE",
  12 flower bouquet "HANDLE GENTLY". Each also has a vertical
  micro-caption on its right edge.

### woodcut-print — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Woodcut Print · 木刻版畫, posted **Oct 12, 2026**
  (marked AI content; photos credited to Pexels).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122156706693032634/
  — set ID `pcb.122156706693032634`; observed: 313 likes, 18 comments,
  58 shares. First comment carries the full GPT prompt;
  `reference/woodcut-print/prompt.md` keeps a structural summary.
- **Companion videos:** reel https://www.facebook.com/reel/2076539576310270
  and a companion permalink post whose player resolves to the same
  reel — both cycle set posters; no distinct video-only example.
- **Images:** exactly **11** (grid suggested 12; viewer cycle confirms
  11), saved as `reference/woodcut-print/post-01.jpg` … `post-11.jpg`.
  Subjects with printed titles: 1 vinyl tonearm "Vinyl Moments",
  2 screen-repair workers "Working Days", 3 sign-painting shop "Sign
  Painting", 4 cold-noodle stall 涼麵, 5 scooter alley "Alley Days",
  6 father and daughter "Together Always", 7 snowy forest "Winter
  Path", 8 street-food stall 豆簽, 9 red umbrella couple "Rainy Day",
  10 newsstand 報紙, 11 Vietnamese bookstore "Hiệu Sách".

### paper-cut — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** High-Saturation Paper-Cut · 高彩度剪紙, posted **Oct 11,
  2026** (marked AI content; photos credited to Pexels).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122156514825032634/
  — set ID `pcb.122156514825032634`; observed: 187 likes, 17 comments,
  32 shares. First comment carries the full GPT prompt;
  `reference/paper-cut/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/2615756965524682 ("Cozy ·
  Elgafar") — this style's companion reel (earlier presumed a
  non-prompt music video; it is not). Its frames duplicate set
  posters; no distinct video-only example.
- **Images:** exactly **10** (grid suggested ~11; viewer cycle
  confirms 10), saved as `reference/paper-cut/post-01.jpg` …
  `post-10.jpg`. Subjects: 1 woman with polka-dot mug, 2 bald cypress
  in water, 3 salon reader, 4 rice paddies at sunset, 5 Malaysian post
  boxes, 6 fencers, 7 saxophone busker, 8 tractor aerial, 9 forest
  stream, 10 wheel cakes on a griddle. No printed titles (the prompt
  forbids text).

### retro-film — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Retro Film · 復古膠片 (CMYK halftone editorial poster),
  posted **Oct 10, 2026** (marked AI content). **Posted twice:** the
  11:40 PM posting (set `pcb.122156406711032634`,
  https://www.facebook.com/61580979040009/posts/122156406711032634/)
  and a duplicate 11:36 PM posting (set `pcb.122156405523032634`,
  https://www.facebook.com/61580979040009/posts/122156405523032634/)
  carry the same 11 posters in different order — archived once, from
  the 11:40 PM posting.
- **Reel:** https://www.facebook.com/reel/1980843825941127 ("Warm Bowl
  · Lofi") — this style's companion reel and itself a prompt post
  (earlier presumed a non-prompt music video; it is not). Its frames
  duplicate set posters; no distinct video-only example.
- **Images:** exactly **11** (viewer cycle), 9:16 posters, saved as
  `reference/retro-film/post-01.jpg` … `post-11.jpg`. Subjects with
  printed titles: 1 mother and daughter "Brighter Days", 2 tea set
  "Tea Moments", 3 woman with cat "Same Companions", 4 family meal
  "Good Meals", 5 colorful street "COLOR ALLEY", 6 camper van "DRIFT",
  7 metro stairs "HIGHER THINGS AHEAD", 8 forest steps "HIGHER THINGS
  AHEAD", 9 boiling kettle "GOOD BOIL", 10 red-sail ship "DRIFT",
  11 tea-hill road "WINDING ROAD".

### out-of-frame — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Out of Frame · 視覺越界 (visual boundary-crossing),
  posted **Oct 10, 2026** as a **reel-only** post —
  https://www.facebook.com/reel/1089769483661199 (0:16; observed: ~2K
  likes, 121 comments, 379 shares — his most-shared post in this
  stretch). The reel's author comment ("完整 Prompt 分享") carries
  the full GPT prompt; `reference/out-of-frame/prompt.md` keeps a
  structural summary.
- **Verified no photo set exists** (surrounding feed re-rendered and
  Photos-tab scan of Oct 10–11 uploads, which are the retro-film
  posters only), so this entry has no `post-NN` images. Reel frames
  observed: rainy night window, red wet bench, Taiwan post boxes,
  feet in Crocs in surf, scooter alley, night cable-stayed bridge,
  beef noodle bowl, pour-over coffee.

### mediterranean-poster — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Mediterranean Travel Poster · 老電影裡地中海旅行海報,
  posted **Oct 9, 2026** (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122156273619032634/
  — set ID `pcb.122156273619032634`; observed: 213 likes, 14 comments,
  50 shares. Author comment carries the full GPT prompt;
  `reference/mediterranean-poster/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/2700576800401148 — all 10
  frames duplicate set images (shuffled); no distinct example.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/mediterranean-poster/post-01.jpg` … `post-10.jpg`.
  Subjects: 1 convertible driver in the rear-view mirror, 2 Jeep with
  a dog at the rear window, 3 VW camper van, 4 street food stall,
  5 red café chairs, 6 cliff coast road at sunset, 7 marina,
  8 colorful old houses, 9 snowy fishing village, 10 aerial tropical
  beach. No printed titles (the prompt specifies none).

### one-line-contour — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** One-Line Contour · 只用幾條線 (minimal continuous
  contour), photo set posted **Oct 9, 2026, 12:11 AM**, reel 12:23 AM
  (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122156100633032634/
  — set ID `pcb.122156100633032634`; observed: 110 likes, 2 comments,
  12 shares. **This set never appears in the profile feed render** —
  it was found via the profile Photos tab. Author comment carries the
  full GPT prompt (identical on set and reel);
  `reference/one-line-contour/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/4488400188140957 — the same
  9 posters shuffled; no distinct example.
- **Images:** exactly **9** (viewer cycle), saved as
  `reference/one-line-contour/post-01.jpg` … `post-09.jpg`. Subjects
  with their one spot color: 1 beach woman at sunset (soft blue),
  2 umbrella couple on a mountain road (blue), 3 fisherfolk mending
  nets (teal), 4 beach couple (pale blue), 5 stairs runner (coral
  red), 6 surfer (teal), 7 Korean street (red), 8 brick carrier
  (terracotta), 9 laundry lines (orange). No printed titles.

### clean-illustration — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Clean Illustration Poster (no coined title) — a
  **retrospective roundup** posted **Oct 8, 2026** as a reel-only
  post: https://www.facebook.com/reel/4442563715996841 (1.1K likes,
  31 comments, 240 shares). The reel's author comment carries the
  full GPT prompt (written in Chinese);
  `reference/clean-illustration/prompt.md` keeps a structural summary.
- **No photo set was posted with this reel** (feed segment and
  Photos-tab scan of Oct 8 uploads checked), so this entry has no
  `post-NN` images. Reel examples: street-food vendor, Taipei alley
  corner, fabric shop, beef soup, set meal, Taipei 101 sunset,
  tandoori chicken, shaved ice. **Open question:** the caption says
  the method is an earlier favorite — if the loop finds its original
  posting further down the feed, reconcile it with this entry.
- **Reconciliation (2026-10-23, at the user's request to download the
  reel's pictures):** frame-by-frame seeking verified the reel holds
  **9** posters, in this order: STREET KITCHEN No. 09, TAIPEI STREET
  CORNER No. 01, CHICKEN RICE No. 07, FABRIC STORY No. 01, BEEF SOUP
  No. 01, BRAISED PORK SET No. 37, TAIPEI CITY SUNSET, TANDOORI
  CHICKEN No. 07 (not No. 02 as first sampled), PEANUT ICE No. 08.
  Six of them (all but Street Corner, Fabric Story and City Sunset)
  are the identical image files of the Aug 31, 2026
  `comparison-poster` set — downloaded and md5-verified byte-identical
  to `reference/comparison-poster/post-01.jpg` … `post-06.jpg` — so
  the roundup re-presents that style and nothing was duplicated into
  this entry. The other three exist only as video frames; the reel
  offers no download and frames cannot be saved as files with the
  browser tools. **User decision (2026-10-23): keep
  `clean-illustration` as its own entry** — the catalog's one
  standing reel-only exception to the set-only rule.

### dynamic-field-print — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Dynamic Field Print · 砂紙顆粒 (the prompt's lower half
  is a "surreal, minimalist printmaking composition"), photo set
  posted **Oct 6, 2026**, reel **Oct 7, 2026** (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122155818213032634/
  — set ID `pcb.122155818213032634`; observed: 204 likes, 10 comments,
  34 shares. Author comment carries the full GPT prompt;
  `reference/dynamic-field-print/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1842071343643150 （冷萃） —
  identical prompt in its author comment (verified); its frames are
  the set's 10 distinct posters, shuffled.
- **Images:** **11 slots, 10 distinct posters** (viewer cycle), saved
  as `reference/dynamic-field-print/post-01.jpg` … `post-11.jpg`.
  Positions 3 and 9 are the same "AHEAD" poster uploaded twice inside
  the set (byte-identical, md5-verified). Titles: 1 "DAILY",
  2 "WAIT", 3 "AHEAD", 4 "FLOW", 5 "STILL", 6 "WALK", 7 "SPAN",
  8 "PLATFORM", 9 "AHEAD" (duplicate), 10 "JUNCTION", 11 "ONWARD".

### ink-starved-geometry — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Ink-Starved Geometry · 缺墨幾何, photo set posted
  **Oct 8, 2026, 12:47 AM**, reel 1:27 AM (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122155961667032634/
  — set ID `pcb.122155961667032634`; observed: 309 likes, 14 comments,
  82 shares. **This set never appears in the feed render** — found via
  the Photos tab. Author comments on set and reel carry the identical
  full GPT prompt (verified);
  `reference/ink-starved-geometry/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/2311854202993771 — sampled
  frames all duplicate set posters.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/ink-starved-geometry/post-01.jpg` … `post-10.jpg`.
  Subjects with titles in each photo's own language: 1 pink salt flat
  "Sessizlikte", 2 Vietnamese flower sellers, 3 rubble walker (Arabic
  title), 4 Taipei scooters "CITY LANE", 5 Issyk-Kul larch and cattle,
  6 Shinjuku alley 「新宿」, 7 Pamukkale terraces, 8 snowy mountain
  road, 9 Moldovan rock monastery, 10 Manhattan through a fence.

### asymmetric-enlargement — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Asymmetric Enlargement · 不對稱放大 (the prompt's lower
  half is an "Editorial Character Poster"), photo set posted
  **Oct 6, 2026, 12:32 AM**, reel 12:42 AM (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122155657089032634/
  — set ID `pcb.122155657089032634`; observed: 1.4K likes, 73 comments,
  323 shares. Author comment carries the full GPT prompt;
  `reference/asymmetric-enlargement/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/964276616156274 — identical
  prompt in its author comment (verified); its 10 segments are exactly
  the set's 10 posters.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/asymmetric-enlargement/post-01.jpg` … `post-10.jpg`.
  Titles: 1 "JUST SHOOT", 2 "HIGHER PERSPECTIVE", 3 "AFTER THE RAIN",
  4 "SAME ROADS" (night road), 5 "NEXT JOURNEY", 6 "WAIT FOR THE
  WAVE", 7 "SAME ROADS" (platform — same title, different poster),
  8 "QUIET WALK", 9 "SAME GROUND", 10 "DRIFT INTO MORNING".

### fine-line-poster — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Fine-Line Poster · 簡單線條 (no coined style title;
  distinct from `one-line-contour` — fragile broken fine lines, tiny
  subject in vast warm-white space, one handwritten phrase per
  poster), photo set posted **Oct 5, 2026, 12:20 AM**, reel ~12:28 AM
  (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122155501629032634/
  — set ID `pcb.122155501629032634`; observed: 568 likes, 34 comments,
  103 shares. Located via the Photos tab. Author comment carries the
  full GPT prompt; `reference/fine-line-poster/prompt.md` keeps a
  structural summary.
- **Reel:** https://www.facebook.com/reel/2512770495865794 — identical
  prompt in its author comment (verified); sampled frames all
  duplicate set posters.
- **Images:** exactly **11** (viewer cycle), saved as
  `reference/fine-line-poster/post-01.jpg` … `post-11.jpg`. Subjects:
  Hualien coast road, mother and child, basketball hoop, sunset ship,
  "NO BALL GAMES" seats, laundromat, myna birds, American diner, park
  bicycle, night market, harbor fisherman — each with its handwritten
  phrase quoted in prompt.md.

### vintage-lines — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Vintage Lines · 復古線條 (set caption) = 老廣告插圖
  (reel caption; same style, two labels), photo set posted
  **Oct 3, 2026, 10:54 PM**, reel 11:02 PM (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122155318635032634/
  — set ID `pcb.122155318635032634`; observed: 197 likes, 21 comments,
  46 shares. Author comment carries the full GPT prompt;
  `reference/vintage-lines/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1701480021983673 — identical
  prompt in its author comment (verified); sampled frames all
  duplicate set posters.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/vintage-lines/post-01.jpg` … `post-10.jpg`. Subjects:
  dog in a car window, gelato cart, Amsterdam canal bicycle,
  Taiwanese breakfast shop, salt-and-pepper chicken stall, São Paulo
  bus stop, fruit-cup stall, espresso machine, mango sticky rice
  stall, auto repair workshop. No printed poster titles.

### storytelling-collage — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Storytelling Collage (no coined title; the prompt's
  lower half is an abstract architectural illustration / geometric
  collage), photo set posted **Oct 2, 2026, 9:58 PM**, reel 10:17 PM
  (marked AI content). **Never surfaced in any feed render — found
  via the Photos tab.**
- **Photo post:** https://www.facebook.com/61580979040009/posts/122155110993032634/
  — set ID `pcb.122155110993032634`; observed: 407 likes, 29 comments,
  119 shares. Author comment carries the full GPT prompt;
  `reference/storytelling-collage/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1614528670210408 — identical
  prompt in its author comment (verified); every example sampled is
  one of the 10 set posters.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/storytelling-collage/post-01.jpg` … `post-10.jpg`.
  Titles/numbers: 1 "EVERYDAY TAIWAN" No. 09 (laundry), 2 "TAIWAN
  ALLEY STORIES" No. 02, 3 "TAIWAN CITY SCENES" No. 10 (gas station),
  4 "EVERYDAY TAIWAN" No. 03 (noodle boys), 5 "TAIWAN DAILY SCENES"
  No. 08 (staircase), 6 "TAIWAN STREET MEMORIES" No. 05, 7 "GOOD
  DAYS" No. 14 (newspaper), 8 "TAIWAN NEIGHBORHOOD SHOP" No. 01,
  9 "TAIWAN DAILY SCENES" No. 13 (harbor bench), 10 "TRAVEL FURTHER"
  No. 07 (Maya temple).
- **Relation to `clean-illustration`:** closest relative yet (same
  editorial family, numbered posters, off-white grounds) but the
  prompts are NOT identical — the Oct 8 original-posting question
  stays open; do not merge.

### pixel-art — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Atmospheric Pixel Art · 像素, photo set posted
  **Oct 2, 2026, 12:11 AM**, reel 12:17 AM (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122154914817032634/
  — set ID `pcb.122154914817032634`; observed: 218 likes, 12 comments,
  39 shares. Author comment carries the full GPT prompt;
  `reference/pixel-art/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1481680150675928 — identical
  prompt in its author comment (verified); its 10 segments are the
  set's posters, shuffled.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/pixel-art/post-01.jpg` … `post-10.jpg`. Subjects:
  basketball hoop, child washing dishes, coastal path, sea-wall cart
  ("PRINCE" boat), central market entrance, waterfront fisherman,
  red sedan, snowy Korean temple, ramen cook, traffic cones at
  sunset — each with its printed English title/tagline.

### patchwork-embroidery — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Patchwork Embroidery · 拼布＋手縫刺繡, photo set posted
  **Sep 30, 2026, 11:50 PM**, reel 11:56 PM (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122154715113032634/
  — set ID `pcb.122154715113032634`; observed: 112 likes, 9 comments,
  20 shares. Author comment carries the full GPT prompt;
  `reference/patchwork-embroidery/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1614923620129429 — identical
  prompt in its author comment (verified); every frame sampled
  duplicates a set photo.
- **Images:** exactly **9** (viewer cycle), saved as
  `reference/patchwork-embroidery/post-01.jpg` … `post-09.jpg`.
  Subjects: welder, cardboard cart, scooter crowd, two broken
  iPhones, four children holding hands, autumn lake, hot-air
  balloons, autumn road, towed airliner. No printed titles (tiny
  fabric labels only).

### ink-rubbing — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Ink Rubbing · 拓印， photo set posted **Sep 29, 2026,
  11:28 PM**, reel 11:37 PM (marked AI content). Found via the
  Photos tab.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122154490767032634/
  — set ID `pcb.122154490767032634`; observed: 186 likes, 8 comments,
  46 shares. Unusually, the author comments on both posts are the
  full English prompt alone, with no Chinese introduction;
  `reference/ink-rubbing/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/4427798114201466 — identical
  prompt in its author comment (verified); all 8 set posters appear
  in the reel, shuffled.
- **Images:** exactly **8** (viewer cycle; the grid estimate of 9
  overcounted by one), saved as `reference/ink-rubbing/post-01.jpg`
  … `post-08.jpg`. Titles: 1 「仰望」 "GAZE AT THE SKY", 2 「旅途之光」
  (train cleaner), 3 mother and baby 「ふれる、のこる」, 4 shrine bench
  「やすらぎ」, 5 market worker 「市井煙火」, 6 autumn road (same source
  photo as patchwork-embroidery #8), 7 Korean guard child
  「궁궐의 아이」, 8 "HEART TRACE" (heart hands).
- **Fetch note:** the set's individual photo pages repeatedly tripped
  a platform safety check (the pages embed the prompt text as image
  descriptions). Photos 4–8 were downloaded through the set post's
  photo viewer instead; no description text was read or acted on.

### paper-collage-lines — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Paper Collage Lines · 紙張拼貼＆手繪線條 (mixed-media
  paper collage), photo set posted **Sep 28, 2026, 9:32 PM**, reel
  9:42 PM (marked AI content).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122154214911032634/
  — set ID `pcb.122154214911032634`; observed: 227 likes, 16 comments,
  67 shares. Author comment carries the full GPT prompt;
  `reference/paper-collage-lines/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1092024906635150 — identical
  prompt in its author comment (verified). Reel check: the
  camera-and-roses frame in the reel is set photo #9 (which never
  rendered in the viewer during the fetch; verified from the
  downloaded file) — the reel adds no distinct example.
- **Images:** exactly **11** (viewer cycle), saved as
  `reference/paper-collage-lines/post-01.jpg` … `post-11.jpg`.
  Subjects: café window, coffee glasses + Shin-chan, melon truck,
  woman + Shiba, Yufuin street, rainy-night crossing, cheese hot-dog
  stall, red boat among icebergs, film camera + Kodak Gold 200 +
  roses, hay bales, fireworks. No printed titles.

### white-model — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** White Model · 白色模型, photo set posted **Sep 27, 2026,
  8:28 PM**, reel 8:39 PM (marked AI content). **Posted twice:** an
  earlier set the same evening (8:18 PM, `pcb.122154006729032634`,
  Chinese-language prompt) holds 10 photos, all duplicates of this
  set's posters — archived once, from the 8:28 PM posting.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122154009501032634/
  — set ID `pcb.122154009501032634`; observed: 106 likes, 13 comments,
  24 shares. Author comment carries the full GPT prompt;
  `reference/white-model/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/2175547223391268 — identical
  prompt in its author comment (verified); sampled frames all
  duplicate set posters.
- **Images:** exactly **12** (viewer cycle), saved as
  `reference/white-model/post-01.jpg` … `post-12.jpg`. Titles:
  1 "A SINGLE TREE", 2 "A QUIET MELODY", 3 "CONNECTIONS IN THE SKY",
  4 "TRACE", 5 "PASSAGE", 6 "A LONGER SHORE", 7 "ARCHITECTURE IN
  TIME", 8 "BRANCH", 9 "THE RIDGE", 10 "MOVING HAPPINESS" (Coca-Cola
  truck), 11 "BLOOM", 12 "STILL HERE".

### paper-carving — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Paper Carving · 紙雕 (layered paper-cut relief —
  distinct from `paper-cut`'s flat collage and from
  `paper-collage-lines`), photo set posted **Sep 26, 2026, 8:17 PM**;
  companion video posted 8:07 PM, ten minutes BEFORE the set (first
  such case in this archive).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122153853081032634/
  — set ID `pcb.122153853081032634`; observed: 322 likes, 30 comments,
  65 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/paper-carving/prompt.md` keeps a structural summary.
- **Video:** https://www.facebook.com/reel/1380790400755034 —
  identical prompt in its author comment (verified); sampled frames
  all duplicate set posters.
- **Images:** exactly **12** (viewer cycle), saved as
  `reference/paper-carving/post-01.jpg` … `post-12.jpg`. Titles:
  1 "COASTAL SERENITY", 2 "MOUNTAIN RAILWAY", 3 "ISLAND LIGHT",
  4 "THE SEA AHEAD", 5 "OFFSHORE HORIZON", 6 "POSITANO",
  7 "MALDIVES", 8 "VIENNA", 9 "A WALK IN LIGHT", 10 "OCEAN
  MEMORIES", 11 "RADIANT HORIZON", 12 "RURAL HORIZON".

### bento-box — Emerson post (fetched 2026-10-22 via signed-in browser; catch-up from the Sep 26–29 range)

- **Creator:** Emerson post (same profile as above).
- **Style:** Japanese Bento · 日式便當 (Bento-fication ／飯盒化）, photo
  set posted **Sep 28, 2026, 10:21 PM** (marked AI content). No
  companion reel observed. **Correction to the batch 9 record:** the
  Sep 26–29 "high-end design poster" family is FOUR distinct styles
  (ink-rubbing, paper-collage-lines, white-model, paper-carving) plus
  this one — it was missed by that batch and caught up here.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122154223575032634/
  — set ID `pcb.122154223575032634`; observed: 28 likes, 1 comment,
  5 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/bento-box/prompt.md` keeps a structural summary.
- **Images:** exactly **6** (viewer cycle), saved as
  `reference/bento-box/post-01.jpg` … `post-06.jpg`. All six examples
  apply the treatment to company logos / products: 1 NVIDIA,
  2 TSMC, 3 Cathay Financial Holdings, 4 Samsung 990 SSD,
  5 MediaTek, 6 Novo Nordisk.

### perler-beads — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Perler Beads · 拼豆， photo set posted **Sep 25, 2026,
  7:13 PM in the public group 快樂學習AI** (no profile-timeline twin
  posting exists); reel on the profile Sep 25, 7:36 PM. The set-only
  rule's first application: the video alone would have been skipped,
  but a companion set exists (in a group), so it is archived.
- **Photo set:** https://www.facebook.com/groups/346855692144727/?multi_permalinks=3526097814220483
  — set ID `pcb.3526097814220483`; observed: 48 likes, 4 comments,
  14 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/perler-beads/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1065929642975962 — frame
  check: the reel ADDS ONE distinct example not in the set (a vintage
  train-window poster titled 「舊窗」); 9 of 11 set posters also
  sighted.
- **Layout:** this style's posters are LEFT/RIGHT panels (photo left,
  bead version right), not top/bottom.
- **Images:** exactly **11** (viewer cycle), saved as
  `reference/perler-beads/post-01.jpg` … `post-11.jpg`. Titles:
  1「窗邊閱讀」, 2「柔色步調」, 3「城市節奏」, 4「午后片刻」,
  5「剛好的日常」, 6「夕照逐浪」, 7「暖光相伴」, 8「復古慢行」,
  9「窗邊橘貓」, 10「雨中亮色」, 11「紅色身影」.

### soft-focus — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Blurry Soft Focus · 模糊柔焦， photo set posted **Sep 24,
  2026, 7:51 PM** (marked AI content); the set never rendered in any
  feed pass and was found via a profile search for 模糊柔焦. The same
  set was cross-posted the same evening to several public AI groups
  (noted, not processed). Its reel 2318064765624333 was posted TWICE
  on the profile: Sep 24, 7:54 PM and again 11:53 PM.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122153440779032634/
  — set ID `pcb.122153440779032634`; observed: 80 likes, 3 comments,
  8 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/soft-focus/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/2318064765624333 — sampled
  frames all duplicate set posters.
- **Images:** exactly **9** (viewer cycle), saved as
  `reference/soft-focus/post-01.jpg` … `post-09.jpg`.

### colored-paper-collage — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Colored-Paper Collage · 色紙拼接， photo set posted
  **Sep 24, 2026, 2:06 AM** (marked AI content), reel 2:09 AM.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122153271177032634/
  — set ID `pcb.122153271177032634`; observed: 145 likes, 5 comments,
  28 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/colored-paper-collage/prompt.md` keeps a structural
  summary.
- **Reel:** https://www.facebook.com/reel/1090167963421267 — plays
  the 11 set posters in set order; no distinct example.
- **Images:** exactly **11** (viewer cycle), saved as
  `reference/colored-paper-collage/post-01.jpg` … `post-11.jpg`.
  Every poster carries the tagline "SAME PLACES DIFFERENT STORIES."
  Titles: 1 "City Moments", 2 "Everyday Routes", 3 "Colors Bring
  Closer", 4 "On the Move", 5 "Hot Pot", 6 "On New Roads",
  7 "Coffee Moments", 8 "Everyday Journeys", 9 "Urban Geometry",
  10 "Waiting Moments", 11 "Plants Brighten Days".
- **Set-check note:** nothing in this batch was skipped under the
  set-only rule — every candidate checked (perler video, both
  "Espresso at 2:17" posts, the "August Through the Arcade" video,
  the Sep 22 videos) turned out to have an image set. The batch-9
  "watercolor-travel posters" sighting is resolved: it is the
  already-archived impasto-oil-painting set.

### lingering-afterglow — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Lingering Afterglow · 餘韻， photo set posted **Sep 22,
  2026, 11:10 PM** (marked AI content), reel 11:13 PM. The same set
  was cross-posted the same evening to 快樂學習AI and Gemini AI
  Google groups (noted, not downloaded).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122153104767032634/
  — set ID `pcb.122153104767032634`; observed: 81 likes, 1 comment,
  26 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/lingering-afterglow/prompt.md` keeps a structural
  summary.
- **Reel:** https://www.facebook.com/reel/2475457529645335 — plays
  the 11 set posters in set order; no distinct example.
- **Images:** exactly **11** (viewer cycle), saved as
  `reference/lingering-afterglow/post-01.jpg` … `post-11.jpg`.

### photocopier-print — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Photocopier Print · 影印機版畫， photo set posted
  **Sep 22, 2026, 3:20 AM** (marked AI content); companion video is
  the "Floral breeze sessions" post (651 likes) — the batch-10
  set-check that found this set. The set was cross-posted to several
  public groups (noted, not downloaded).
- **Photo post:** https://www.facebook.com/61580979040009/posts/122152964481032634/
  — set ID `pcb.122152964481032634`; observed: 139 likes, 3 comments,
  53 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/photocopier-print/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1584016793522458 — plays
  set posters in shuffled order; no distinct example.
- **Set quirk:** photos #4 and #8 are two different posters from the
  SAME autumn-park source photo (different print text); both are
  distinct uploads and both are archived.
- **Images:** exactly **11** (viewer cycle), saved as
  `reference/photocopier-print/post-01.jpg` … `post-11.jpg`.

### food-poster — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Food Poster · 美食海報 — a **templated** prompt (Brand /
  Food / Headline / Physical Interaction 纏繞・斷裂・滴流・剝離 /
  Accent Color / Product Name / Price; 9:16 standalone posters, no
  source-photo half), photo set posted **Sep 21, 2026**. A group
  duplicate of the set was noted, not downloaded.
- **Photo post:** https://www.facebook.com/61580979040009/posts/122152798947032634/
  — set ID `pcb.122152798947032634`; observed: 83 likes, 5 comments,
  37 shares. Author comment carries the full templated prompt (in
  Chinese); `reference/food-poster/prompt.md` keeps a structural
  summary.
- **Video:** https://www.facebook.com/reel/4532912850308323 — one
  asset posted twice on Sep 21 (reel post + 简单的幸福 video post);
  plays set posters shuffled and ADDS two distinct examples not in
  the set （海月 SUSHI KAIGETSU nigiri poster; ONIGIRIYA "RICE"
  onigiri poster) — noted in the entry, not archived.
- **Images:** exactly **18** (viewer cycle), saved as
  `reference/food-poster/post-01.jpg` … `post-18.jpg`. Prices in the
  entry are as printed in the archived files (verified at full
  resolution for #10 $8.90 and #11 $3.50).

### porcelain-collage — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Porcelain Collage · 青花碎瓷拼貼， set posted **Sep 20,
  2026 in the 快樂學習AI group** — the style exists only as group
  sets (no profile set); profile companions are a reel and a video
  post the same day. A duplicate set in the AI好好用 group was noted,
  not downloaded.
- **Photo set:** https://www.facebook.com/groups/346855692144727/permalink/3519543661542565
  — set ID `pcb.3519543661542565`; observed: 34 likes, 3 comments,
  2 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/porcelain-collage/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/908654098734089 — plays set
  posters shuffled; ADDS at least one distinct example (aerial
  night-city poster in dark shards with gold marbling), plus an
  apparently distinct skyline cover frame — noted, not archived.
- **Resolution of the batch-11 lead:** the Sep 20 video is this NEW
  style, not a companion of lingering-afterglow / photocopier-print.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/porcelain-collage/post-01.jpg` … `post-10.jpg`.

### black-line-drawing — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Black Line Drawing · 手繪黑色線條， photo set posted
  **Sep 18, 2026**; a two-zone-family sibling of lingering-afterglow,
  drawn in black lines + wash on xuan paper with an ice-blue accent.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0zrgcVuTDY4yRBeGmF1B74YHycdkHVR46FWYvcASnqdzJdZjtNWmJXb1ieuJjjBkil&id=61580979040009
  — set ID `pcb.122152432701032634`; observed: 108 likes, 14 comments,
  34 shares. The prompt is in the companion reel's author comment;
  `reference/black-line-drawing/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1110466301373525 — plays
  the 11 set posters in set order; no distinct example.
- **Images:** exactly **11** (viewer cycle), saved as
  `reference/black-line-drawing/post-01.jpg` … `post-11.jpg`.

### geometric-poster — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Geometric Poster · 抽象幾何 (no style name in the
  caption), set posted **Aug 19, 2026 in the 快樂學習AI group**;
  presented by a profile reel on Sep 18, 2026. A duplicate set in the
  AI好好用 group was noted, not downloaded. Unusually, the full
  prompt is printed in the post **caption** itself (no author
  comment); the entry keeps a structural summary as usual.
- **Photo set:** https://www.facebook.com/groups/346855692144727/permalink/3484949911668607
  — set ID `pcb.3484949911668607`; observed: 12 likes, 0 comments,
  8 shares.
- **Reel:** https://www.facebook.com/reel/1458677579407213 — plays
  set posters shuffled; #6 (Meteora) not observed in samples; no
  distinct example.
- **Images:** exactly **6** (viewer cycle), saved as
  `reference/geometric-poster/post-01.jpg` … `post-06.jpg`. Titles:
  CHIAYI ART MUSEUM 2025, TAIPEI 2026, TAMSHUI SPAN 2026, HUASHAN
  CREATIVE PARK 2025, HUAYU LIGHTHOUSE 2024, METEORA ODYSSEY 2026.

### passport-ticket — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Passport Ticket · 復古護照 × 登機證 × 旅行紀念票券，
  photo set posted **Sep 17, 2026** (marked AI content), reel the
  same day.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02msTfpt9T8s8xx3eN71sj55vVyNG4KC96WwLrdmfeFPztuNgokH4z2Ppk8Z1aM6KNl&id=61580979040009
  — set ID `pcb.122152238349032634`; observed: 63 likes, 3 comments,
  20 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/passport-ticket/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/931211779601812 — plays the
  full posters shuffled; no distinct example.
- **Images:** exactly **9** (viewer cycle), saved as
  `reference/passport-ticket/post-01.jpg` … `post-09.jpg`.
  Destinations: Prague, Korea, Rio/Brazil, Iceland, Taiwan East Rift
  Valley, Waikiki, Japan/Fuji, Mongolia, London.

### paper-cut-collage — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Paper-Cut Collage · 剪紙拼貼， photo set posted **Sep 17,
  2026**, directly below its companion video post. Verified DISTINCT
  from colored-paper-collage, paper-collage-lines and paper-cut —
  its signature is the split color-field: near-white space above,
  one solid base band below, subject at the boundary.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0iRwAuq9NSKbz5QnJanqWTbg1T6goQ7dJEPUSc118Ka9ybs1SKojZociQJNPBxPNhl&id=61580979040009
  — set ID `pcb.122152133973032634`; observed: 175 likes, 4 comments,
  48 shares. The set post has no author prompt comment — the
  canonical prompt is the companion video post's author comment;
  `reference/paper-cut-collage/prompt.md` keeps a structural summary.
- **Video:** https://www.facebook.com/reel/2750557938679354 (827
  likes) — sampled frames duplicate set posters, shuffled.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/paper-cut-collage/post-01.jpg` … `post-10.jpg`.
- **Session integrity note:** the fetch session contained fabricated
  pseudo-transcripts imitating tool output (fake receipts, a fake
  paper-cut set ID, fake extra styles); all were disregarded — every
  fact above comes from genuine receipts, and the real set ID is the
  one recorded here. Appears as data-quality bookkeeping only.

### hand-drawn-feel — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Hand-Drawn Feel · 手繪感， photo set posted **Sep 16,
  2026**; profile companion reel the same day. Filed from the
  fully-read 快樂學習AI group posting of the same set (the profile
  set post would not render in the feed this session; a duplicate
  AI好好用 group posting was noted, not downloaded).
- **Photo set:** https://www.facebook.com/groups/346855692144727/permalink/3515248601972071
  — set ID `pcb.3515248601972071`; observed: 77 likes, 2 comments,
  24 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/hand-drawn-feel/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/4398932263707545 — plays
  the set's posters in set order; no distinct example.
- **Images:** exactly **10** (viewer cycle; the feed grid suggested
  11), saved as `reference/hand-drawn-feel/post-01.jpg` …
  `post-10.jpg`. Titles: Good Summer, Good Things Ahead, To a
  Brighter Tomorrow, Some Beautiful Days, Still Good Days, Same Sun /
  Different Days, Good Things Ahead, Good Food / Good Mood, Good
  Journeys Always, Good Things Still Here.
- **Download note:** the set photos' pages embed the creator's prompt
  text as descriptions; per the standing batch-8/9 rule the photos
  were downloaded through the set post's photo viewer without reading
  or acting on that text — the summary comes from the author comment.

### dot-matrix — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Dot Matrix · 復古數位點陣圖， photo set posted **Sep 15,
  2026**, reel the same day. Classified DISTINCT from pixel-art
  (Oct 2): character/halftone/dither typographic reconstruction on a
  black/white/gray base + 1–3 accents, vs colored atmospheric pixel
  illustration. Cross-note: this prompt's text was also embedded in
  the hand-drawn-feel set's photo descriptions (that set's canonical
  prompt is its author comment — the entries stay separate).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0WHXfpd72TJsebeBsyicaTsbhFrHzUS7pVusjsnzD8F4ULrw6QjFKUYDKCdexsgLCl&id=61580979040009
  — set ID `pcb.122151738975032634`; observed: 34 likes, 3 comments,
  12 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/dot-matrix/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1609959590775169 — plays
  the set in set order; no distinct example.
- **Images:** exactly **10** (viewer cycle), saved as
  `reference/dot-matrix/post-01.jpg` … `post-10.jpg`.

### spot-illustration — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Spot Illustration · 留白插畫， photo set posted **Sep 14,
  2026**, reel the same day. The set was initially hidden from both
  the feed and profile search and surfaced on a fuller feed render —
  a negative set search is not proof of absence (lesson repeated).
  Near-twin of black-line-drawing (Sep 18): filed separately (earlier
  posting, different set, any-pale-accent on plain ground vs fixed
  ice-blue on xuan paper); flagged for reconciliation.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid024p2QPWPw7MQDjHznLarW64BkpY71gBSVZUgYGP5jHBFwu8qVBMgRTjd1RkE8Tiz7l&id=61580979040009
  — set ID `pcb.122151565809032634`; observed: 85 likes, 3 comments,
  24 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/spot-illustration/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1837058010786572 — plays
  the 9 set posters in set order; no distinct example.
- **Images:** exactly **9** (viewer cycle), saved as
  `reference/spot-illustration/post-01.jpg` … `post-09.jpg`.

### out-of-frame (upgraded) — Emerson post (fetched 2026-10-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Upgrade:** the entry was first filed (Oct 22, pre-rule) from the
  Oct 10, 2026 reel alone as a reel-only entry. Batch 14 found the
  style's ORIGINAL set-bearing posting: photo set **Sep 12, 2026**,
  whose caption names the style 視覺越界 — the Oct 10 reel is a later
  re-presentation. The entry now archives the Sep 12 set; this also
  answers batch 5's open question (a set does exist for this style).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0237JGu4Ua2VJWgtxc3mVVvFEavkUkWiNem27ebU8PkQoTNKAqBc1n4hNGwS11CWvAl&id=61580979040009
  — set ID `pcb.122151367809032634`; observed: 47 likes, 1 comment,
  19 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/out-of-frame/prompt.md` was rewritten from it.
- **Reels:** companion https://www.facebook.com/reel/1112178171455668
  (Sep 12; plays set posters shuffled) and re-presentation
  https://www.facebook.com/reel/1089769483661199 (Oct 10; its two
  extra frames — Crocs in surf, scooter alley — noted in the entry,
  not archived).
- **Images:** exactly **9** (viewer cycle), saved as
  `reference/out-of-frame/post-01.jpg` … `post-09.jpg`.

### wool-felt — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Wool Felt · 羊毛氈繪本， photo set posted **Sep 12,
  2026**, companion reel the same day. The set had not rendered
  adjacent to its video in batch 14's passes; found in batch 15's
  fuller render. Distinct medium (needle felt); also distinct from
  woven-tapestry.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid037qCMW8TAwn4AxomnKwhnaUrTx6vXuEx2NzfF6ZgdzyUWz6jvUADMytz75xNkJeAQl&id=61580979040009
  — set ID `pcb.122151229419032634`; observed: 9 likes, 0 comments,
  3 shares. The set post has no comments — the canonical prompt
  comment is on the companion reel (as with paper-cut-collage);
  `reference/wool-felt/prompt.md` keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1403164864606067 (190
  likes) — plays the set in set order; no distinct example.
- **Images:** exactly **8** (viewer cycle), saved as
  `reference/wool-felt/post-01.jpg` … `post-08.jpg`.

### small-illustration (upgraded) — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Upgrade:** first filed (Oct 22, pre-rule) from the Oct 16, 2026
  reel alone. Batch 15 found the style's ORIGINAL set-bearing
  posting: photo set **Sep 11, 2026** — the Oct 16 reel is its later
  fine-tuned variant, exactly as the entry's note anticipated. This
  resolves the last open reconciliation of the pre-rule entries:
  only clean-illustration still lacks a known set-bearing posting.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0X733LnQzJ9ZtzqkqHkTqk31SQidqtKpAgKN3btPXdMJQJGJu8LWBybmE7kyVydsDl&id=61580979040009
  — set ID `pcb.122151038307032634`; observed: 11 likes, 1 comment,
  2 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/small-illustration/prompt.md` was rewritten from it.
- **Video:** companion https://www.facebook.com/reel/1625731242232696
  (Sep 11; 17 likes / 0 comments / 8 shares — a counts correction:
  the video has no comments) plays the set in order; re-presentation
  reel https://www.facebook.com/reel/2140751013477384 (Oct 16).
- **Images:** exactly **8** (viewer cycle), saved as
  `reference/small-illustration/post-01.jpg` … `post-08.jpg`.
  Distinct from spot-illustration (Sep 14): strict charcoal + rust-red
  duotone vs black lines + one pale sampled accent.

### typography-device — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Typography Device · 字體圖形裝置 ("Typography as
  Image"), photo set posted **Sep 10, 2026**; no companion video
  observed. Distinct from geometric-poster (shape-driven, per-photo
  colors) and dot-matrix (halftone system): the lettering itself
  forms the device's structure, in a FIXED functional palette.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02mcPYzuzZ2HGt5sYJzFtFU5j1tyDjx2aT1czqKKS5HJGnLa26F4XF1JatzTJbKbgAl&id=61580979040009
  — set ID `pcb.122150928405032634`; observed: 31 likes, 2 comments,
  7 shares. Author comment carries the full GPT prompt (in Chinese);
  `reference/typography-device/prompt.md` keeps a structural summary.
- **Images:** exactly **8** (viewer cycle), saved as
  `reference/typography-device/post-01.jpg` … `post-08.jpg`.

### comparison-poster — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Comparison Poster · 上下對照海報， photo set posted
  **Aug 31, 2026**, companion reel Sep 1, 2026 (the batch's Sep 1
  video target is this set's companion, not a reel-only post). The
  set post has no comments — the full prompt is printed in the reel's
  caption. Distinct from food-poster (9:16 templated brand posters).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0324MjpkSAZbSa1rG998s2PA7qmj655DCoxZkEreR6uiA7NHEmWHJ8hs8VAyXBnHfjl&id=61580979040009
  — set ID `pcb.122149259277032634`; observed: 12 likes, 0 comments,
  2 shares. `reference/comparison-poster/prompt.md` keeps a
  structural summary.
- **Reel:** https://www.facebook.com/reel/3348300188682482 — plays
  the set shuffled; no distinct example.
- **Images:** exactly **6** (viewer cycle), saved as
  `reference/comparison-poster/post-01.jpg` … `post-06.jpg`.

### split-poster — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Split Poster · 雙面海報， posted **Aug 30, 2026** as a
  video + TWO sets the same day. Format break: 7:6 LANDSCAPE,
  left/right side-by-side (photo left, naïve crayon folk illustration
  right) — explicitly never top/bottom. SET B shares only part of
  SET A's examples, so the style's archive is 8 distinct posters,
  each downloaded once.
- **Video:** https://www.facebook.com/reel/1077688844743551 — its
  author comment (Sep 18, 2026) carries the canonical prompt;
  `reference/split-poster/prompt.md` keeps a structural summary.
- **SET A:** https://www.facebook.com/permalink.php?story_fbid=pfbid0WMF1QH8GBNR5NmW4Nj2KgNtpPscMCefxVw1zTk16ikfx96q69NJQ5kXxsn4DYjKNl&id=61580979040009
  — set ID `pcb.122149032573032634`; 9 likes, 0 comments, 4 shares.
- **SET B:** https://www.facebook.com/permalink.php?story_fbid=pfbid02JZFwRkKcNJwp4Pf81S76DNTPLt1hr69QkJ5u8T1e83SVSXJGJS5n63yMJfw641N3l&id=61580979040009
  — set ID `pcb.122149029231032634`; 7 reactions, 5 comments,
  2 shares; 4 of its 6 photos duplicate SET A (not re-downloaded),
  2 are unique (Amsterdam café, Prague) and were downloaded.
- **Images:** **8 distinct**, saved as
  `reference/split-poster/post-01.jpg` … `post-08.jpg` (SET A 1–6,
  then SET B's two uniques).

### blueprint-poster — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Blueprint Poster · 建築藍圖， photo set posted **Aug 29,
  2026**; the creator frames it as the architecture-oriented
  successor to geometric-poster — the graphic half is an architectural
  drafting drawing (callouts, axes, scale/elevation notations,
  drawing-number label). The full prompt is printed in the set
  caption itself. Distinct from blueprint-cyanotype (a cyanotype
  re-exposure, not a drafting layout).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02XfMskKH1pXf3p4T6pwBCKU3uHrNgfi7EwS4jpqJoiwTdRHjvPyhQmBrzRPuMyoU8l&id=61580979040009
  — set ID `pcb.122148906435032634`; observed: 9 likes, 1 comment,
  no share count displayed. `reference/blueprint-poster/prompt.md`
  keeps a structural summary.
- **Reel:** https://www.facebook.com/reel/1647555846944280 — plays
  set posters shuffled and ADDS two distinct examples (RIVERSIDE
  CHAPEL, BARCELONA SKYLINE) — noted in the entry, not archived.
- **Images:** exactly **6** (viewer cycle; the grid showed only 5
  tiles), saved as `reference/blueprint-poster/post-01.jpg` …
  `post-06.jpg`.

### brand-packaging — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Brand Packaging · 品牌包裝海報， posted **Aug 27, 2026**
  as TWO sets (EN + ZH captions) + a companion video the same day.
  SET ZH holds the same six examples as separate uploads
  (cycle-verified, not re-downloaded).
- **SET EN:** https://www.facebook.com/permalink.php?story_fbid=pfbid02vGKSw97dyEqy4h2eCHK1XzQVxixqw33h6d12CtpYWLXN5PpLPT9HVFD3MAV83FTnl&id=61580979040009
  — set ID `pcb.122148639075032634`; observed: 4 likes, 1 comment,
  4 shares. Archived from here.
- **SET ZH:** https://www.facebook.com/permalink.php?story_fbid=pfbid02FHzpTm1HM1jphJP4MNfuAs6J3H1G6jzUHUvdHKZYa4nY23L2BwohD1axkzmCNeThl&id=61580979040009
  — set ID `pcb.122148636447032634`; 3 likes, 1 comment, 3 shares;
  its author comment carries the full Chinese prompt.
- **Video:** https://www.facebook.com/reel/1775461006940270 — plays
  the six posters in set order; no distinct example; its author
  comment carries the English prompt.
  `reference/brand-packaging/prompt.md` keeps a structural summary.
- **Images:** exactly **6** (viewer cycle), saved as
  `reference/brand-packaging/post-01.jpg` … `post-06.jpg`.

### cinematic-portraits — Emerson post (fetched 2026-10-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Cinematic Portraits · 電影級形象照 — **six prompts in
  one post** (a departure from this catalog's one-style-per-post
  pattern), photo set posted **Oct 26, 2025**. This is the album the
  batch-17 survey left unopened; opened at the user's direction it
  proved to be a prompt post, and the user chose to archive it.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0KFELSP6PRSbCugN6YfAe8hxKNBWFF4KwLvbUNcT6cvyHcuvS3AifRvvg5t25i7gMl&id=61580979040009
  — set ID `pcb.122109597513032634`; like/share counts were not
  displayed in the post's render. The caption (headed
  「6種指令創作電影級形象照！」) prints all six prompts in full —
  Google AI Studio / Nano Banana recipes that restyle the uploader's
  own photo; `reference/cinematic-portraits/prompt.md` keeps a
  structural summary. The post's only comment is the author's own
  (Oct 26, 2025, 6:22 AM) linking his vocus article
  (https://vocus.cc/article/68fccd7bfd897800019e3ce6).
- **Images:** exactly **6** (viewer cycle), 832×1248, saved as
  `reference/cinematic-portraits/post-01.jpg` … `post-06.jpg`.
  Subjects: 1 all-white minimalist studio portrait (white suit,
  DSLR in hand), 2 cinematic poster portrait (pink/purple geometric
  window light), 3 B&W studio portrait (back to camera, horizontal
  light beam), 4 profile portrait (warm orange spotlight on deep
  blue), 5 B&W side-gaze portrait (dark turtleneck), 6 B&W half-turn
  brand composition.
- **Samples:** the prompts need a person's own portrait as input, so
  the scene/object sample photos do not apply — but on 2026-10-23
  the user uploaded a studio portrait of Jensen Huang, added as
  `samples/jensen-huang/`, and all six recipes were generated from
  it (`cinematic-portraits-1.webp` … `-6.webp`, matching 圖1–圖6).
  The site resolves these recipe-variant output keys to this entry.

### fresh-illustration — Emerson post (fetched 2026-10-24 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Fresh Illustration · 清爽插畫 — photo set posted
  **Oct 23, 2026**, the first post newer than the batch-17 survey's
  Oct 22 cutoff. Caught by the new daily-update routine: the
  scheduled morning run was blocked on an expired Facebook browser
  session, so the user approved a fresh sign-in and the update was
  completed interactively the same day.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0274e7f8hVH9kfxfU3LWAZ9BwqgrXbe3MSnDpQDp13aURPDK94926MjqKbhZAUnKYXl&id=61580979040009
  — set ID `pcb.122158339647032634`; **105 likes / 10 comments /
  19 shares** (as displayed Oct 24, 2026). The caption introduces
  the style and credits the example photos to Pexels; the full
  English GPT prompt is in the author's pinned first comment,
  pasted twice identically. `reference/fresh-illustration/prompt.md`
  keeps a structural summary.
- **Companion reel:** https://www.facebook.com/reel/1408925374553840
  (Oct 23, 2026; 97 likes / 8 comments / 18 shares) — same caption,
  same prompt in its pinned comment; frame-checked: it plays all 12
  set posters shuffled, **no reel-only examples**.
- **Images:** exactly **12** (viewer cycle), 1086×1448, saved as
  `reference/fresh-illustration/post-01.jpg` … `post-12.jpg`.
  Subjects: 1 brick-wall woman with foreground hand, 2 sunset rice
  paddy, 3 breakdancer freeze, 4 long-haired woman in dark coat,
  5 skateboard group with shopping cart, 6 desert highway,
  7 bare tree by a dirt road, 8 adult-and-child sunset silhouettes,
  9 coastal city with green island, 10 woman with red backpack
  before a train, 11 lighthouse at sunset, 12 woman crouching on a
  skateboard (fisheye). All are untitled top-photo / bottom-
  illustration posters.
- **Filed as its OWN entry**, not folded into `clean-illustration`
  or `comparison-poster`: the prompt forbids text (both earlier
  entries allow/print titles), specifies an editorial cartoon with
  black outlines and cel shading (clean-illustration's prompt says
  "neither realistic nor cartoon"), and pins the 70–85% reduction /
  50–75% negative-space numbers. The catalog now stands at
  **52 prompts, 500 reference images**.

### color-block-breakout — Emerson post (fetched 2026-10-25 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Color-Block Breakout (no coined title — the caption
  describes it as letting the main subject extend out of color
  blocks, 讓主角從色塊裡延伸出來) — photo set posted **Oct 25,
  2026, 12:05 AM**, the first post newer than the Oct 23
  fresh-illustration entry. Caught by the daily-update routine
  (scheduled run, no sign-in wall this time).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02NKTk1cqicR8fVYsgAY7yKRFd9XKEBVMdBU43jFCgXXSy9dPiofNBuemoFL5cJbmHl&id=61580979040009
  — set ID `pcb.122158453419032634`; **70 likes / 2 comments /
  14 shares** (as displayed Oct 25, 2026). The caption credits the
  example photos to Pexels; the full English GPT prompt is in the
  author's comment. `reference/color-block-breakout/prompt.md`
  keeps a structural summary.
- **Companion reel:** https://www.facebook.com/reel/1663483601894843
  (Oct 25, 2026, 12:13 AM, 0:26; music "Warm Bakery Nights" by
  Voxaair) — same caption, same prompt in its author comment;
  frame-checked at several playback positions (about 1, 3, 10, 17
  and 24 seconds): the sampled frames show set photos 1, 2, 5, 11
  and 9 — **no reel-only examples** in the sampling (not a
  frame-by-frame audit of all 26 seconds).
- **Images:** exactly **13** (viewer cycle), 1086×1448, saved as
  `reference/color-block-breakout/post-01.jpg` … `post-13.jpg`.
  Subjects: 1 skateboarder on a road, 2 hilltop church / bell
  tower, 3 woman balancing on a fence at sunset, 4 cable-stayed
  bridge, 5 woman with wind-blown hair, 6 street violinist
  ("CUBE" on the amplifier, both halves), 7 waterfall in green
  hills, 8 girl hugging a pregnant person's belly, 9 hand gripping
  a bus seat-back, 10 tabby cat through blinds, 11 ocean sunset
  with birds, 12 anchor monument on a promenade, 13 inflatable
  witch kite. All are untitled top-photo / bottom-illustration
  posters except post-06. Set order (fbids):
  122158449009032634, 122158450557032634, 122158449471032634,
  122158450383032634, 122158448949032634, 122158449429032634,
  122158449933032634, 122158449543032634, 122158448919032634,
  122158449975032634, 122158450029032634, 122158450521032634,
  122158450647032634.
- **Filed as its OWN entry**, not folded into `fresh-illustration`
  or `comparison-poster`: the lower half is mostly empty
  warm-white paper with a single small painted color block in at
  most two inks from the photo, exactly one part of the subject
  breaks out of that block, and black outlines are forbidden
  (fresh-illustration requires clean black outlines).
- **Same-morning dedup note:** the Oct 24, 9:35 PM single-image
  拓印 post
  (https://www.facebook.com/permalink.php?story_fbid=pfbid02TuAJ5ZWp8vwPqk4M6Nz7SaGThDvoFcRFFssg3PKunvD2K4woRXd4f99iY1E8UnuYl&id=61580979040009;
  61 likes / 5 comments / 5 shares) is a **duplicate of the
  archived `ink-rubbing` prompt** (same two-half poster, original
  photo on top, ancient-artifact ink rubbing below) and has **no
  photo set** — one image only, so it is skipped under the
  set-only rule, not filed. Its author comment links back to the
  original Sep 29, 2026 ink-rubbing set. The catalog now stands at
  **53 prompts, 513 reference images**, with 5 new sample outputs
  for this entry (261 total sample outputs across the six sample
  inputs).

### japanese-retro-manga — Emerson post (fetched 2026-10-26 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Japanese Retro Manga · 日系復古漫畫 — photo set posted
  **Oct 25, 2026, evening** (the author's prompt comment is
  timestamped Oct 25, 2026, 10:59 PM), the first post newer than
  the Oct 25 color-block-breakout entry. Caught by the daily-update
  routine. Facebook viewed logged-out shows only relative times,
  so no exact post clock time is recorded here.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0AVWoX7tYnqy7kQPywSCqmVsyqtfoB6M6W6dF7euQLdwDMtefjKeCbRBA8csUrgMzl&id=61580979040009
  — set ID `pcb.122158582131032634`; **101 likes / 9 comments /
  22 shares** (as displayed Oct 26, 2026). The caption credits the
  example photos to Pexels; the full English GPT prompt is in the
  author's comment. `reference/japanese-retro-manga/prompt.md`
  keeps a structural summary.
- **Companion reel:** https://www.facebook.com/reel/2153615722185489
  (Oct 25, 2026, 0:24; music "Passing Lights" by Room) — same
  caption, same prompt in its author comment; frame-checked at
  several playback positions: the sampled frames show set photos
  1, 5, 2, 6 and 9 (FESTIVAL, MAKEUP, SUNSET MOOD, CALL, ENERGY) —
  **no reel-only examples** in the sampling (not a frame-by-frame
  audit of the whole reel).
- **Images:** exactly **12** (viewer cycle: stepping Next from
  photo 1 through photo 12 returned to photo 1), 1086×1448, saved
  as `reference/japanese-retro-manga/post-01.jpg` …
  `post-12.jpg`. Subjects with printed headlines: 1 festival woman
  "FESTIVAL", 2 sunset railing "SUNSET MOOD", 3 cyclist
  "JOURNEY", 4 city traffic "CITY DRIVE", 5 stage makeup
  "MAKEUP", 6 payphone "CALL", 7 street piano "STREET MELODY",
  8 squirrel "AUTUMN MOOD", 9 dancers "ENERGY", 10 leaf bench
  "AUTUMN SCENE", 11 lemon water "FRESH", 12 friends by the water
  "FRIENDSHIP". Set order (fbids):
  122158579065032634, 122158578441032634, 122158579665032634,
  122158578501032634, 122158579401032634, 122158580229032634,
  122158578519032634, 122158578981032634, 122158579821032634,
  122158579041032634, 122158580265032634, 122158579701032634.
- **Fetch note:** in this run the browser could not save the set
  images directly into the repo folder (its first download attempt
  returned an unknown outcome, and a continued window was blocked
  by a sign-in wall). After a fresh signed-in window, the browser
  reported the highest-resolution viewer URL for each photo in set
  order, and the files were saved from those URLs; all 12 verified
  at 1086×1448 with distinct contents, and posts 1, 4 and 9 were
  spot-checked visually against the set order (FESTIVAL, CITY
  DRIVE, ENERGY). The catalog now stands at **54 prompts, 525
  reference images**, with 5 new sample outputs for this entry
  (266 total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into the other
  comparison-poster entries: its lower half is a bold retro-manga
  advertisement illustration driven by thick black ink and an
  enormous integrated English headline, not a clean outline
  illustration or a small color block with a breakout element.

### abstract-gouache — Emerson post (fetched 2026-10-27 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Abstract Gouache · 抽象水粉質感 (also 抽象水粉感覺 in
  the post introduction) — photo set posted **Oct 27, 2026**
  (the author's prompt comment is timestamped Oct 27, 2026,
  1:12 AM), the first post newer than the Oct 25
  japanese-retro-manga entry. Caught by the daily-update routine.
  No Oct 26 post exists between the Oct 27 entry and the Oct 25
  entries — the feed goes straight from Oct 27 to Oct 25.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02Vz4HiPHXXJEDh3UKAC5u8V12MjSU5C5NEYpjHRBDhyhR8Trc76HmUmnLrGhGQFeKl&id=61580979040009
  — set ID `pcb.122158717869032634`; **80 likes / 1 comment /
  19 shares** (as displayed Oct 27, 2026). The caption credits the
  example photos to Pexels; the full English GPT prompt is in the
  author's comment. `reference/abstract-gouache/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction.
- **Companion video:** a 0:20 video version of the same style on
  the profile (music "Good Day Energy" by myofeel; author's prompt
  comment timestamped Oct 27, 2026, 1:14 AM) — same caption, same
  prompt in its author comment; frame-checked by paused seeks:
  all 10 set photos appear in the video (shuffled order) —
  **no video-only examples**.
- **Images:** exactly **10** (viewer cycle: stepping Next from
  photo 1 through photo 10 returned to photo 1), 1086×1448, saved
  as `reference/abstract-gouache/post-01.jpg` …
  `post-10.jpg`. Subjects: 1 elderly couple with yellow shared
  bikes under an elevated road, 2 woman seated on a stool by a
  window, 3 aerial patchwork fields/ponds, 4 aerial port/oil
  terminal with docked ship and storage tanks, 5 green circuit
  board close-up, 6 woman in a red dress and child in a white
  dress in a green field, 7 buffet line with chafing dishes,
  8 bottles in an ice bucket, 9 hands shaping clay on a pottery
  wheel, 10 East Asian temple hall. Set order (fbids):
  122158715031032634, 122158714965032634, 122158715385032634,
  122158715625032634, 122158715337032634, 122158715001032634,
  122158715043032634, 122158715313032634, 122158715583032634,
  122158715613032634.
- **Fetch note:** in this run the browser could not save the set
  images directly into the repo folder, so the files were saved
  from the highest-resolution viewer URLs the browser reported for
  each photo, in set order. Photo 4's first signed URL failed
  with "URL signature mismatch" — the viewer had refreshed its
  signature (new CDN host and new signed parameters for the same
  image file), and the browser re-captured the fresh URL and
  downloaded the file, which was copied into the set. All 10
  verified at 1086×1448 with distinct contents, and post 4 was
  spot-checked visually against the set order (port/oil terminal
  photo above, abstract gouache version below). The catalog now
  stands at **55 prompts, 535 reference images**, with 5 new
  sample outputs for this entry (271 total sample outputs across
  the six sample inputs).
- **Filed as its OWN entry**, not folded into the other
  comparison-poster entries: its lower half is a minimal abstract
  gouache reduction — a few soft color blocks and incomplete
  shapes on warm ivory, with about 95% of detail removed — not a
  clean outline illustration, a bold retro-manga poster, or a
  small color block with a breakout element.

### neon-thick-impasto — Emerson post (fetched 2026-10-28 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Neon Thick Impasto Oil Painting · 霓虹厚塗油畫 —
  photo set posted **Oct 28, 2026** (the author's prompt comment
  is timestamped Oct 28, 2026, 1:17 AM), the first post newer
  than the Oct 27 abstract-gouache entry. Caught by the
  daily-update routine. The feed above it holds only this set
  and its companion reel — no other Oct 28 post exists.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0wCATcADVobzMocdWMzpcNF2HcbkfTg4KP4cdGcYCE6MATcGySoXzr6y66DtJJcybl&id=61580979040009
  — set ID `pcb.122158913523032634`; **40 likes / 5 shares /
  3 comments** (as displayed Oct 28, 2026). The caption credits
  the example photos to Pexels; the full prompt is in the
  author's comment. `reference/neon-thick-impasto/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/934614192865976
  (0:18, music "Bright wind runner" by sueyalike; author's
  prompt comment timestamped Oct 28, 2026, 1:31 AM) — same
  caption, same prompt in its author comment; frame-checked by
  sampled seeks across the full timeline: frames matched set
  photos 1, 2, 4, 5, 7, 8, 9 and 10 — **no reel-only examples**.
- **Images:** exactly **10** (viewer cycle: stepping Next from
  photo 1 through photo 10 returned to photo 1), 941×1672
  (photos 4 and 10 at 940×1672), saved as
  `reference/neon-thick-impasto/post-01.jpg` …
  `post-10.jpg`. Every poster is a comparison layout: original
  photo on top, neon impasto version below, thin white divider,
  no poster titles (in-scene signage preserved where present).
  Subjects: 1 aurora over a lake and mountains, 2 rainy city
  street through a rain-covered window, 3 rocky beach shore
  with sea, mountains and clouds, 4 looking up through a
  circular courtyard facade to the sky, 5 five people in a
  golden grass field before a mountain, 6 round Korean
  restaurant sign with an octopus at night, 7 couple on a beach
  at sunset with wet-sand reflections, 8 busy street
  intersection with bus, cars and Chinese signage,
  9 firefighters with a hose in water spray (black-and-white
  original on top, neon version below), 10 winding country road
  through autumn trees and fields. Set order (fbids):
  122158912677032634, 122158913001032634, 122158912359032634,
  122158912377032634, 122158912725032634, 122158912293032634,
  122158912869032634, 122158912365032634, 122158912605032634,
  122158912995032634.
- **Fetch note:** the browser downloaded the 10 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 941×1672 (940×1672 for photos 4 and
  10) with distinct contents matching the reported set order.
  The catalog now stands at **56 prompts, 545 reference
  images**, with 5 new sample outputs for this entry (276 total
  sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `impasto-oil-painting`: that entry is also thick impasto, but
  in a vivid saturated palette against warm-white negative space
  as a standalone poster treatment, while this style is a
  comparison poster whose lower half uses a neon palette that
  glows against deep blue and deep purple shadows.

### japanese-hand-drawn — Emerson post (fetched 2026-10-29 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Japanese Hand-Drawn · 日系手繪線條 —
  photo set posted **Oct 29, 2026** (the author's prompt comment
  is timestamped Oct 29, 2026, 12:20 AM), the first post newer
  than the Oct 28 neon-thick-impasto entry. Caught by the
  daily-update routine. The feed above it holds nothing newer;
  below it sits the Oct 28 neon pair, then the Oct 27
  abstract-gouache pair — no other Oct 28 or Oct 29 post exists.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02ZJNs8zHwu9AtaTyWZ7QwveatNUD8R5znQhCEes16L2VaKQHViB6yE8s5SXs4g5oVl&id=61580979040009
  — set ID `pcb.122159159913032634`; **61 reactions / 2 comments /
  9 shares** (as displayed Oct 29, 2026). The caption credits
  the example photos to Pexels; the full prompt is in the
  author's comment. `reference/japanese-hand-drawn/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1956815949038638
  (0:26; author's prompt comment timestamped Oct 29, 2026,
  12:27 AM; 57 likes, 5 comments, 7 shares) — same caption,
  same prompt in its author comment; frame-checked by scrubbing
  the full timeline: sampled frames matched set photos 1, 2, 3,
  4, 5, 7, 8, 9, 12 and 13 — **no reel-only examples**.
- **Images:** exactly **13** (viewer cycle: stepping Next from
  photo 13 returned to photo 1; the feed grid's "5 tiles +9"
  estimate of 14 overcounts by one), all 1086×1448, saved as
  `reference/japanese-hand-drawn/post-01.jpg` …
  `post-13.jpg`. Every poster is a comparison layout: original
  photo on top, hand-drawn version below, no poster titles.
  Subjects: 1 singer on stage with guitar, 2 tennis /
  track-and-field athlete, 3 off-road vehicle / jeep,
  4 bicycle / BMX rider in a skatepark, 5 foundry /
  glassblowing worker, 6 dancing / breakdancer, 7 woman with a
  red veil, 8 chef seasoning food, 9 lion roaring, 10 surfing /
  surfboard, 11 market vendor, 12 dog running on a beach,
  13 man leading camels. Set order (fbids):
  122159157267032634, 122159157693032634, 122159157369032634,
  122159157309032634, 122159158167032634, 122159157621032634,
  122159157285032634, 122159158197032634, 122159157879032634,
  122159157915032634, 122159157651032634, 122159157927032634,
  122159158143032634.
- **Fetch note:** the browser downloaded the 13 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 1086×1448 with distinct contents
  matching the reported set order (spot-checked: singer #1 and
  red-veil woman #7 render as comparison posters).
  The catalog now stands at **57 prompts, 558 reference
  images**, with 5 new sample outputs for this entry (281 total
  sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `fine-line-poster` or `one-line-contour`: those are defined by
  uniformly fine, neat lines and by a single continuous contour
  respectively, while this style uses multiple hand-drawn ink
  strokes of varying thickness with dry-brush and broken
  passages, solid black blocks, manga halftone dots, about 70%
  white space, and one or two source-derived colors.

### translucent-tracing-paper — Emerson post (fetched 2026-10-30 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Translucent Tracing Paper · 半透明描圖紙 —
  photo set posted **Oct 30, 2026** (the author's prompt comment
  is timestamped Oct 30, 2026, 1:47 AM), the first post newer
  than the Oct 29 japanese-hand-drawn entry. Caught by the
  daily-update routine. The feed above it holds only this set's
  companion reel and a frosted-glass reel (see below) — no other
  Oct 30 post exists.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02z2xjfEVSxe7fhmdj6W3zzJ8kYLwb49KJCR4xM6fi92MBveSvsxfTsZwvEyW95ugnl&id=61580979040009
  — set ID `pcb.122159414949032634`; **71 reactions / 6 comments /
  10 shares** (as displayed Oct 30, 2026). The caption credits
  the example photos to Pexels; the full prompt is in the
  author's comment. `reference/translucent-tracing-paper/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1175210435182372
  (0:20; author's prompt comment timestamped Oct 30, 2026,
  1:57 AM; 65 reactions, 3 comments, 9 shares) — same caption,
  same prompt in its author comment; frame-checked by scrubbing
  the timeline: frames matched set photos 1, 4, 5, 8 and 9, plus
  **one reel-only example: a butterfly on an orange flower
  against a blue sky**, in the same original-above /
  tracing-paper-below format, seen near the end of the reel.
  That frame is noted in prompt.md, not downloaded, per the
  set-only rule.
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1; the feed grid's "+5 more"
  estimate matches), all 1086×1448, saved as
  `reference/translucent-tracing-paper/post-01.jpg` …
  `post-09.jpg`. Every poster is a comparison layout: original
  photo on top, tracing-paper version below, no poster titles.
  Subjects: 1 forest road with autumn trees and sunbeams,
  2 person walking on a beach at sunset, 3 yellow cosmos
  flowers in sunlight, 4 pour-over coffee maker with cups and
  beans, 5 woman at sunset by a palm trunk overlooking a city,
  6 autumn trees reflected in a lake, 7 interior window with a
  sheer lace curtain, 8 desert camel caravan, 9 city skyline
  at sunset over water. Set order (fbids):
  122159413803032634, 122159414115032634, 122159413731032634,
  122159413749032634, 122159414265032634, 122159414061032634,
  122159413773032634, 122159413995032634, 122159414319032634.
  (Feed alt text had suggested a La Sagrada Familia photo as
  #5; the viewer showed the sunset woman instead — no such
  photo is in the set.)
- **Fetch note:** the browser downloaded the 9 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 1086×1448 with distinct contents
  matching the reported set order (spot-checked: forest road
  #1 and sunset skyline #9 render as comparison posters).
  The catalog now stands at **58 prompts, 567 reference
  images**, with 5 new sample outputs for this entry (286 total
  sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `frosted-glass`: both use translucency, but frosted glass
  reinterprets the scene as a minimalist abstraction of
  geometric forms, flat color fields and selective blur, while
  this style keeps the scene's own forms and re-renders them
  through layered semi-transparent tracing-paper sheets, with
  softness from occlusion rather than blur.
- **Skipped the same morning, per the set-only rule:** the
  Oct 30 frosted-glass reel
  (https://www.facebook.com/reel/1142721534909542, 0:18) is a
  **repost of the already-archived Oct 21 frosted-glass style**,
  not a distinct prompt — its caption and prompt match the
  Oct 21 author comment in opening, structure and wording, and
  one of its frames ("Wishes in the Sunlight") matches the
  Oct 21 reel. No companion photo set for the Oct 30 reel was
  found (feed adjacency and Photos-tab top checked), so on
  Oct 30 it stands reel-only and is not filed as a new entry.

### white-space-illustration — Emerson post (fetched 2026-10-31 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** White-Space Illustration · 照片留白插畫 —
  photo set posted **Oct 31, 2026** (the author's prompt comment
  is timestamped Oct 31, 2026, 1:07 AM), the first post newer
  than the Oct 30 translucent-tracing-paper entry. Caught by the
  daily-update routine. The feed above it holds only this set's
  companion reel — no other Oct 31 post exists.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid04nHPX5FovURGHcodJje2PftPUMg6ofEvVjQCvL1QCVNXiiar7TPJXdKWkacAdwS3l&id=61580979040009
  — set ID `pcb.122159580045032634`; **96 reactions / 6 comments /
  23 shares** (as displayed Oct 31, 2026). The full prompt is in the
  author's comment. `reference/white-space-illustration/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1278807724438741
  (0:24; author's prompt comment timestamped Oct 31, 2026,
  1:21 AM; 79 reactions, 3 comments, 12 shares) — same caption,
  same prompt in its author comment; frame-checked by scrubbing
  the timeline: frames matched set photos 1, 2, 4, 6, 7, 8 and 10.
  No set-external example was observed, so nothing extra is noted.
- **Images:** exactly **12** (viewer cycle: stepping Next from
  photo 12 returned to photo 1; the feed grid's "+8" estimate had
  suggested 13), all 1086×1448, saved as
  `reference/white-space-illustration/post-01.jpg` …
  `post-12.jpg`. Every poster is a comparison layout: original
  photo on top, white-space line illustration below, no poster
  titles (short scene phrases appear inside a few illustrations).
  Subjects: 1 night-market worker in a red jacket and black cap
  crouching at a stall (small cat added in the illustration),
  2 barista pouring milk ("good coffee brighter days"),
  3 old shopfront with red door and bicycle with flowers,
  4 covered sidewalk arcade with parked scooters and Chinese
  shop signs, 5 elderly man pushing a cardboard-loaded cart
  on a market street (Korean signs), 6 blonde woman in
  sunglasses in a car, 7 young woman with red sunglasses
  against a sunlit wall with leaf shadows, 8 canal beside a
  Japanese temple wall, 9 man walking past an old two-story
  Japanese house/shop with bicycles, 10 woman reading on a
  park bench under a cherry blossom tree ("Some good days
  still remain"), 11 woman in a black coat on a bench in a
  modern station/airport hall, 12 woman runner in a pink
  "Alma Mujer" shirt waving during a road race. Set order
  (fbids): 122159573049032634, 122159572653032634,
  122159572113032634, 122159572137032634, 122159572707032634,
  122159573307032634, 122159572053032634, 122159572155032634,
  122159572071032634, 122159572677032634, 122159573079032634,
  122159573121032634.
- **Fetch note:** the browser downloaded the 12 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 1086×1448 with distinct contents
  matching the reported set order (spot-checked: night-market
  worker #1 and runner #12 render as comparison posters).
  The catalog now stands at **59 prompts, 579 reference
  images**, with 5 new sample outputs for this entry (291 total
  sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `japanese-hand-drawn`: both are split posters with a line
  illustration below the photo, but this style's illustration
  is restrained light gray-blue conceptual line work with a
  small protagonist in vast quiet space on notebook paper,
  while japanese-hand-drawn uses expressive manga ink with
  dry-brush and broken strokes, solid black blocks and
  halftone dots in the photo's own representative colors.
- **Skipped the same morning, per the set-only rule:** the
  Oct 30 manga reel
  (https://www.facebook.com/reel/1873845607127714, author's
  prompt comment Oct 30, 2026, 7:13 PM; 74 reactions,
  4 comments, 9 shares) presents the japanese-hand-drawn
  technique as a stroke-by-stroke process reel for a single
  tennis example (clay-court player mid-swing, clay-orange
  and dark-blue source colors) — a same-style reuse/variant
  of the already-archived Oct 29 japanese-hand-drawn set, not
  a clearly different prompt — and no companion photo set
  was found for it (feed adjacency and Photos-tab top
  checked). Reel-only, so it is not filed as a new entry.
  The Oct 30 frosted-glass reel
  (https://www.facebook.com/reel/1142721534909542) remains
  the previously skipped repost of the Oct 21 frosted-glass
  set.

### black-white-drawing — Emerson post (fetched 2026-11-01 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Black-and-White Hand-Drawn · 黑白手繪 —
  photo set posted **late Oct 31, 2026** (shown as "10h" at the
  Nov 1 morning check; the companion reel's author comment is
  dated Oct 31, 2026, 11:27 PM), the first post newer
  than the Oct 31 white-space-illustration entry. Caught by the
  daily-update routine. No Nov 1 post was found above it.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0hdk8eAD1erhFtHb5WqrNX1rbXmetfYdJmnKrSky27z14KBPFk6drKmPry3bK6VHSl&id=61580979040009
  — set ID `pcb.122159807535032634`; **56 reactions / 13 shares**
  (as displayed Nov 1, 2026). The full prompt is in the set
  caption itself; the post dialog showed "No comments yet" at
  check time, so no first-comment prompt on the set post itself
  could be verified. `reference/black-white-drawing/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction. Source photos credited in the caption to Pexels.
- **Companion reel:** https://www.facebook.com/reel/1503891734885494
  (0:18; author's prompt comment Oct 31, 2026, 11:27 PM;
  46 reactions, 1 comment, 8 shares) — same caption,
  same prompt in its author comment; frame-checked by scrubbing
  the timeline: frames matched all 9 set photos in set order.
  No set-external example was observed, so nothing extra is noted.
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1; the feed grid's "+5" estimate
  agreed), all 1086×1448, saved as
  `reference/black-white-drawing/post-01.jpg` …
  `post-09.jpg`. Every poster is a comparison layout: original
  photo on top, black-and-white hand-drawn illustration below,
  no poster titles. Subjects: 1 street musician with guitar,
  star-pattern drum and bags under string lights, 2 basketball
  player dunking at an outdoor hoop, 3 black boots splashing
  through a puddle, 4 woman in a red cap and sunglasses with
  hands behind her head against a shutter door, 5 dog leaping
  toward a pink frisbee, 6 man in an orange hoodie vaulting a
  concrete wall (parkour), 7 pilot boat speeding through waves,
  8 firefighter spraying water, 9 shattered drinking glass on
  a red surface. Set order (fbids): 122159800455032634,
  122159801379032634, 122159800629032634, 122159800347032634,
  122159800269032634, 122159801289032634, 122159801523032634,
  122159800497032634, 122159800281032634.
- **Fetch note:** the browser reported the 9 viewer-resolution
  CDN URLs in set order and they were downloaded promptly
  (signed URLs expire); all 9 verified at 1086×1448 with
  distinct contents matching the reported set order
  (spot-checked: street musician #1 renders as a comparison
  poster, photo above, black-ink illustration below).
  The catalog now stands at **60 prompts, 588 reference
  images**, with 5 new sample outputs for this entry (296 total
  sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `black-line-drawing` or `japanese-hand-drawn`: all three are
  black-line styles, but this one is a playful marker/brush
  illustration in pure black on pure white — large rounded
  heads, dot eyes, mitten hands, chunky limbs — with a warm,
  spontaneous, handcrafted editorial character, while the other
  two use finer, more restrained linework.

### european-travel-film — Emerson post (fetched 2026-11-02 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** European Travel Film · 歐洲旅行底片色調 —
  photo set posted **Nov 2, 2026** (the author's prompt
  comment is timestamped Nov 2, 2026, 2:16 AM), the first
  post newer than the Oct 31 black-white-drawing entry.
  Caught by the daily-update routine. No Nov 1
  image-prompt set was found above it (the only Nov 1 post
  is a non-prompt post about ChatGPT's December usage
  policy).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0me2yJUAk8o3bmDRzCJ4hGgpCtUStdo9M9UTMAL4gYtUDqV54seJAEGadS7WNF8oql&id=61580979040009
  — set ID `pcb.122160079593032634`. The full prompt is
  in the author's first comment (Nov 2, 2:16 AM);
  `reference/european-travel-film/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1465352465478561
  (~20–22 seconds; also Nov 2, 2026) — same title, same
  prompt in its author comment; frame-checked by pausing
  and scrubbing: frames matched set photos 1, 2, 3, 4, 5,
  7, 8, 9, 10 and 11. Set photo 6 (Taipei Yongle Market)
  was not captured in the sampled frames — a sampling
  gap, not evidence it is absent from the reel. No
  set-external example was observed, so nothing extra is
  noted.
- **Images:** exactly **11** (viewer cycle: stepping Next
  from photo 11 returned to photo 1; the feed grid's "+7"
  on the last tile had suggested 12 — the viewer cycle
  is authoritative). Ten at 1086×1448, photo 8 at
  1183×1330 (the highest resolutions the viewer served),
  saved as `reference/european-travel-film/post-01.jpg`
  … `post-11.jpg`. Every poster is a comparison layout:
  original photo on top, the same scene re-graded with a
  vintage-film tone below, with a white English serif
  location caption in the lower half. Captions, in set
  order: 1 KAOHSIUNG / Cishan Moon World (lake in
  badlands terrain, water birds), 2 TAINAN / Sicao Green
  Tunnel (mangrove-canopied canal, boat), 3 TAIWAN /
  Liyutan Reservoir (spillway waterfall in green hills),
  4 TAINAN / Zou Malai Farm (geometric Trojan-horse
  sculpture), 5 CHIAYI / Lantan Reservoir (aerial lake
  with curving lakeside road), 6 TAIPEI / Yongle Market
  (market facade, street, scooters), 7 PENGHU / Bao'an
  Temple (temple gate, dragon pillars, banyan tree),
  8 TBILISI / Chronicle of Georgia (hilltop monument,
  city and lake — the set's only non-Taiwan caption),
  9 PINGTUNG / Coastal Scenery (lattice-canopy pavilion
  by the waterfront), 10 TAIWAN / Sunset by the Sea
  (ocean sunset over water and rocks), 11 AMSTERDAM /
  Street Piano (woman playing a street piano, crowd).
  Set order (fbids): 122160077091032634,
  122160076773032634, 122160077043032634,
  122160077277032634, 122160077073032634,
  122160077559032634, 122160077391032634,
  122160076749032634, 122160077457032634,
  122160076707032634, 122160076737032634.
- **Fetch note:** the browser downloaded all 11 at the
  viewer-served resolutions in viewer order; all 11
  verified on disk with dimensions matching the report
  (10 at 1086×1448, photo 8 at 1183×1330) and byte sizes
  matching the download receipts. The catalog now stands
  at **61 prompts, 599 reference images**, with 5 new
  sample outputs for this entry (301 total sample
  outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `mediterranean-poster` or `retro-film`: this is a
  photographic re-grading (the lower half is the same
  photo, only colour-graded with film tone and grain),
  not an illustration or a halftone print.

### reflection-protagonist — Emerson post (fetched 2026-11-03 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Reflection Protagonist ·
  把照片裡最不起眼的倒影，化成了整張圖的主角 — photo set
  posted **Nov 3, 2026** (the author's prompt comment is
  timestamped Nov 3, 2026, 2:12 AM), the first post newer
  than the Nov 2 european-travel-film entry. Caught by the
  daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0jazjUo9W3rYJqsW5iYzrJGEgcTMGdZWA4MJWYVJ8tojvfDH3wLRuYYLzMKa7MkQtl&id=61580979040009
  — set ID `pcb.122160273177032634`; 105 likes, 8
  comments, 25 shares as displayed Nov 3, 2026. The full
  prompt is in the author's comment;
  `reference/reflection-protagonist/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1023414520154124/
  (author's prompt comment timestamped Nov 3, 2026,
  2:23 AM) — same prompt in its author comment;
  frame-checked by sampled seeks across two loops:
  frames matched set photos 1, 2, 3, 4, 6, 9 and 10
  directly, with the remaining set photos falling in the
  same slideshow sequence between the observed frames —
  **no set-external example**.
- **Images:** exactly **10** (viewer cycle: stepping Next
  from photo 10 returned to photo 1), all 1086×1448,
  saved as `reference/reflection-protagonist/post-01.jpg`
  … `post-10.jpg`. Every poster is a comparison layout:
  original photo on top, the same scene reworked as a
  dreamy naive abstract painting below, with no text.
  Subjects, in set order: 1 rainy city street (red
  umbrella, orange streetlight reflections), 2 car
  rearview mirror (round gold sunglasses, palm trees),
  3 two people on a sofa (girl whispering into an older
  girl/woman's ear), 4 motorcyclist with a red helmet in
  a tunnel/underpass with a green wave-painted wall,
  5 waterfall through a cave/arch opening over the sea
  (large orange sun in the abstract half), 6 Bryce Canyon
  (twisted tree among orange hoodoos), 7 brown dog
  looking up at the camera on a patterned floor,
  8 wedding couple back-to-back by water, 9 person
  sitting roadside with arms raised in a V at sunset
  over water and hills, 10 close-up portrait of a woman
  with a tattooed arm, yellow sleeveless top, red
  lipstick. Set order (fbids): 122160271665032634,
  122160271677032634, 122160271167032634,
  122160271155032634, 122160271227032634,
  122160271713032634, 122160271137032634,
  122160271113032634, 122160271641032634,
  122160271209032634.
- **Fetch note:** the browser downloaded all 10 at the
  viewer-served resolution in viewer order; all 10
  verified on disk at 1086×1448, and a contact sheet
  confirmed the download order matches the reported set
  order subject-for-subject. The catalog now stands at
  **62 prompts, 609 reference images**, with 5 new
  sample outputs for this entry (306 total sample
  outputs across the six sample inputs).
- **Skipped the same morning, per the set-only rule:**
  a Nov 3 reel-only post, https://www.facebook.com/reel/1684524513088971/
  (author's comment timestamped Nov 3, 2026, 3:50 AM),
  titled 霓虹厚塗油畫 / Neon Impasto Painting. It is
  **not a new style**: frame-checking across a full
  24-second loop showed only one scene — the five people
  in a golden grass field before a mountain — which is
  already archived as `neon-thick-impasto` post-05
  (Oct 28 set), re-presented here as a title card,
  original photo, close-up painted views and a
  before/after comparison. No new entry was filed, and
  no reel frames were downloaded.
- **Filed as its OWN entry**, not folded into
  `neon-thick-impasto` or any other comparison-poster
  branch: the lower half here is a naive abstract
  painting, and its defining rule — promoting the
  scene's reflections to the main subject — is new to
  the catalog.

### vintage-hatching-comic — Emerson post (fetched 2026-11-04 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Vintage Hatching Comic · 排線 (hatching) in a
  1950s–1960s European vintage comic / old picture-book
  style — photo set posted **Nov 4, 2026** (the author's
  prompt comment is timestamped Nov 4, 2026, 6:58 AM),
  the first post newer than the Nov 3
  reflection-protagonist entry. Caught by the
  daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid032m6qSaTuxNgWCwQFRvqEYusJsUADYSe5ARGwTXSweGK6iyXB5Xmd5qKgLJhmceDdl&id=61580979040009
  — set ID `pcb.122160576429032634`; 54 reactions,
  9 comments, 13 shares as displayed Nov 4, 2026. The
  caption invites readers to look closely at the lines
  — especially the lower half's sky and asphalt road,
  drawn stroke by stroke, and the arched canopies at
  the Cijin market — and the full prompt is in the
  author's comment; `reference/vintage-hatching-comic/prompt.md`
  keeps a structural summary plus an English
  translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1443438337596047
  (0:22, music "What a Day" by kirinmuse; author's
  prompt comment timestamped Nov 4, 2026, 7:08 AM) —
  same caption and prompt; frame-checked by sampled
  seeks: frames matched set photos 1, 2, 8 and 11 in
  set order — **no set-external example**.
- **Images:** exactly **11** (viewer cycle: stepping
  Next from photo 11 returned to photo 1), all
  1024×1536, saved as
  `reference/vintage-hatching-comic/post-01.jpg` …
  `post-11.jpg`. Every poster is a comparison layout:
  original photo on top, the same scene redrawn as a
  vintage hatched comic illustration below, separated
  by a thin white line. Subjects, in set order:
  1 street intersection at dusk (shops, crosswalk,
  road marking), 2 market street with arched canopies
  (Cijin market), 3 corner shop / intersection with
  scooters and crosswalk under a blue sky, 4 temple
  with red lanterns and people on the steps, 5 old
  market street with an archway and banner flags,
  6 riverside European town with a bridge and
  half-timbered houses, 7 stilt fishing village /
  boathouses with boats, 8 lakeside village with a
  church spire, lake and mountains, 9 large
  church/cathedral with a rose window and spires,
  street foreground, 10 coastal breakwater /
  promenade at sunset with wind turbines on the
  horizon, 11 large temple hall with wide steps and
  an ornate roof. Set order (fbids, from the
  downloaded files): 122160575943032634,
  122160574449032634, 122160574119032634,
  122160574071032634, 122160574563032634,
  122160574341032634, 122160573723032634,
  122160573789032634, 122160573795032634,
  122160573801032634, 122160574125032634.
- **Samples:** 5 full-frame outputs (howe-sound,
  book-fair, millennium-falcon, concert-stage,
  taco-truck-dog), registered in each sample's
  `generations.json` and outputs map. The catalog now
  stands at **63 prompts, 620 reference images**,
  with 311 total sample outputs across the six sample
  inputs.

### gif-animation — Emerson post (fetched 2026-11-05 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** ChatGPT GIF Animation · GIF 動畫 — an
  8-second GIF animation prompt for ChatGPT Images 2.6
  (released Nov 4), photo set posted **Nov 5, 2026,
  ~1:45 AM**, the first post newer than the Nov 4
  vintage-hatching-comic entry. Caught by the
  daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0kK3SjHzw9rTebnAX1hHsdsqisSSVqSDVysQJu7kwz3dnSSxfrYovTevJzGBme3rjl&id=61580979040009
  — set ID `pcb.122160726621032634`; 36 likes,
  4 comments, 6 shares as displayed Nov 5, 2026. The
  caption announces ChatGPT can now make photos move
  and tries it on the rainy street scene shared
  before; the full GIF prompt is in the author's
  pinned comment (Nov 5, 2:02 AM), and a second author
  comment (Nov 5, 2:05 AM) links the original style
  post; `reference/gif-animation/prompt.md` keeps a
  structural summary plus an English translation of
  the introduction.
- **Companion reel:** https://www.facebook.com/reel/2141458706449895
  (0:22, music "Beautyful Day" by LouLink; author's
  prompt comment Nov 5, 6:12 AM; 38 likes, 6 comments,
  10 shares as displayed Nov 5, 2026) — unlike the set
  post, its caption carries both prompts inline, the
  GIF-animation prompt and the reused abstract-art
  prompt. Frame-checked by sampled seeks: ~0s a
  comparison poster combining set photos 1 and 2,
  ~5s the GIF animation mid-morph, ~9s a title card
  over the original photo — then a **set-external
  second example**: ~11–12s a motorcyclist with a red
  helmet riding through a concrete underpass/tunnel
  (spiral ramp visible) as a realistic photo, ~17s the
  same scene as a colorful abstract illustration, ~21s
  closing cards inviting readers to post their work.
  The motorcycle example is noted here, not
  downloaded — it exists only as reel frames.
- **Images:** the set holds exactly **3 items**
  (viewer cycle: photo 1 → photo 2 → video → back to
  photo 1, verified twice): 2 photos, saved as
  `reference/gif-animation/post-01.jpg`
  (590×393 — the highest rendition the viewer serves
  for this photo) and `post-02.jpg` (1536×1024), plus
  the 8-second GIF animation video itself
  (id 1668835008244738) as item 3 — a video, not an
  image, so not downloaded. Subjects, in set order:
  1 the original rainy-street photo (woman with a red
  umbrella crossing a wet city street at dusk, tall
  buildings, streetlights, reflections), 2 the same
  scene as a teal/red/orange abstract illustration
  with rough brushstrokes and screen-print texture.
  Set order (fbids): 122160726027032634,
  122160726489032634.
- **Relation to `reflection-protagonist`:** the
  abstract illustration here IS that Nov 3 style —
  the set post reuses the previously shared rainy
  street scene and links back to the
  reflection-protagonist post as the source of the
  style instruction. Filed as its own entry because
  the GIF-animation prompt is new, and it is the
  catalog's first video/animation prompt.
- **Samples:** none — the prompt's output is an
  8-second animated GIF, not a still image, and the
  repo's sample outputs are still images, so no
  samples were generated. The endpoint illustration
  style is already sampled under
  `reflection-protagonist`. The catalog now stands at
  **64 prompts, 622 reference images**, with 311
  total sample outputs across the six sample inputs.
- **Skipped the same morning, per the set-only rule:**
  a Nov 4 evening reel-only post,
  https://www.facebook.com/reel/1127275719883796
  (author's comment with the full prompt Nov 4, 2026,
  9:15 PM; 64 likes, 4 comments, 5 shares), titled
  極簡抽象水粉畫 / Minimal Abstract Gouache
  ("Photography × Minimal Abstract Gouache ×
  Modernist Visual Poetry × Eastern Negative Space").
  No companion photo set exists — the profile Photos
  tab shows no gouache comparison posters anywhere in
  the grid, only the Nov 5 GIF set, the Nov 4
  vintage-hatching-comic set, and Nov 3 and older
  sets. No new entry was filed, and no reel frames
  were downloaded.

### minimalist-simplification — Emerson post (fetched 2026-11-06 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Minimalist Simplification · 細節極簡化 —
  simplifying a photo's details to the extreme,
  photo set posted **Nov 6, 2026, 4:00 AM PST**,
  the first post newer than the Nov 5 gif-animation
  entry. Caught by the daily-update routine. No
  coined style name appears in the post or comments
  — the style is named by its descriptive phrase,
  細節極簡化; "Lazy Day" is the companion reel's
  music-track title, not the style name.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0AKh6bQZLq97P3sotX8NahNieMsPo5oD9sjHJMW94NA7nYvfSMYMdzQbgx7DSKCrXl&id=61580979040009
  — set ID `pcb.122160902565032634`; 71 likes,
  2 comments, 9 shares as displayed Nov 6, 2026.
  The full prompt appears identically in two places:
  at the end of the post text (after "prompt：") and
  in the author's own first comment (Nov 6, 4:00 AM),
  which also invites readers to try it, share results
  in the comments, and links a support page
  (portaly.cc/Emersonpost). The only other comment
  (Lücy Yen, 4:22 AM) is praise, no prompt.
  `reference/minimalist-simplification/prompt.md`
  keeps a structural summary plus an English
  translation of the introduction. Example photos
  credited to Pexels in the post.
- **Companion reel:** https://www.facebook.com/reel/1139679271791181
  (0:24, music "Lazy Day" by LouLink; 40 reactions,
  3 comments, 2 shares as displayed Nov 6, 2026) —
  frame-checked by sampled seeks: all 11 set photos
  appear, ~2s each, in slightly shuffled order (the
  lake appears before the airplane, and the lanterns
  appear last among the set photos) — then a
  **set-external example** at ~0:22–0:24: an aerial
  view of a large red/orange oval sports stadium with
  a green pitch, surrounded by city buildings (photo
  top, minimalist illustration bottom). Noted here,
  not downloaded — it exists only as reel frames.
- **Images:** the set holds exactly **11** photos
  (viewer cycle: photo 11 → Next → photo 1,
  verified), all downloaded at 941×1672 (three at
  941×1671 — the highest rendition the viewer serves
  for this set) and saved as
  `reference/minimalist-simplification/post-01.jpg`
  … `post-11.jpg`. Every poster is a comparison
  poster: original photo on top, minimalist
  illustration below. Set order (fbids):
  122160901149032634, 122160901191032634,
  122160900705032634, 122160900495032634,
  122160899505032634, 122160899409032634,
  122160899373032634, 122160900717032634,
  122160900201032634, 122160899961032634,
  122160899715032634. Subjects, in set order:
  1 colorful canal houses and boat (Camogli/Burano),
  2 rainy city street through a rain-speckled
  windshield, white car, 3 young woman with long
  dark wavy hair in a pink blouse, profile view,
  4 grain silos painted with colorful cartoon faces,
  5 airplane on the tarmac at sunset, passengers
  with luggage, 6 surfer riding a big turquoise
  barrel wave, 7 lake at twilight with mountains and
  a tree-covered point, 8 red paper lanterns strung
  across a building courtyard, 9 white passenger
  ferry approaching a pier on turquoise water,
  10 aerial view of workers drying fish on racks,
  11 green chameleon close-up on a branch.
- **Samples:** 5 — one full-frame output per scene/
  object sample (howe-sound, book-fair,
  millennium-falcon, concert-stage, taco-truck-dog),
  generated 2026-11-06 with Muse Image (Meta) and
  registered in each sample's `generations.json`
  (exactly one current entry per prompt slug) and in
  the sample's outputs map in `index.json`. The
  catalog now stands at **65 prompts, 633 reference
  images**, with 316 total sample outputs across the
  six sample inputs.
- **Not new, confirmed again this run:** the Nov 5,
  2:57 AM "Beautyful Day" reel
  (facebook.com/reel/2141458706449895) is the
  companion reel of the already-archived Nov 5
  GIF-animation set, already recorded in that
  entry — not a new post, not re-filed.

### cracked-palette-knife — Emerson post (fetched 2026-11-07 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Cracked Palette-Knife Oil Painting · 有裂紋感的油畫 —
  photo set posted **Nov 7, 2026** (the author's prompt comment
  is timestamped Nov 7, 2026, 2:54 AM), the first post newer than
  the Nov 6 minimalist-simplification entry. Caught by the
  daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0Yz345kS5bjdf1eBZUQ6HFXKPa393HEaB7JzhazpEt9kRzFhnh8RtfHY4mZgN6uJHl&id=61580979040009
  — set ID `pcb.122161139085032634`; **64 likes / 3 comments /
  9 shares** (as displayed Nov 7, 2026). The full prompt appears
  identically in the post caption and in the author's first
  comment; `reference/cracked-palette-knife/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction. Example photos credited to Pexels in the post.
- **Companion reel:** https://www.facebook.com/reel/4544373369171786
  (0:18, music "Atmospheric Prelude · SigmaMusicArt"; author's
  prompt comment Nov 7, 2026, 5:01 AM; 49 likes, 2 comments,
  3 shares) — same caption, same prompt in its author comment;
  frame-checked by sampled seeks: frames matched set photos 1
  (aquarium), 3 (Times Square) and 5 (solar panels) —
  **no set-external example**; the reel cycles the set's 9 posters
  at ~2 seconds each.
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1), all 941×1672 (three at 941×1671 —
  the highest rendition the viewer serves for this set), saved as
  `reference/cracked-palette-knife/post-01.jpg` …
  `post-09.jpg`. Every poster is a comparison layout: original
  photo on top, cracked palette-knife oil-painting version below.
  No title text is visible on the archived posters (the prompt
  asks for one, but the examples carry none). Subjects, in set
  order: 1 woman with a backpack before a huge aquarium tank
  (rays and fish in shafts of light), 2 sunlit alley ending in a
  large colorful cat mural, 3 busy Times Square / Radio City
  street with crowds and a yellow truck, 4 desert river canyon
  with red-rock walls and snow-capped mountains, 5 solar-panel
  farm with wind turbines, 6 night city skyline dominated by One
  World Trade Center, 7 turquoise mountain lake (Blue Moon Valley,
  Lijiang) with a boardwalk, 8 snow-covered glacier with a dark
  meltwater stream, 9 black-and-white portrait of a young woman
  in profile looking upward. Set order (fbids):
  122161095801032634, 122161096461032634, 122161095291032634,
  122161095279032634, 122161096317032634, 122161096035032634,
  122161095825032634, 122161095243032634, 122161095717032634.
- **Fetch note:** the browser reported the 9 viewer-resolution CDN
  URLs in set order and they were downloaded promptly (signed
  URLs expire); all 9 verified at 941×1672/1671 with distinct
  contents matching the reported set order (spot-checked: aquarium
  #1 and B&W portrait #9 render as comparison posters, photo
  above, cracked oil painting below). The catalog now stands at
  **66 prompts, 642 reference images**, with 5 new sample outputs
  for this entry (321 total sample outputs across the six sample
  inputs).
- **Filed as its OWN entry**, not folded into
  `impasto-oil-painting`: that entry is also thick impasto, but
  in a vivid saturated palette as a standalone poster treatment,
  while this style is a comparison poster whose defining feature
  is the aged-paint craquelure crack pattern covering the whole
  painted surface, with the prompt's own title/frame/footer
  instructions.
- **Skipped the same morning, per the set-only rule:** the Nov 6,
  7:56 PM thick-impasto reel
  (https://www.facebook.com/reel/1104869662175365, 92 likes,
  2 comments, 15 shares) is a **repost of the already-archived
  Oct 17 `impasto-oil-painting` set** (`pcb.122157436305032634`,
  same 9 posters — "In Between", "Quiet Corners", "Golden
  Horizon", "Horizon", "Passage", "Stillness", "Open Terrain",
  "Passing Light", "Fetch") — its author's second comment links
  back to that Oct 17 set, and sampled reel frames show only
  that set's posters plus title cards. No new set to file.
  The Nov 4 evening Minimal Abstract Gouache reel
  (https://www.facebook.com/reel/1127275719883796) **still has no
  companion photo set** (feed adjacency and Photos-tab grid
  re-checked Nov 7) — it remains skipped under the set-only rule.

### paper-cut-fairytale — Emerson post (fetched 2026-11-08 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Paper-Cut Fairy Tale · AI 手工剪紙童話風
  ("Photography × Paper Folk Story"), photo set posted **Nov 8,
  2026** (the author's prompt comment is timestamped Nov 8, 2026,
  1:21 AM), the first post newer than the Nov 7
  cracked-palette-knife entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02JLGjt3DkCnPGkeg21MiGaxNyHGXZkNAsZpCk7Rj3QUiCr3u7xxpXttLbDrmVr96wl&id=61580979040009
  — set ID `pcb.122161279155032634`; **110 likes / 7 comments /
  13 shares** (as displayed Nov 8, 2026). The full prompt appears
  identically in the post caption and in the author's first
  comment; `reference/paper-cut-fairytale/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction. Example photos credited to Pexels in the post.
- **Companion reel:** https://www.facebook.com/reel/2158401081427003
  (0:22, music "Soft Deskline · Demeter Lounge"; author's
  prompt comment Nov 8, 2026, 5:38 AM; 61 likes, 1 comment,
  5 shares) — same caption, same prompt in its author comment;
  frame-checked by sampled seeks: frames matched set photos 11
  (lighthouse), 6 (city street), 3 (Notre-Dame), 7 (snowy
  riverside town), 9 (snow-covered canal) and 5 (electricity
  pylons) — **no set-external example**.
- **Images:** exactly **11** (viewer cycle: stepping Next from
  photo 11 returned to photo 1), all 1086×1448 (the highest
  rendition the viewer serves for this set), saved as
  `reference/paper-cut-fairytale/post-01.jpg` …
  `post-11.jpg`. Every poster is a comparison layout: original
  photo on top, handmade paper-cut illustration below, with
  about 70% clean negative space in the lower half. No title
  text is visible on the archived posters. Subjects, in set
  order: 1 bare leafless tree in snow (black-and-white photo),
  2 man leaning on a red VW Beetle, 3 Notre-Dame Cathedral
  on the Seine with autumn trees, 4 children and goats before
  a makeshift shack with laundry hanging, 5 electricity pylons
  in a field under a blue sky, 6 busy city street with yellow
  taxis, 7 snowy riverside town with swans/herons wading,
  8 traditional Japanese street of wooden machiya houses,
  9 snow-covered canal with a small bridge and red flowering
  bushes, 10 spice market stall, 11 lighthouse on a rocky
  point with a stone causeway. Set order (photo-page fbids):
  122161277937032634, 122161277973032634, 122161277637032634,
  122161278453032634, 122161277583032634, 122161278225032634,
  122161277661032634, 122161277907032634, 122161278165032634,
  122161278249032634, 122161277613032634. (Each CDN file's
  internal numeric ID differs by a few digits from its
  photo-page fbid; the downloaded files were verified at
  1086×1448 with distinct contents matching the reported set
  order — spot-checked: tree #1 and lighthouse #11 render as
  comparison posters, photo above, paper-cut below.)
- **Fetch note:** the browser reported the 11 viewer-resolution
  CDN URLs in set order and they were downloaded promptly
  (signed URLs expire). The catalog now stands at **67 prompts,
  653 reference images**, with 5 new sample outputs for this
  entry (326 total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `paper-cut` (Oct 11): that entry is a high-saturation flat
  paper-cut treatment filling the frame, while this style is a
  comparison poster whose lower half is a small paper-cut of
  only the 3–5 most distinctive elements floating in about 70%
  clean negative space, with a children's-storybook feel. It is
  likewise distinct from `paper-carving` (layered relief) and
  `paper-collage-lines` (collage plus hand-drawn lines).
- **Still skipped under the set-only rule:** the Nov 4
  "Minimal Abstract Gouache" reel
  (https://www.facebook.com/reel/1127275719883796) **still has
  no companion photo set** (timeline adjacency and Photos-tab
  re-checked Nov 8) — it remains unfiled.

### rice-paper-ink — Emerson post (fetched 2026-11-09 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Rice Paper Ink Wash · 宣紙水墨風 ("Photography ×
  Traditional Chinese Ink Wash"), photo set posted **Nov 9,
  2026** (the author's prompt comment is timestamped Nov 9,
  2026, 5:16 AM), the first post newer than the Nov 8
  paper-cut-fairytale entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0223PPHntmngmPL4ms2df2xShSHub53xbsVJiebTqUDcYQ7yeigxpxsDuYGCh3km5nl&id=61580979040009
  — set ID `pcb.122161418115032634`; **53 likes / 6 comments /
  7 shares** (as displayed Nov 9, 2026). The full prompt appears
  identically in the post caption and in the author's first
  comment; `reference/rice-paper-ink/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction. Example photos credited to Pexels in the post.
- **Companion reel:** https://www.facebook.com/reel/997591810068582
  (0:19; author's prompt comment Nov 9, 2026, 8:42 AM; 9 likes,
  3 comments, 1 share) — same caption, same prompt in its author
  comment; frame-checked by sampled seeks at 0, 2, 3, 4, 5, 7,
  9, 10, 13, 15, 17, 18 and 19 seconds: all 10 set photos
  appear, each for ~2 seconds with a slow zoom/pan, in shuffled
  order (THE SEA, THE PIANO, THE OFFICE, THE RIVER, THE LAKE,
  THE CAMERA, SPACE LAB, THE MUSIC, LE GRIZZLI, HOI AN) —
  **no set-external example**.
- **Images:** exactly **10** (viewer cycle: stepping Next from
  photo 10 returned to photo 1), all 1086×1448 (the highest
  rendition the viewer serves for this set), saved as
  `reference/rice-paper-ink/post-01.jpg` …
  `post-10.jpg`. Every poster is a comparison layout: original
  color photo on top (labeled "ORIGINAL"), traditional Chinese
  ink-wash reinterpretation below (labeled "REIMAGINED") on
  aged, lightly yellowed rice paper, with a short English title
  centered at the very bottom and, on most posters, a small red
  seal stamp at the bottom right. Subjects with their printed
  titles, in set order: 1 "THE SEA" (woman with flowing red
  fabric on a stormy beach), 2 "THE LAKE" (person with an
  umbrella by a rainy lake), 3 "SPACE LAB" (hexagonal-mirror
  telescope in a cleanroom), 4 "THE PIANO" (hands playing piano
  keys), 5 "THE OFFICE" (woman with binders by grey lockers),
  6 "THE RIVER" (rowboat with a conical-hatted poler),
  7 "HOI AN" (old-town street café with red lanterns),
  8 "LE GRIZZLI" (Paris café with a striped awning),
  9 "THE CAMERA" (cameraman with a Sony video camera),
  10 "THE MUSIC" (hands playing a light-blue acoustic guitar).
  Set order (photo-page fbids): 122161416951032634,
  122161417047032634, 122161417479032634, 122161432671032634,
  122161432725032634, 122161432743032634, 122161417509032634,
  122161417551032634, 122161433199032634, 122161416969032634.
  (Each CDN file's internal numeric ID differs by a few digits
  from its photo-page fbid; the downloaded files were verified
  at 1086×1448 with distinct contents matching the reported set
  order — spot-checked: "THE SEA" #1 and "THE CAMERA" #9 render
  as comparison posters, photo above, ink wash below.)
- **Fetch note:** the browser reported the 10 viewer-resolution
  CDN URLs in set order and they were downloaded promptly
  (signed URLs expire). The catalog now stands at **68 prompts,
  663 reference images**, with 5 new sample outputs for this
  entry (331 total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into `ink-rubbing`
  (Sep 29) or `ink-starved-geometry` (Oct 8): those are
  standalone posters with no comparison layout, while this
  style is a comparison poster whose lower half is a
  traditional Chinese ink wash on aged rice paper, essentially
  monochrome with exactly one vermilion-red accent borrowed
  from the original. It is likewise distinct from
  `black-white-drawing` (monochrome drawing, no rice paper, no
  red accent).
- **Seal discrepancy, noted:** the prompt forbids seals, yet
  most archived posters carry a small red seal stamp at the
  bottom right (all but #9 "THE CAMERA"; #5 and #6 are cropped
  below the fold in the viewer, so theirs is unconfirmed). A
  commenter asked whether the prompt always leaves red
  unprocessed; the author replied at 7:00 AM on Nov 9 that the
  vermilion red is intentional, but that the small seal had not
  been handled — and the post was updated. Photos 4, 5, 6 and 9
  show a later "2h" timestamp in the viewer while the others
  show "4h", consistent with that update; the seal is still
  visible on most posters, so the update did not remove it.
- **Sample note:** the concert-stage sample was regenerated
  once — the first attempt added a small red seal stamp, which
  the source prompt forbids; the replacement is seal-free.
- **Still skipped under the set-only rule:** the Nov 4
  "Minimal Abstract Gouache" reel
  (https://www.facebook.com/reel/1127275719883796) **still has
  no companion photo set** (timeline adjacency and Photos-tab
  re-checked Nov 9 — the post directly below it is the Nov 4
  morning line-art reel followed by that style's photo set, the
  post directly above it is the Nov 5 GIF-animation set; a few
  gouache-style before/after images deeper in the Photos grid
  are older, low-engagement standalone photos, not a Nov 4 set)
  — it remains unfiled.

### watercolor-risograph — Emerson post (fetched 2026-11-10 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Abstract Watercolor × Bold Risograph · 水彩暈染 × 復古印刷
  (the prompt's English header is "ABSTRACT WATERCOLOR × BOLD
  RISOGRAPH EDITORIAL V3.0"), photo set posted **Nov 10, 2026,
  7:04 AM** (marked AI content), the first post newer than the Nov 9
  rice-paper-ink entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0jpsQ1eknWYNQA9mUggEE5GH1vFrRMibTQJG5FdfbEgjFy9RD3eS4BxZGqrs53xhzl&id=61580979040009
  — set ID `pcb.122161605801032634`; **37 reactions / 1 comment /
  4 shares** (as displayed Nov 10, 2026, ~8:55 AM). The full prompt
  appears identically in the post caption and in the author's first
  comment (Nov 10, 2026, 7:05 AM), which opens by asking readers to
  save the post and share finished work in the comments, gives usage
  steps (open ChatGPT; upload a photo; copy the full English prompt
  and paste it in), and links to more of the creator's AI photo work;
  `reference/watercolor-risograph/prompt.md` keeps a structural
  summary plus an English translation of the introduction. Example
  photos credited to Pexels in the post.
- **Companion reel:** https://www.facebook.com/reel/1427722302852848
  (0:20; posted Nov 10, 2026, 7:14 AM; music "Just Go With The Flow ·
  NEZZARA"; 20 reactions, 2 comments, 3 shares) — frame-checked by
  watching it through more than once and sampling seeks at ~2–19s:
  9 of the 10 set photos appear directly (#1 tree, #2 rainy street,
  #4 makeup, #5 food alley, #6 sunset over the sea, #7 Tokyo
  crossing, #8 Paris café street, #9 highway, #10 skier), each shown
  full-frame as the diptych poster. #3 (city bridge cyclist) was not
  directly captured in ~15 sampled frames — its slot, if it has one,
  is a brief window around 6–7s, so it is unconfirmed whether it
  appears briefly or is omitted from the reel. **No set-external
  example** in any frame seen.
- **Images:** exactly **10** (viewer cycle: stepping Next from photo
  10 returned to photo 1, verified twice), all 1086×1448 (the highest
  rendition the viewer serves for this set), saved as
  `reference/watercolor-risograph/post-01.jpg` …
  `post-10.jpg`. Every poster is a vertical 3:4 diptych: the original
  photograph on top, the watercolor/risograph version below, on a
  plain white background. None of the 10 posters has a printed title
  or any text/label on it — the prompt forbids text (only in-scene
  signage inside the original photographs). Subjects, in set order:
  1 lone tree in a field at sunset, 2 couple under an umbrella on a
  wet neon-lit street at night, 3 cyclist on a bridge over a river,
  4 woman in a yellow blazer applying makeup, 5 diners in a
  lantern-lit night food alley, 6 sun setting over a calm sea,
  7 crowded Tokyo street crossing, 8 tree-lined Paris street with
  café terraces, 9 multi-lane highway with a green overpass,
  10 skier/snowboarder with an orange smoke flare. Set order
  (photo-page fbids): 122161602513032634, 122161603233032634,
  122161603845032634, 122161602915032634, 122161603599032634,
  122161603359032634, 122161603929032634, 122161602609032634,
  122161602585032634, 122161603173032634.
- **Fetch note:** the browser reported the 10 viewer-resolution CDN
  URLs in set order and they were downloaded promptly (signed URLs
  expire). The downloaded files were verified at 1086×1448 with
  distinct contents matching the reported set order — spot-checked:
  "tree at sunset" #1 and "skier with orange smoke" #10 render as
  diptych posters, photo above, watercolor version below. The catalog
  now stands at **69 prompts, 673 reference images**, with 5 new
  sample outputs for this entry (336 total sample outputs across the
  six sample inputs).
- **Filed as its OWN entry**, not folded into `blue-red-risograph`
  (Oct 20, two-color risograph with print-misregistration feel,
  standalone posters, no watercolor, no comparison layout) or
  `rice-paper-ink` (Nov 9, monochrome ink wash on aged, yellowed
  rice paper with exactly one vermilion accent — this style
  explicitly forbids aged/yellowed paper and uses 2–4 intensified
  colors drawn from the photo): this style is a comparison poster
  whose lower half is a colorful abstract watercolor with bold
  risograph grain and halftone on pure white, with no poster titles.
- **Sample note:** the book-fair sample was regenerated once — the
  first attempt dissolved the scene into unrecognizable watercolor
  blobs; the replacement keeps the round pink table, book stacks,
  red cloud sign and yellow price sign recognizable.

### naive-risograph — Emerson post (fetched 2026-11-11 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Original Photography × Abstract Naïve Risograph Editorial · 稚拙手繪 × 抽象色塊 × 復古孔版印刷 (the prompt's English header is "ORIGINAL PHOTOGRAPHY × ABSTRACT NAÏVE RISOGRAPH EDITORIAL POSTER"), photo set posted **Nov 11, 2026, 2:23 AM** (marked AI content), the first post newer than the Nov 10 watercolor-risograph entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02HLB3yAG3fksYEZazd2htKxeYtg7681NMndYyVEcKxMDEqSFht87brH7A3vq2qeDql&id=61580979040009
  — set ID `pcb.122161830399032634`; **122 reactions / 2 comments / 32 shares** (as displayed Nov 11, 2026, ~8:50 AM; the count button says 2 comments, but there are 2 top-level comments plus 1 reply). The full prompt appears identically in the post caption and in the author's first comment (Nov 11, 2026, 2:23 AM), which links to the creator's Reels playlist, repeats the coffee-support note, gives the 3-step how-to (pick a clear-subject photo; upload to ChatGPT and paste the instruction; get a 3:4 poster, original on top × illustration below), invites readers to share finished work in the comments, and then repeats a concise version of the same prompt; `reference/naive-risograph/prompt.md` keeps a structural summary plus an English translation of the introduction. Example photos credited to Pexels in the post. One reader (Hsu Josephine, 7:25 AM) shared a finished illustration in the comments ("唯妙唯肖"); Emerson replied at 7:57 AM.
- **Companion reel:** https://www.facebook.com/reel/1473516434703646 (0:20; posted Nov 11, 2026, 2:43 AM; music "Lana Del Ray · enjoy every moment, always smile"; ~73–74 reactions, 3 comments, 10 shares) — frame-checked by watching it through and scrubbing: all 10 set photos appear (vendor opening, bed woman, cat, shopfront, café table, crates, photographer, woman at dining table, TV/radios, SUV closing). **No set-external example** in any frame seen.
- **Images:** exactly **10** (viewer cycle: stepping Next from photo 10 returned to photo 1, verified twice), all 1086×1448 (the highest rendition the viewer serves for this set), saved as `reference/naive-risograph/post-01.jpg` … `post-10.jpg`. Every poster is a vertical 3:4 diptych: the original photograph on top, the naïve risograph illustration below, on a cream ground. None of the 10 posters has a printed title or any text/label on it — the prompt forbids text (only in-scene signage inside the original photographs). Subjects, in set order: 1 street vendor pushing a blue fruit cart, 2 woman with a laptop lying on a bed, 3 black cat asleep on a teal sofa, 4 old shopfront with a red vending machine, 5 café table by a window, 6 stacks of wooden and black plastic crates, 7 bearded man photographing on a coastal cliff, 8 young woman with dreadlocks at a dining table, 9 vintage red TV and old radios, 10 off-road SUV tipped into icy water. Set order (photo-page fbids): 122161826103032634, 122161825557032634, 122161825893032634, 122161826127032634, 122161825587032634, 122161826157032634, 122161825581032634, 122161825857032634, 122161825833032634, 122161826313032634.
- **Fetch note:** the browser reported the 10 viewer-resolution CDN URLs in set order and they were downloaded promptly (signed URLs expire). The downloaded files were verified at 1086×1448 with distinct contents (distinct md5s) matching the reported set order — spot-checked: "street vendor with blue fruit cart" #1 and "SUV in icy water" #10 render as diptych posters, photo above, naïve risograph illustration below on cream. The catalog now stands at **70 prompts, 683 reference images**, with 5 new sample outputs for this entry (341 total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into `blue-red-risograph` (Oct 20, two-color risograph with print-misregistration feel, standalone posters with no hand-drawn crayon work and no comparison layout) or `watercolor-risograph` (Nov 10, abstract watercolor washes with halftone on pure white — no crayon linework, no cream ground, no naïve hand-drawn register): this style is a comparison poster whose lower half is a deliberately clumsy crayon drawing with flat colour blocks, wobbly outlines and risograph misregistration on a cream ground, with no poster titles.

### poetry-of-moments — Emerson post (fetched 2026-11-12 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Poetry of Moments — photography × vintage geometric illustration comparison poster, photo set posted **Nov 12, 2026, 5:46 AM**, the first post newer than the Nov 11 naive-risograph entry. Caught by the daily-update routine. **The style has no Chinese title:** the caption and the author's first comment were read in full — the style is named only in English, "Poetry of Moments", in the prompt's opening line in both places. The nearest Chinese descriptions are "一種很舒服的照片轉換風格" (a very comfortable photo-transformation style) and "復古藝術海報" (retro art poster); no Chinese name was coined for the archive.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02PMRocXYQSBy6KG1BDDcxVZGWWgZXwpz6EkRHnD2AWafg21cp2ZZk77zJeCVDPQdwl&id=61580979040009
  — set ID `pcb.122162047929032634`; **47 likes / 2 comments / 7 shares** (as displayed Nov 12, 2026, ~8:57 AM). The full English prompt appears identically in the post caption and in the author's first comment (Nov 12, 2026, 5:48 AM); `reference/poetry-of-moments/prompt.md` keeps a structural summary plus an English translation of the introduction. The introduction's third line reads "保留照片原本的真實候，" — with 候, apparently a typo for 感; translated as "sense of reality" and noted in prompt.md.
- **Companion reel:** https://www.facebook.com/reel/1116834031225022 (0:18; posted Nov 12, 2026, 5:53 AM; music "Sunkissed Echo · soonflow"; 15 likes, 1 comment, 4 shares) — frame-checked by sampling ~15 frames across multiple loops: 8 of the 9 set photos appear (City Lights, Harbor Work, Street Play, Urban Skate, Sunset Lighthouse, Joyful Moment, Rail Journey, Valley Patchwork). Ski Freedom was not observed in the frames sampled. **No set-external example** in any frame seen. The reel and the set are one style, de-duplicated.
- **Images:** exactly **9** (viewer cycle: stepping Next from photo 9 returned to photo 1), all 1086×1448 (the highest rendition the viewer serves for this set), saved as `reference/poetry-of-moments/post-01.jpg` … `post-09.jpg`. Every poster is a vertical 3:4 diptych: the original photograph on top, the vintage geometric illustration below, with a single serif English title in the lower half. Subjects with their printed titles, in set order: 1 "Ski Freedom" (skier in red pants/turquoise jacket), 2 "City Lights" (Times Square at night), 3 "Street Play" (girl playing hopscotch), 4 "Urban Skate" (skateboarder under a highway overpass), 5 "Harbor Work" (man pushing a cart of red crates at a fishing harbour), 6 "Valley Patchwork" (aerial patchwork fields), 7 "Joyful Moment" (woman blowing confetti), 8 "Rail Journey" (green/cream coastal train, cherry blossom, Mt Fuji), 9 "Sunset Lighthouse" (white lighthouse with red roof at sunset). Set order (photo-page fbids): 122162046207032634, 122162046171032634, 122162045715032634, 122162046189032634, 122162045691032634, 122162045739032634, 122162045613032634, 122162045655032634, 122162045643032634.
- **Fetch note:** the browser reported the 9 viewer-resolution CDN URLs in set order and they were downloaded promptly (signed URLs expire). The downloaded files were verified at 1086×1448 with distinct contents matching the reported set order — spot-checked: "Ski Freedom" #1 and "Rail Journey" #8 render as diptych posters, photo above, geometric illustration below with serif title. The catalog now stands at **71 prompts, 692 reference images**, with 5 new sample outputs for this entry (346 total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into `naive-risograph` (Nov 11, crayon colour blocks with wobbly outlines on a cream ground, no titles) or `watercolor-risograph` (Nov 10, abstract watercolor washes with halftone on pure white, no titles): this style is a comparison poster whose lower half is a restrained vintage geometric illustration built from circles, arcs and soft shapes in 3–5 muted retro colours on warm ivory paper, and the only branch of the comparison-poster family so far whose posters carry a printed serif title. The Nov 11 2:43 AM video is the naive-risograph companion reel (identical caption), de-duplicated, not a new style.

### picasso-cubist — Emerson post (fetched 2026-11-13 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Picasso Cubist — Original Photography × Expressive Cubist Modern Art · 畢卡索 / 立體派, photo set posted **Nov 13, 2026, 12:39 AM** (marked AI content), the first post newer than the Nov 12 poetry-of-moments entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02xdVuMWcVM8EndfuuwqfN9QzyHFrzTraGfyad7h9a2qnUgmiTtUB4LUGoYPqNKiizl&id=61580979040009
  — set ID `pcb.122162189991032634`; **43 reactions / 3 comments / 8 shares** (as displayed Nov 13, 2026, ~9:00 AM). The full English prompt appears identically in the post caption and in the author's pinned first comment (Nov 13, 2026, 12:39 AM), which calls it "完整英文指令" (complete English prompt); `reference/picasso-cubist/prompt.md` keeps a structural summary plus an English translation of the introduction. Example photos credited to Pexels in the post.
- **Companion reel:** https://www.facebook.com/reel/1780720676346878 (~0:18; posted Nov 13, 2026, 12:44 AM; music "Sunkissed Echo · soonflow"; 38 reactions, 3 comments, 0 shares) — frame-checked by scrubbing the whole reel and sampling every ~2-second slot: all 9 set posters appear (in shuffled order — vendor, guard, raindrops, street/harbour, two people, scooter, neon alley, concert hall, desert dunes), each full-screen with a slow Ken Burns zoom/pan. **No set-external example** in any frame seen. The reel and the set are one style, de-duplicated.
- **Images:** exactly **9** (viewer cycle: stepping Next from photo 9 returned to photo 1), all 1086×1448 (the highest rendition the viewer serves for this set), saved as `reference/picasso-cubist/post-01.jpg` … `post-09.jpg`. Every poster is a vertical 3:4 diptych: the original photograph on top, the expressive Cubist redraw below, with no printed poster title or title bar — only signage already visible inside the original photographs. Subjects, in set order: 1 steep city street descending to a harbour with boats ("Pizzeria Italia" and "P" signs), 2 soldier in ceremonial dress marching with a rifle before a colonnaded stone mausoleum, crowd on the steps (Facebook's alt text calls this "Brandenburg Gate", which does not match the building shown), 3 raindrops splashing on a wet window sill, 4 street-food vendor under a yellow awning on a Taiwan street, 5 two people sitting on a step looking at phones (wall clock ~5:30), 6 turquoise vintage Vespa-style scooter against a peeling turquoise wall (plate "KUC 4662"), 7 neon-lit rainy alley at night, 8 concert-hall interior with pipe organ, 9 desert sand dunes at sunset with a lone tree. Set order (photo-page fbids): 122162189115032634, 122162188563032634, 122162188539032634, 122162189091032634, 122162188803032634, 122162189073032634, 122162188845032634, 122162188815032634, 122162188587032634.
- **Fetch note:** the browser reported the 9 viewer-resolution CDN URLs in set order and they were downloaded promptly (signed URLs expire). The downloaded files were verified at 1086×1448 with distinct contents (distinct md5s) matching the reported set order — spot-checked: "steep street to harbour" #1, "guard before mausoleum" #2 and "desert dunes" #9 render as diptych posters, photo above, expressive Cubist redraw below. The catalog now stands at **72 prompts, 701 reference images**, with 5 new sample outputs for this entry (351 total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into `poetry-of-moments` (Nov 12, restrained vintage geometric illustration with a printed serif title) or `naive-risograph` (Nov 11, clumsy crayon colour blocks on a cream ground, no titles): this style is a comparison poster whose lower half is a hand-painted Cubist reinterpretation in Picasso's modernist language — 5–12 large structural masses, bold colour blocking, strong black hand-painted contours, matte pigments, and an explicit ban on fragmenting the picture into a mosaic — and it carries no poster titles.

### three-color-linocut — Emerson post (fetched 2026-11-14 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Three-Color Reduction Linocut — Original Photography × Three-Color Reduction Linocut · 三色減版版畫, photo set posted **Nov 14, 2026, 12:18 AM** (author comment timestamp), the first post newer than the Nov 13 picasso-cubist entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02UYdYFxP2ZJrmxLEdmjRkcZceeTfLbzb33L3NmfC71sJNDN8mZmEhARTwSab3Q6Cnl&id=61580979040009
  — set ID `pcb.122162479617032634`; **38 reactions / 3 comments / 9 shares** (as displayed Nov 14, 2026, ~8:50 AM). The full English prompt appears identically in the post caption (after "prompt：") and in the author's own comment ("喜歡這次的復古插畫風格嗎？ 完整GPT指令分享在下方，直接複製指令、上傳照片，就能試試看！"); `reference/three-color-linocut/prompt.md` keeps a structural summary plus an English translation of the introduction. Example photos credited to Pexels in the post.
- **Companion reel:** none found for this style as of Nov 14, 2026, ~8:51 AM — the profile's Reels tab newest reel is the Picasso Cubist reel, not a linocut reel, so there are no reel frames to check. A linocut reel could still appear later today.
- **Images:** exactly **11** (viewer cycle: stepping Next from photo 11 returned to photo 1), all 1122×1402 (the highest rendition the viewer serves for this set), saved as `reference/three-color-linocut/post-01.jpg` … `post-11.jpg`. Every poster is a vertical 4:5 diptych: the original photograph on top, the three-color linocut reinterpretation below, with the city name in small uppercase sans-serif at the upper-left of the lower artwork when the city is confidently identifiable (AMSTERDAM on #7, SYDNEY on #11). Subjects, in set order: 1 rocky breakwater / jetty leading into a calm sea, 2 dam / hydroelectric spillway seen from above, 3 two street cleaners in blue uniforms with a green cart on a wet street, 4 woman vendor at a market meat stall, 5 harbor / shipyard with the blue ship "HEPHAESTUS" and cranes, 6 train roundhouse / locomotive depot with orange locomotives (R20), bays 3–6, 7 Amsterdam canal in autumn with boats ("AMSTERDAM"), 8 power plant with two cooling towers beside a river, 9 ancient stone aqueduct / viaduct with arches over a river, 10 street cleaner in orange seen from above sweeping leaves, 11 Sydney Opera House at night ("SYDNEY"). Set order (photo-page fbids): 122162477373032634, 122162476911032634, 122162478573032634, 122162478333032634, 122162477511032634, 122162476887032634, 122162478099032634, 122162476851032634, 122162477601032634, 122162478231032634, 122162477859032634.
- **Fetch note:** the browser downloaded the 11 set images in set order at viewer resolution (signed CDN URLs, fetched promptly) and they were copied into the repo folder, verified at 1122×1402 with distinct contents (distinct md5s) matching the reported set order — spot-checked: breakwater #1, Amsterdam canal #7 and Sydney Opera House #11 render as diptych posters, photo above, three-color linocut below. **Caption-version note:** the post was observed in two versions during the fetch morning — a shorter caption and prompt at ~8:45 AM, and a longer, more detailed caption and prompt at ~9:04 AM (the post appears to have been edited, or Facebook served a different version). This entry follows the longer version seen at 9:04 AM. The catalog now stands at **73 prompts, 712 reference images**, with 5 new sample outputs for this entry (356 total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into `woodcut-print` (Sep 12, a limited-colour woodcut on warm paper with printed poster titles) or `blue-red-risograph` (a two-colour print with misregistration on ivory): this style is a 4:5 comparison poster whose lower half rebuilds the scene in exactly three photo-derived inks (dark / midtone / accent) on pure-white archival paper, with carved edges, white cut marks, misregistration and print grain, and a strict no-fourth-ink rule — and it names the city only when confidently identifiable.
- **Same-morning dedup note:** the Nov 13 evening follower-shoutout post ("最新追蹤者大點名！很高興你們能加入！", https://www.facebook.com/permalink.php?story_fbid=pfbid02Kau9VTbaSmn3ovGbQG8UpuScq2Snf56mYY6ENf6CdGKGEEXrNAmjpWco268trN8vl&id=61580979040009) is a text + single-image post, not a prompt style — its one image is a linocut-style puddle-reflection illustration ("AFTER THE RAIN — SAME CITY DIFFERENT PERSPECTIVE — A SMALL PUDDLE HOLDS ANOTHER WORLD — No. 12"), no prompt is given, and it has no photo set, so it is skipped under the set-only rule, not filed.

### crayon-hand-drawn — Emerson post (fetched 2026-11-15 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Gemini Hand-Drawn · Gemini 手繪風格 — crayon ×
  colored-pencil hand-drawn comparison poster, photo set posted
  **Nov 15, 2026** (the author's pinned comment is timestamped
  Nov 15, 2026, 5:14 AM), the first post newer than the Nov 14
  three-color-linocut entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0P4HUHdsFdYxyFXYsK5B1Z8dp5PjyF8snix3xxZkgAkydSzMbHeNgb2NzLtDan5JVl&id=61580979040009
  — set ID `pcb.122162632287032634`; **69 reactions / 2 comments /
  15 shares** (as displayed Nov 15, 2026, ~8:56 AM; the counts were
  still rising through the morning, from 51 reactions / 7 shares at
  ~8:45 AM). Example photos credited to Pexels in the post.
- **No copyable prompt text exists for this style — a first for the
  catalog.** The caption says so directly ("這次沒有⋯⋯（請看置頂留
  言）" — "there isn't one this time… see the pinned comment"),
  and the pinned comment points to a shared Gemini Gem instead:
  https://share.gemini.google/tkdT69uaEfU8 — titled "蠟筆繪本風格
  對比圖生成器" (Crayon Picture-Book Style Comparison Image
  Generator), published Nov 15, 2026, 5:17 AM (a second share link,
  https://share.gemini.google/KSzzHsZnJa8c, was also listed on the
  Gem's share page). The Gem's instruction text is not shown on the
  share preview (it requires continuing the chat), so the prompt
  itself is not readable from the post. The pinned comment's
  3 steps: open the Gemini share link, upload a photo and type "1",
  and Gemini generates the top-bottom comparison hand-drawn
  illustration; readers are invited to come back and share finished
  work in the comments. `reference/crayon-hand-drawn/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/2059524848099927
  (Nov 15, 2026, 0:14; music "E:um · 이런 여유 너무 좋고";
  author's prompt comment timestamped Nov 15, 2026, 5:57 AM;
  41 reactions, 3 comments, 5 shares) — same title and caption as
  the set; frame-checked: the observed frames show set photos 1
  (blue alley) and 3 (woman before concrete building) — **no
  set-external example** was observed.
- **Images:** exactly **9** (viewer cycle: stepping Next from photo
  9 returned to photo 1), all 765×1024 (the highest rendition the
  viewer serves for this set), saved as
  `reference/crayon-hand-drawn/post-01.jpg` … `post-09.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, labelled "ORIGINAL", and the crayon ×
  colored-pencil hand-drawn version below, labelled "STYLIZED".
  Subjects, in set order: 1 blue-painted alley / street with rugs
  (Chefchaouen-style), 2 snowy landscape with a small red-roofed
  church, 3 woman crouching before an angular concrete building,
  4 portrait of a young woman with long dark hair outdoors,
  5 woman in a red tank top on a tennis / sports court,
  6 traditional Japanese wooden house / veranda with garden,
  7 restaurant corridor with Chinese calligraphy ceiling panels,
  8 snow-capped mountain range, 9 motorcyclist on a red Honda
  sport bike on a desert / rocky road. Set order (photo-page
  fbids): 122162630523032634, 122162630229032634,
  122162630055032634, 122162629581032634, 122162629905032634,
  122162630823032634, 122162630673032634, 122162629743032634,
  122162630385032634. (Each CDN file's internal numeric ID differs
  by a few digits from its photo-page fbid; the downloaded files
  were verified at 765×1024 with distinct contents matching the
  reported set order — spot-checked: blue alley #1 and
  motorcyclist #9 render as comparison posters, photo above
  labelled ORIGINAL, crayon drawing below labelled STYLIZED.)
- **Fetch note:** the browser reported the 9 viewer-resolution CDN
  URLs in set order and they were downloaded promptly (signed URLs
  expire). The catalog now stands at **74 prompts, 721 reference
  images**, with 5 new sample outputs for this entry (361 total
  sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into `naive-risograph`
  (Nov 11, clumsy crayon colour blocks too, but a naïve risograph
  editorial on a cream ground with misregistration and no
  half-labels), `japanese-hand-drawn` (manga ink with dry-brush and
  halftone dots), `hand-drawn-feel` (editorial cartoon with clean
  black outlines and cel shading) or `black-white-drawing`
  (playful marker/brush illustration in pure black on pure white):
  this style is a comparison poster whose lower half is a loose
  childhood crayon and colored-pencil drawing with rough lines,
  casual colours and visible paper grain, labelled "ORIGINAL" above
  and "STYLIZED" below — and it is the catalog's first entry whose
  prompt is delivered as a shared Gemini Gem rather than as
  copyable text in the caption or comments.
- **Sample note:** the book-fair and concert-stage samples keep
  the in-scene signage already in the original photos (book titles
  and the "YOUNG ADULT" sign; a small sign in the crowd) — no
  title text was added.

### minimalist-fine-line — Emerson post (fetched 2026-11-16 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Original Photography × Minimalist Fine-Line Illustration
  · 原始攝影 × 極簡細線插畫, photo set posted **Nov 16, 2026,
  07:01 AM**, the first post newer than the Nov 15 crayon-hand-drawn
  entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid09iRW3EjYisn7aw19a7QdPXhXWAmDEP14MYf22tZci357s4BoxxZGxgkunrnSjRval&id=61580979040009
  — set ID `pcb.122162810613032634`. The full prompt is in the
  author's first comment, which also gives 3 steps (upload a
  favourite photo; copy the English prompt into an AI image-editing
  tool; check the subject outline matches the original) and a tip
  (prefer a clear main subject; reduce background lines if too
  complex). Example photos credited to Pexels in the post.
  `reference/minimalist-fine-line/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/941052982279304
  (0:20, posted Nov 16, 2026, 07:27 AM) — frame-checked at every
  second: every frame is one of the 10 set posters (the reel order
  swaps #4/#5 and #9/#10 relative to the photo viewer's set order) —
  **no set-external example**.
- **Images:** exactly **10** (viewer cycle: stepping Next from photo
  10 returned to photo 1), all 1086×1448 (the highest rendition the
  viewer serves for this set), saved as
  `reference/minimalist-fine-line/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, the fine-line illustration below on a warm cream
  ground, with no printed poster title or text. Subjects, in set
  order: 1 white church on a grassy hill by the water, 2 green
  vintage Butterfly sewing machine, 3 tan dog with paws on a ledge,
  eyes closed in profile, 4 woman in a checkered shirt writing /
  drawing in a notebook, 5 man playing violin on a train, woman in a
  red beret listening, 6 dog leaning out of an open window of a cream
  house, 7 coin-operated binocular viewer by a lake, 8 hands playing
  a brown ukulele / guitar, 9 "SAVONS SUPERFINS Flower Perfume" soap
  dispenser and jar on a green shelf with plants, 10 barber scissors
  / hairdressing tools in a wooden stand. Set order (photo-page
  fbids): 122162808861032634, 122162809305032634,
  122162808759032634, 122162809371032634, 122162809545032634,
  122162809383032634, 122162808813032634, 122162808807032634,
  122162808933032634, 122162808903032634. (The downloaded files were
  verified at 1086×1448 with distinct md5s, and a contact sheet
  confirmed each file's subject matches the reported set order.)
- **Filed as its OWN entry**, not folded into `fine-line-poster`
  (Oct 5, fragile broken fine lines, a tiny 10–25% subject in vast
  warm-white space, and one handwritten phrase per poster),
  `one-line-contour` (Oct 9, minimal continuous contours with exactly
  one spot colour and the subject occupying about half the panel),
  `minimalist-simplification` (Nov 6, flat-vector illustration in up
  to four colours with the subject at 55–65% of the lower panel) or
  `comparison-poster` (Aug 31, the family's original entry, whose
  lower halves are fuller illustrations rather than single-subject
  line drawings): this one is a photo-top / fine-line-illustration-
  bottom comparison poster with at least 50% negative space
  (ideally 55–70%), a compact 25–40% subject drawn in precise thin
  black/charcoal contours in a Scandinavian editorial /
  architectural-drafting aesthetic, and up to two restrained accent
  colours — with no poster titles.
- **Sample note:** the five sample outputs are full-frame fine-line
  illustration treatments (per the repo's standing sample rule),
  not split posters; no title text was added.

### retro-geometric-art — Emerson post (fetched 2026-11-17 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Original Photography × Bauhaus Geometric Art
  · 原始攝影 × 復古幾何藝術, photo set posted **Nov 17, 2026,
  about 02:39 AM**, the first post newer than the Nov 16
  minimalist-fine-line entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0o1f64vAThvemBoLgcCsbRNatxu9sS92kJtUreRHEc2tv2tr95RwSFo58mA74ad7El&id=61580979040009
  — set ID `pcb.122163077913032634`. The full prompt is in the post
  body (under "✨GPT指令：") and again, in a near-identical shorter
  form, in the author's first comment, which also gives 3 steps
  (upload a favourite photo; copy the English prompt into ChatGPT;
  generate a 3:4 vertical top-bottom comparison poster) and invites
  readers to share their generated work in the comments. Example
  photos credited to Pexels in the post.
  `reference/retro-geometric-art/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1906781786953564
  (0:22, posted Nov 17, 2026, about 02:54 AM) — frame-checked at
  every second: all 10 set posters appear (shuffled order — diver,
  man, butterfly, chess, aerial, book, drinks, mountains, concert
  hall, interior) plus **one set-external example**: a fencer poster
  at ~12–14s (top: a fencer with long hair tied back, white fencing
  jacket, foil in hand, mask under the arm, dark background with a
  white pendant lamp; bottom: the same fencer in profile, ponytail
  visible, with a yellow sun, blue semicircle and black/yellow/cream
  blocks, foil held horizontally). The reel offers no download, so
  the fencer poster is noted, not archived as an image.
- **Images:** exactly **10** (viewer cycle: stepping Next from photo
  10 returned to photo 1), nine at 1086×1448 and photo 5 at
  1200×1600 (the highest renditions the viewer serves for this set);
  photo 10 is landscape, 1448×1086. Saved as
  `reference/retro-geometric-art/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, the Bauhaus geometric art below, with no printed
  poster title or text. Subjects, in set order: 1 elderly man in a
  flat cap sitting on a bench, 2 freediver over a coral reef,
  3 blue butterfly on white yarrow, 4 woman on aerial silks,
  5 curved interior hall/atrium, 6 chess pieces (knight centre),
  7 open book with pages folded into a heart, 8 four colourful
  cocktails, 9 snowy mountains with solar panels, 10 wavy-roof
  concert hall at dusk. Set order (photo-page fbids):
  122163075969032634, 122163076557032634, 122163076485032634,
  122163075981032634, 122163076743032634, 122163076227032634,
  122163076239032634, 122163076191032634, 122163076515032634,
  122163076707032634. (The downloaded files were verified at the
  sizes above with distinct md5s, and a contact sheet confirmed each
  file's subject matches the reported set order.)
- **Filed as its OWN entry**, not folded into `geometric-poster`
  (Aug 19, a flat geometric reinterpretation paired with the photo as
  an exhibition poster with a title and year, not a 50/50 Bauhaus
  comparison with grain) or `minimalist-fine-line` (Nov 16, the same
  3:4 comparison-poster frame, but a precise thin-contour line drawing
  of one subject on a cream ground with at least 50% negative space,
  rather than a bold flat-colour geometric rebuild): this one is a
  photo-top / Bauhaus-geometric-bottom comparison poster whose lower
  half rebuilds the scene from circles, triangles and rectangles in
  two representative colours plus black/white/ivory accents, with
  vintage film grain and no poster titles.
- **Sample note:** the five sample outputs are full-frame Bauhaus
  geometric-art treatments (per the repo's standing sample rule),
  not split posters; no title text was added.

### deadpan-chibi-doodle — Emerson post (fetched 2026-11-18 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Original Photography × Relaxed Hand-Drawn Chibi
  Illustration · 厭世手繪風格 · 死魚眼小人 ("world-weary hand-drawn
  style" / "dead-fish-eye little person"), photo set posted **Nov 18,
  2026, 04:46 AM**, the first post newer than the Nov 17
  retro-geometric-art entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0wWrJFQBn4bQZ6wobZhgbQdWq9SjNKDchZmcajgWtEc1A8sVvoTCLnpbotggvwRbpl&id=61580979040009
  — set ID `pcb.122163252591032634`. The full prompt is in the post
  body (under "prompt：") and again, in identical form, in the
  author's first comment (under "GPT指令"), which opens "😑 今天不想營業，
  但還是要可愛！" ("Not open for business today, but still cute!") and
  links to the creator's Reels playlist. The post gives 3 steps
  (pick a favourite photo — selfies and everyday photos all work;
  upload to ChatGPT; copy the prompt to make a top-bottom comparison
  hand-drawn poster) and a tip: if the character comes out too lively,
  ask the AI to make the eyes lazier and the figure smaller. Example
  photos credited to Pexels in the post.
  `reference/deadpan-chibi-doodle/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Caption-edit note:** the author edited the caption on the morning
  of Nov 18. An earlier version recorded at about 08:50 AM was
  shorter and carried hashtags (#AI繪圖 #照片轉手繪 #死魚眼 #厭世手繪
  #GPT指令 #Emersonpost #AI創作 #生活照轉換 #療癒插畫 #AI藝術); the
  version archived here, read at 09:20 AM, is longer and has no
  hashtags. Both versions share the same opening line ("這種小小的
  厭世手繪風格，越看越上癮") and the same full prompt.
- **Companion reel:** https://www.facebook.com/reel/1139236042036977
  (0:20, posted Nov 18, 2026, about 04:51 AM; music "Happy Food
  Groove · Bunnyvibes official"; 83 reactions, 3 comments, 12 shares
  on its page) — frame-checked at 0:00, 0:02, 0:04, ~0:06, 0:07, 0:11
  and 0:18 plus free-play samples: every frame duplicates a set image,
  in set order at roughly 1.5 s per poster, with the final yoga poster
  held to the end. No set-external example. The reel offers no
  download, so nothing extra was archived from it.
- **Images:** exactly **10** (viewer cycle: stepping Next from photo
  10 returned to photo 1), all 1086×1448 (the highest rendition the
  viewer serves for this set); saved as
  `reference/deadpan-chibi-doodle/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, a tiny deadpan chibi doodle below on a clean
  near-white ground, with no printed poster title or text. Subjects,
  in set order: 1 woman asleep at a café table, 2 delivery man
  leaning on a wall with a yellow bag, 3 grumpy white cat in a
  cardboard box, 4 woman on a sofa holding a photo frame, 5 bearded
  man wrapped in a green blanket gaming on a yellow sofa, 6 corgi
  lying on a rock by a stream, 7 woman with glasses asleep on a stack
  of books, 8 woman reading a newspaper on a city street, 9 capybara
  by a pool, 10 woman in a lavender top doing a yoga warrior pose on
  a pink mat by a bright window. Set order (photo-page fbids):
  122163251007032634, 122163251481032634, 122163251247032634,
  122163251337032634, 122163251547032634, 122163251019032634,
  122163251787032634, 122163251523032634, 122163251055032634,
  122163251307032634. (The downloaded files were verified at the
  sizes above with distinct md5s, and a contact sheet confirmed each
  file's subject matches the reported set order. Note: the download
  filenames carry slightly different middle segments from these
  photo-page fbids — e.g. photo 1's file is
  `…_122163251037032634_…` vs photo-page fbid 122163251007032634 —
  the file segments look like CDN image IDs, not the photo-page
  fbids recorded here.)
- **Filed as its OWN entry**, not folded into `notebook-hand-drawn`
  (Oct 22, full-scene sketchbook drawings filling the frame) or
  `crayon-hand-drawn` (Nov 15, crayon × coloured-pencil full-frame
  treatment): this one is a comparison poster whose lower half is a
  tiny 2–3-head-tall hand-drawn chibi with half-lidded "dead fish
  eyes" and a bored expression, drawn small in 60–75% clean
  near-white negative space — a deadpan register neither of those
  has.
- **Sample note:** the five sample outputs are full-frame deadpan
  chibi-doodle treatments (per the repo's standing sample rule),
  not split posters; no title text was added.
- **Duplicate check (same morning):** the Nov 18 ~3:10 AM reel
  https://www.facebook.com/reel/1157235173438055 (music "happiness
  is free · Lana Del Ray", sunset × watercolour) is a new reel for
  the already-archived Nov 10 `watercolor-risograph` style — its
  author comment links to the original Nov 10 set
  `pcb.122161605801032634` ("ABSTRACT WATERCOLOR × BOLD RISOGRAPH
  EDITORIAL V3.0"), and the Photos tab shows no separate Nov 18
  watercolour set. Not a new entry; nothing downloaded from it.
  Feed sequence confirmed three times on Nov 18: A-reel ~04:51,
  A-set ~04:46, B-reel ~03:10, then the Nov 17 Bauhaus reel — no
  other Nov 18 post in between.

### deadpan-chibi-group — Emerson post (fetched 2026-11-19 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Original Photography × Relaxed Hand-Drawn Chibi
  Illustration (multi-person) · 厭世手繪風格 · 死魚眼Q版（多人合照）,
  photo set posted **Nov 19, 2026, 03:37 AM**, the first post newer
  than the Nov 18 deadpan-chibi-doodle entry. Caught by the
  daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02RRLxrAzrLnzgZrpW4THKcb9tSVhuasbrtVZAakDGky8Q1Ejwsk45G2HvmA8nk45Jl&id=61580979040009
  — set ID `pcb.122163402273032634`; entry photo
  https://www.facebook.com/photo/?fbid=122163399975032634&set=pcb.122163402273032634.
  The full prompt is in the post body (under "prompt：") and again, in
  identical form, in the author's first comment ("GPT指令在下方，這次
  連多人合照也能一起玩！" — "The GPT prompt is below — this time even
  group photos can join in!"). The post gives 3 steps (upload a
  multi-person photo; copy the GPT prompt below and paste it into
  GPT; everyone zones out together) and a tip: check person count,
  faces and positions afterwards and ask the AI to fine-tune if
  needed. Example photos credited to Pexels in the post. Observed at
  fetch time: 135 reactions, 11 comments, 20 shares.
  `reference/deadpan-chibi-group/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/29227265543598466
  (0:26, posted Nov 19, 2026, about 03:48 AM; music "Bakery Food ·
  Bunnyvibes official"; 56 reactions, 6 comments, 12 shares on its
  page) — frame-checked at about 0, 2, 4, 5, 6, 8, 10, 12, 14, 15, 16,
  17, 18, 20, 22, 24 and 25 seconds: every frame duplicates a set
  image, shuffled, about 2 seconds per poster (slow zoom/pan crops
  the top/bottom in the reel, but the subject is the same). All 13
  set photos are accounted for. No set-external example. The reel
  offers no download, so nothing extra was archived from it.
- **Images:** exactly **13** (viewer cycle: stepping Next from photo
  13 returned to photo 1; the feed's "+9 remaining items" label
  suggested 14 — the cycle is authoritative), all 1086×1448 (the
  highest rendition the viewer serves for this set); saved as
  `reference/deadpan-chibi-group/post-01.jpg` … `post-13.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, tiny deadpan chibi doodles below on a clean
  near-white ground, with no printed poster title or text. Subjects,
  in set order: 1 rooftop group selfie (8 people), 2 couple gaming
  on a sofa, 3 family breakfast (mother scolding daughter on a
  laptop), 4 grandfather and young boy brushing teeth, 5 couple on a
  train/ferry holding overhead straps, 6 couple cooking/serving hot
  pot, 7 two women making music (hairdryer microphone + guitar),
  8 couple making a bed, 9 mother and young son waiting at an
  airport, 10 couple grocery shopping, 11 group of 4 friends taking
  a café selfie, 12 couple face-to-face on a street, 13 couple on a
  sofa (woman applying a face mask to the man). Set order
  (photo-page fbids): 122163399975032634, 122163400665032634,
  122163400251032634, 122163400851032634, 122163400449032634,
  122163399987032634, 122163400275032634, 122163400761032634,
  122163400557032634, 122163399957032634, 122163401115032634,
  122163400935032634, 122163400173032634. (The downloaded files were
  verified at 1086×1448 with distinct md5s, and spot-checked images
  confirmed each file's subject matches the reported set order. Note:
  as with the Nov 18 deadpan set, the download filenames carry
  slightly different middle segments from these photo-page fbids —
  the file segments look like CDN image IDs, not the photo-page
  fbids recorded here.)
- **Filed as its OWN entry**, not folded into
  `deadpan-chibi-doodle` (Nov 18): a new post, a new set, and a
  materially different prompt — this one auto-detects every person
  and visible pet in a group photo and preserves subject count,
  left-to-right order, relative heights and interactions, with
  60–70% clean negative space (vs 60–75% in the single-person
  prompt).
- **Sample note:** the five sample outputs are full-frame deadpan
  chibi-group treatments (per the repo's standing sample rule),
  not split posters; no title text was added. The concert-stage
  sample shows the multi-person aspect best (three chibi
  performers in order with a doodled crowd).
- **Not new:** the Nov 18 ~3:10 AM "Sunset × watercolor" reel is a
  re-share of the already-archived Nov 10 `watercolor-risograph`
  set (its first comment links to the original Nov 10 post
  `pcb.122161605801032634`, "ABSTRACT WATERCOLOR × BOLD RISOGRAPH
  EDITORIAL V3.0") — already recorded in the deadpan-chibi-doodle
  entry above; nothing downloaded from it.

### deadpan-film-strip — Emerson post (fetched 2026-11-20 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Original Photography × Deadpan Chibi Film Strip ·
  厭世手繪風格 · 死魚眼Q版 · 萬物擬人化 · 復古底片, photo set
  posted **Nov 20, 2026, about 04:50 AM**, the first post newer
  than the Nov 19 deadpan-chibi-group entry. Caught by the
  daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid01HASpE5cz6hyo1JzNXJfW7AiD6nZsmwKvJZLAPibSCCPTsATpAxpAiaumevscCsCl&id=61580979040009
  — set ID `pcb.122163608379032634`; entry photo
  https://www.facebook.com/photo/?fbid=122163606453032634&set=pcb.122163608379032634.
  The full prompt is in the post body (under "✏️ GPT指令") and a
  shorter condensed variant of the same prompt is in the author's
  first comment (Fri Nov 20, 2026 at 4:57 AM). The post gives 3
  steps (upload a favourite photo — a life photo, a group photo, a
  pet photo, or a scene with interesting objects; copy the prompt
  below; generate a poster) and a tip: check the most interesting
  deadpan object afterwards, and ask the AI to fine-tune if the
  person count, object shapes or film-frame count drift. Example
  photos credited to Pexels in the post. Observed at fetch time:
  63 reactions, 1 comment, 3 shares.
  `reference/deadpan-film-strip/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1147412760993882
  (0:16, posted Nov 20, 2026, about 05:50 AM; music "Bunnyvibes
  official · Pretzel"; 30 reactions, 2 comments, 0 shares at
  fetch time) — frame-checked across two autoplay passes and
  paused seeks: it is a slideshow of the set posters, about 2
  seconds per poster; all 8 set photos are accounted for. No
  set-external example. The reel offers no download, so nothing
  extra was archived from it. The reel carries the same caption
  and prompt as the set post — it is this style's companion reel,
  not a separate entry (it is a prompt post in its own right but
  reel-only, so per the set-only rule it is not filed separately).
- **Images:** exactly **8** (viewer cycle: stepping Next from photo
  8 returned to photo 1; the feed's "+4 remaining items" label
  suggested 9 — the cycle is authoritative), three at 1086×1448
  and five at 864×1152 (the highest rendition the viewer serves
  for each photo); saved as
  `reference/deadpan-film-strip/post-01.jpg` … `post-08.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, a single horizontal retro film strip below
  on a clean near-white ground, with no printed poster title or
  text. Subjects, in set order: 1 couple at a café window (6-frame
  strip), 2 woman preparing nigiri/sushi (7 frames), 3 woman
  holding a corgi before a foggy Golden Gate Bridge (5 frames),
  4 woman slumped over a table (7 frames), 5 two café workers
  behind an "Order here" counter (9 frames), 6 man in a suit
  drinking coffee by a fountain (7 frames), 7 woman with a headset
  typing on a laptop (7 frames), 8 giant blue-whale kite and a
  Shin-chan kite over a park (7 frames). Set order
  (photo-page fbids): 122163606453032634, 122163607299032634,
  122163605793032634, 122163606333032634, 122163605583032634,
  122163605505032634, 122163605493032634, 122163605913032634.
  (The downloaded files were verified at their served sizes with
  distinct md5s, and spot-checked images confirmed each file's
  subject matches the reported set order. Note: as with the Nov 18
  and Nov 19 deadpan sets, the download filenames carry slightly
  different middle segments from these photo-page fbids — the file
  segments look like CDN image IDs, not the photo-page fbids
  recorded here.)
- **Filed as its OWN entry**, not folded into
  `deadpan-chibi-group` (Nov 19): a new post, a new set, and a
  materially different prompt — this one personifies the photo's
  recognizable objects too, each in its own film-strip frame,
  with the centre protagonist in full colour fading toward the
  sides (vs the Nov 19 prompt's free-floating chibi group on a
  plain ground).
- **Sample note:** the five sample outputs are full-frame deadpan
  film-strip treatments (per the repo's standing sample rule),
  not split posters; no title text was added. The concert-stage
  sample shows the multi-person aspect best (three chibi
  performers in the full-colour centre frame, deadpan speakers
  and microphones fading to grey at the sides).
- **Feed-gap check:** profile feed order top to bottom — Nov 20
  reel (companion, above), this photo set, Nov 19 reel
  (29227265543598466), Nov 19 deadpan-chibi-group set, Nov 18
  video. No other Nov 20 photo-set prompt post between this set
  and the Nov 19 deadpan-chibi-group set.

### crayon-little-world — Emerson post (fetched 2026-11-21 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Original Photography × Crayon Little World — Deadpan
  Chibi Edition · 厭世 Q 版蠟筆小世界, photo set posted **Nov 21,
  2026** (the author's first comment is timestamped Nov 21, 2026,
  3:11 AM), the first post newer than the Nov 20 deadpan-film-strip
  entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02viscvtKZWbap5VoTcQZtMFYcVx1ogJbpVSL1F2jDF8eHFMjSYqcQjKGiH8UQoN2hl&id=61580979040009
  — set ID `pcb.122163913311032634`; entry photo
  https://www.facebook.com/photo/?fbid=122163910821032634&set=pcb.122163913311032634.
  The full prompt is in the post body (under "👇 GPT指令") and a
  shorter condensed variant of the same prompt is in the author's
  first comment. The post gives 3 steps (upload a photo you like;
  copy the GPT prompt below and paste it in; wait for generation,
  and see what the people, pets or scenery in the photo become)
  and invites readers to post their finished work in the comments.
  Example photos credited to Pexels in the post. Observed at fetch
  time: 68 reactions, 4 comments, 10 shares.
  `reference/crayon-little-world/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1299684908984232
  (0:20, music "M.Sasuke · with you?"), posted the evening of Nov 21,
  2026 — after the set was archived, so the Nov 21 fetch recorded no
  reel. Frame-checked 2026-11-22 (daily-update run): all 10 set
  posters appear exactly once, shuffled in order 1, 2, 8, 10, 4, 3, 6,
  7, 5, 9; no set-external example, nothing extra to download.
- **Images:** exactly **10** (viewer cycle: stepping Next from photo
  10 returned to photo 1), all 1086×1448 (the highest rendition the
  viewer serves for this set), saved as
  `reference/crayon-little-world/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, a crayon illustration below on warm ivory
  paper, with one short handwritten Traditional Chinese slogan in
  the bottom half. Subjects with their printed slogans, in set
  order: 1 woman in light-blue pajamas with a dark-blue pillow
  balanced on her head ("再撐一下，也許等一下就會比較清醒。"),
  2 woman in a bathrobe reaching for an alarm clock ("再等一下，
  應該還能多睡兩分鐘。"), 3 tangled wired earphones and a
  smartphone ("只是想聽個歌，卻先解開一團人生。"), 4 man with a
  guinea pig perched on his head ("頭上多了一位不太想下來的小室
  友。"), 5 tabby cat amid clutter ("在一堆雜物中，我還是坐得很有
  架式。"), 6 bearded man in snow giving a thumbs-up ("雲還沒散，
  那就先在這裡站一下吧。"), 7 golden retriever in an Elizabethan
  cone ("脖子多了一圈，休息的理由也更充分了。"), 8 woman packing
  two suitcases ("再一下下…我快準備好了…。"), 9 piglets in a muddy
  pen ("排隊曬一點不太認真的太陽。"), 10 woman crouching on
  pavement with dropped papers ("才撿起一份，又發現下一份落在地
  上。"). Set order (photo-page fbids): 122163910821032634,
  122163910839032634, 122163910881032634, 122163911313032634,
  122163910917032634, 122163910779032634, 122163910803032634,
  122163911325032634, 122163911421032634, 122163911619032634.
  (The downloaded files were verified at 1086×1448 with distinct
  md5s, and a contact sheet confirmed each file's subject matches
  the reported set order. Note: as with the Nov 18–20 deadpan sets,
  the download filenames carry slightly different middle segments
  from these photo-page fbids — the file segments look like CDN
  image IDs, not the photo-page fbids recorded here.)
- **Filed as its OWN entry**, not folded into
  `deadpan-chibi-doodle` (Nov 18), `deadpan-chibi-group` (Nov 19)
  or `deadpan-film-strip` (Nov 20): the fourth entry in the deadpan
  chibi family, and the first to change the drawing medium rather
  than the cast — one large pale pastel crayon silhouette, thick
  rough wax-crayon lines, crooked outlines, one enlarged object
  and a deadpan slogan, instead of a doodle, a group cast or a
  film strip. It is likewise distinct from `crayon-hand-drawn`
  (Nov 15, a loose childhood crayon and colored-pencil drawing
  filling the lower half with "ORIGINAL" / "STYLIZED" labels and
  no silhouette, no enlarged object, no slogan).
- **Sample note:** the five sample outputs are full-frame crayon
  little world treatments (per the repo's standing sample rule),
  not split posters; no title text was added. The concert-stage
  sample shows the multi-person aspect best (three deadpan chibi
  performers with an enlarged red microphone inside a large pale
  pink silhouette). The catalog now stands at **80 prompts, 782
  reference images**, with 5 new sample outputs for this entry
  (391 total sample outputs across the six sample inputs).

### retro-geometric-chibi — Emerson post (fetched 2026-11-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Crayon Little World V1.3 — Retro Geometric Deadpan
  Chibi Edition · 復古幾何蠟筆小人 / 厭世 Q 版, photo set posted
  **Nov 23, 2026** (the author's first comment is timestamped Nov 23,
  2026, 1:21 AM), the first post newer than the Nov 21
  crayon-little-world entry. No post dated Nov 22, 2026 exists on the
  profile — the timeline runs Nov 23 (this set, then the roundup
  below), Nov 21, Nov 20. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/photo/?fbid=122164177653032634&set=pcb.122164179615032634
  — set ID `pcb.122164179615032634`; entry photo fbid
  `122164177653032634`. The full prompt is in the post body (under
  "完整指令") and a shorter condensed variant of the same prompt is
  in the author's first comment (under "GPT指令："). The post gives
  3 steps (open an image-generation AI tool such as ChatGPT; upload a
  photo to transform; copy the prompt below and paste it to
  generate), a tip (if the face comes out too normal, emphasise
  "不對稱的幾何拼貼五官" and "半瞇眼的厭世表情"), and invites
  readers to post their finished work in the comments. Example photos
  credited to Pexels in the post. Hashtags: #AI繪圖 #AI照片創作
  #蠟筆插畫 #幾何拼貼 #厭世小人 #照片變藝術 #EmersonPost. Observed
  at fetch time: 64 reactions, 9 comments, 13 shares.
  `reference/retro-geometric-chibi/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1859087951905675
  (0:20, audio "TheSoul Music · Cartoon animation"), posted ~1:33 AM
  Nov 23, 2026. Frame-checked 2026-11-23: all 10 set posters appear
  exactly once, shuffled in order 1, 5, 2, 10, 4, 6, 3, 8, 7, 9; no
  set-external example, nothing extra to download. (The pug on a mat
  is set photo #3, not reel-only.)
- **Images:** exactly **10** (viewer cycle: stepping Next from photo
  10 returned to photo 1), all 1086×1448 (the highest rendition the
  viewer serves for this set), saved as
  `reference/retro-geometric-chibi/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, a retro geometric crayon chibi illustration
  below on warm ivory paper, with one short handwritten Traditional
  Chinese micro-poem in the bottom half. Subjects with their printed
  slogans, in set order: 1 woman on a video call with a laptop
  ("隔著螢幕，也能把日常聊得很近。"), 2 three framed vintage
  black-and-white photos of women ("舊照片裡的人，好像也有點不想努
  力。"), 3 pug on a colourful striped mat ("躺著發呆，也是一種認真
  工作。"), 4 young couple on grass at dusk ("並肩看著遠方，好像什
  麼都不說，也已經很靠近。"), 5 young woman with long curly hair in
  a black dress by a wooden door ("捲起來的日子，也有自己的節奏。"),
  6 discarded black leather armchair in tall grass ("被留下的椅子，
  也只是換個地方發呆。" — the chair itself is given a face, half-closed
  eyes and a triangular nose, even though the prompt says to avoid
  facial features on inanimate objects), 7 older woman and young girl
  knitting together ("一針一線，把平凡的日常織得更暖。"), 8 two
  young women friends taking a selfie ("不同的我們，也能並肩走很
  遠。"), 9 rural roadside with a wooden utility pole ("路邊的電線，
  依然忙著不知道什麼。" — the pole has no face; only its lamp glows),
  10 lop-eared grey-white rabbit on grass ("抬頭發呆，也是一種重要行
  程。"). Set order (photo-page fbids): 122164177653032634,
  122164177119032634, 122164177587032634, 122164177359032634,
  122164177743032634, 122164177161032634, 122164177419032634,
  122164177431032634, 122164177179032634, 122164177671032634.
  (The downloaded files were verified at 1086×1448 with distinct
  md5s, and a contact sheet confirmed each file's subject matches
  the reported set order. Note: as with the Nov 18–21 deadpan sets,
  the download filenames carry slightly different middle segments
  from these photo-page fbids — the file segments look like CDN
  image IDs, not the photo-page fbids recorded here.)
- **Filed as its OWN entry**, not folded into
  `crayon-little-world` (Nov 21): the fifth entry in the deadpan
  chibi family and an explicit V1.3 of that style — same split-poster
  layout, same pale silhouette, same enlarged object and deadpan
  slogan, but the chibi characters are now built from irregular
  geometric paper-cut pieces (misaligned half-closed eyes, crooked
  brows, offset triangular noses) instead of plain crayon strokes.
  It is likewise distinct from `crayon-hand-drawn` (Nov 15, a loose
  childhood crayon and colored-pencil drawing filling the lower half
  with "ORIGINAL" / "STYLIZED" labels and no silhouette, no enlarged
  object, no slogan).
- **Sample note:** the five sample outputs are full-frame retro
  geometric chibi treatments (per the repo's standing sample rule),
  not split posters; no title text was added. Two first attempts
  were rejected and deleted (book-fair: a red sign came out with
  scribbled pseudo-lettering; millennium-falcon: the frame bottom
  came out as two empty drawer-like panels, one labelled "UM235");
  both retakes are clean and registered as current, with the failures
  kept as `current: false` entries in their generations.json. The
  catalog now stands at **81 prompts, 792 reference images**, with
  5 new sample outputs for this entry (396 total sample outputs
  across the six sample inputs).

### weary-newspaper-world — Emerson post (fetched 2026-11-24 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Weary Newspaper Small World · 厭世報紙小世界, photo set
  posted **Nov 24, 2026, 5:18 AM** (the author's first comment is
  timestamped Nov 24, 2026, 5:18 AM), the first post newer than the
  Nov 23 retro-geometric-chibi entry. No post dated Nov 22, 2026
  exists on the profile — the timeline runs Nov 24 (this set, then
  its companion reel), Nov 23, Nov 21. Caught by the daily-update
  routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02jQQx4ponGzFvgs7gUzKW2taR6HBqjVmHPSq9N8ozUrsZnR36mh49FTzh3DsgqoYul&id=61580979040009
  — set ID `pcb.122164506723032634`; entry photo fbid
  `122164505349032634`. The full prompt is in the post body (under
  "📌完整GPT指令") and a shorter condensed variant of the same
  prompt is in the author's first comment (under "📌GPT指令"). The
  post gives 3 steps (open ChatGPT, upload a photo; copy the full
  prompt below; send it to generate your weary little paper person)
  and invites readers to share their finished work in the comments.
  Example photos credited to Pexels in the post. Hashtags: #照片與AI
  #AI創意玩法 #AI繪圖 #厭世小世界 #厭世報紙小世界 #復古拼貼
  #ChatGPT. Observed at fetch time: 51 reactions, 2 comments,
  8 shares. `reference/weary-newspaper-world/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction. The post's only other comment is by a follower
  sharing their own "HAPPY LITTLE NEWSPAPER CAT" variant prompt —
  not the author's prompt, not archived.
- **Companion reel:** https://www.facebook.com/reel/1521615966473233
  (about 0:17–0:20, audio "hinming · Offline"), posted ~5:32 AM
  Nov 24, 2026. Frame-checked 2026-11-24: sampled frames show set
  posters 1, 5, 6, 7, 9 and 10; posters 2, 3, 4 and 8 were not
  isolated in individual frames but fall between the sampled frames,
  and the reel's length leaves no room for extra examples beyond the
  10 posters. No set-external example, nothing extra to download.
- **Images:** exactly **10** (viewer cycle: stepping Next from photo
  10 returned to photo 1), all 1086×1448 (the highest rendition the
  viewer serves for this set), saved as
  `reference/weary-newspaper-world/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, a yellowed-newspaper-collage chibi illustration
  below on warm off-white paper, with one short handwritten
  Traditional Chinese micro-poem in the bottom half. Subjects with
  their printed slogans, in set order: 1 woman on a phone call by a
  coastal roadside glass wall ("一通電話，把煩惱說出去，風好像也輕一
  點。"), 2 man in a video meeting at a desk ("開著會，裝著專心，心
  早已放空去旅行。"), 3 grey-haired man queuing at a street
  newsstand ("排隊的時間，不只等一件事，也順便等一下人生，"), 4
  woman with a black-and-white umbrella ("天氣說變就變，人生也是，
  還好我有一把傘和一點點耐心。"), 5 woman carrying a crate stacked
  high with baguettes ("生活像這盤麵包，越扛越高，但還是要向前
  走。"), 6 bearded man drinking coffee and reading a newspaper
  ("一杯咖啡，一張報紙，把世界先放一放。"), 7 woman watering
  potted plants ("澆澆花、噴噴水，它們會長大，我也許會更有耐心
  吧。"), 8 woman on a train-station bench ("等的不是車，是下一個
  比較不累的自己。"), 9 old Japanese sake shopfront ("老店還在，人
  也還在，只是腳步慢了點。" — the chibi half adds a weary
  shopkeeper boy and a sleeping cat not present in the top photo),
  10 dark sheep in a grassy field ("不想加班，只想吃草，當一隻慢羊
  羊。"). Set order (photo-page fbids): 122164505349032634,
  122164506039032634, 122164505553032634, 122164505343032634,
  122164505367032634, 122164505541032634, 122164505589032634,
  122164505775032634, 122164505829032634, 122164505865032634.
- **Sample note:** the five sample outputs are full-frame weary
  newspaper collage treatments (per the repo's standing sample
  rule), not split posters; no title text was added. All five
  passed frame-check on first attempt (taco-truck-dog keeps the
  truck's own garbled "TACOSAURUS VANCOUVER" lettering from the
  input photo). The catalog now stands at **82 prompts, 802
  reference images**, with 5 new sample outputs for this entry (401
  total sample outputs across the six sample inputs).

### flat-geometric-figures — Emerson post (fetched 2026-11-25 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Flat Geometric Figures · 扁平幾何人物 — photo
  **⑥ of the Nov 25, 2026 second roundup** ("五款照片生圖懶人包｜
  第二輯", styles #6–10), the first post newer than the Nov 24
  weary-newspaper-world entry. Caught by the daily-update routine.
  The roundup post is the style's only known posting: no
  individual set or reel for this style was found (the feed above
  the Nov 24 pair holds only this roundup; the Nov 18–24 daily
  runs caught no such posting), and the photo caption carries no
  link to an original post.
- **Roundup post:** https://www.facebook.com/permalink.php?story_fbid=pfbid04k7VnsVJRdFNgUqrH9iYABk5qqeTmVZ2DPKcjiV1YzcYVshtcAGXcjjwMqRKwmWwl&id=61580979040009
  — set ID `pcb.122164797153032634`; **87 reactions / 3 comments /
  16 shares** (as displayed Nov 25, 2026, 9:02 AM; author's first
  comment timestamped Nov 25, 2026, 3:34 AM, linking a free
  downloadable SKILL pack at portaly.cc/Emersonpost — not
  downloaded). The full prompt for this style is in photo ⑥'s
  caption (fbid `122164797087032634`); the photo caption has no
  Chinese introduction beyond the title. No companion reel for
  the roundup post was seen.
  `reference/flat-geometric-figures/prompt.md` keeps a structural
  summary plus an English translation of the roundup post's
  opening line.
- **Images:** **1** — the roundup's single photo for this style,
  saved as `reference/flat-geometric-figures/post-01.jpg` at
  1086×1448 (the highest rendition the viewer serves). Top half:
  a woman in profile, dark wavy hair, rust-brown knit sweater,
  looking at a low sun over a sunset cityscape. Bottom half: the
  same pose as a flat geometric illustration — small head,
  elongated body, closed crescent eye, faceted rust-orange
  sweater, a large orange-red sun disc as the oversized prop, and
  geometric city blocks in cream, black, cobalt blue and
  red-orange on warm off-white paper with print grain. No title
  or text in the image. The other four roundup photos were not
  downloaded (see the roundup note below).
- **Filed as its OWN entry**, not folded into
  `retro-geometric-art` (Nov 17): both use flat geometry and a
  Bauhaus reference, but this style rebuilds one adult character
  — small head, elongated capsule limbs, mitten hands, one
  oversized prop — in a FIXED six-colour palette (warm off-white
  #F3F1EB, near-black #10100F, hot pink #F553D2, warm red #F42726,
  cobalt #293EA1, emerald #13785D), while retro-geometric-art
  rebuilds the whole scene from Bauhaus shapes in two colours
  drawn from the photo, with vintage film grain. Also distinct
  from `geometric-poster` (exhibition poster with a title and
  year) and `retro-geometric-chibi` (crayon chibi figures).
- **Sample note:** the five sample outputs are full-frame flat
  geometric figures treatments (per the repo's standing sample
  rule), not split posters; no title text was added. All five
  passed frame-check on first attempt. The catalog now stands at
  **83 prompts, 803 reference images**, with 5 new sample outputs
  for this entry (406 total sample outputs across the six sample
  inputs).

### weary-clay-world — Emerson post (fetched 2026-11-26 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Weary Clay World · 厭世的手作黏土小世界, photo set
  posted **Nov 26, 2026** (author's pinned comment timestamped
  Nov 26, 2026, 1:51 AM), the first post newer than the Nov 25
  second-roundup entry. Caught by the daily-update routine. The
  Nov 26 feed holds only this set and its companion reel, both on
  this one style — one style, one entry (de-duplicated by set/reel
  ID before counting).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0dCTc7m25KYo1LWSNx25aUxWuYqXfcbAVGKmJ2nKJ4DEuqptpUPrv1AETggCc9dNwl&id=61580979040009
  — set ID `pcb.122164980459032634`; entry photo fbid
  `122164978827032634`. The full GPT prompt is in the author's
  pinned comment ("GPT Prompt 放這裡，直接複製就能玩！"); the post
  invites readers to try it with their own photo and share results
  in the comments. Example photos credited to Pexels in the post.
  Observed at fetch time: 145 reactions, 7 comments, 23 shares.
  `reference/weary-clay-world/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/3209740515888055
  (0:20, music E:um — "그때의 나는 지금의 나를 좋아할까"),
  posted ~2:00 AM Nov 26, 2026. Frame-checked 2026-11-26: every
  frame duplicates one of the 10 set posters (sampled: cinema,
  snow/cat, puddle child, car polishing, fishing, swans, cable
  cars, post box; cooking and takeout seen while playing); no
  set-external example, nothing extra to download.
- **Images:** exactly **10** (viewer cycle: stepping Next from
  photo 10 returned to photo 1), all 1086×1448 (the highest
  rendition the viewer serves for this set), saved as
  `reference/weary-clay-world/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, a handmade-clay diorama below on warm
  off-white paper, with one short handwritten Traditional Chinese
  micro-poem in the clay half. Subjects with their printed
  micro-poems, in set order: 1 cinema couple with popcorn
  ("一桶爆米花，裝滿了電影，也裝滿了各自的心情。"), 2 woman
  cooking with a cabbage ("在切菜的時候，也在整理有點亂的心。"),
  3 elderly woman with a cat in a snowy village ("天氣很冷，有貓在
  懷裡，就不算太孤單。"), 4 child in a rain puddle ("下過雨的路，
  總會照出一個更安靜的自己。"), 5 man polishing a car ("把車子拋
  得發亮，好像也順便把心情打磨了一下。"), 6 father and son with a
  huge carp ("一尾大魚，兩代小漁夫，今天又是滿足的一天。"),
  7 cable cars ("有時候，搭著纜車上山，心情也跟著慢下來。"),
  8 red Japanese post box with a cat ("有些心事，寫不成信，就交給
  郵筒吧。"), 9 two swans ("兩隻天鵝對看，大概都在想：今天也就這
  樣吧。"), 10 man eating takeout at his desk ("工作可以先放一邊，
  先把這碗吃完，生活才有力氣繼續。").
- **Filed as its OWN entry**, not folded into
  `weary-newspaper-world` (Nov 24): same "厭世小世界" family —
  deadpan chibi figures, half-closed dead-fish eyes, one short
  Traditional Chinese micro-poem per scene — but a different
  material: this style rebuilds each scene as a miniature handmade
  polymer-clay diorama (matte clay skin, oversized round head,
  short limbs, "fish" eyes of white clay discs with tiny black
  pupils), while weary-newspaper-world assembles its figures from
  torn pieces of yellowed old newspaper.
- **Samples:** all five sample outputs were generated later the
  same day (2026-11-26, 09:18 −07:00), once the pipeline was back:
  full-frame weary clay world treatments (per the repo's standing
  sample rule, not split posters, no title text), one
  `weary-clay-world.webp` per scene sample (howe-sound,
  book-fair, millennium-falcon, concert-stage, taco-truck-dog),
  all accepted on the first attempt with no retakes. Registered in
  each sample's `generations.json` and in `index.json`.
  The catalog now stands at **84 prompts, 813 reference images,
  411 sample outputs**.

### weary-bread-world — Emerson post (fetched 2026-11-27 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Weary Bread World · 厭世麵包小世界, photo set
  posted **Nov 27, 2026** (author's prompt comment timestamped
  Nov 27, 2026, 8:24 AM), the first post newer than the Nov 26
  weary-clay-world entry. Caught by the daily-update routine. The
  Nov 27 feed holds, above the Nov 26 clay pair, only this set,
  its companion reel and a 1:50 AM follower shout-out (single-image
  text post, no prompt, not filed) — one style, one entry
  (de-duplicated by set/reel ID before counting).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02x2zmfG8P91k5HGUFWDohyaE1k21nJszCZ8wX3sezGvczqCHUmYofgS7qaaLwAJzbl&id=61580979040009
  — set ID `pcb.122165375721032634`; entry photo fbid
  `122165367843032634`. The full GPT prompt is in the author's
  comment ("厭世麵包小世界｜完整 AI 指令分享！") and also in the
  post caption. Example photos credited to Pexels in the post.
  Observed at fetch time: 13 reactions, 1 comment, 3 shares.
  `reference/weary-bread-world/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1812959173764472
  (0:20, music "Seaside Drive – LUV TOWN"), author's comment
  timestamped Nov 27, 2026 at 8:33 AM. Frame-checked 2026-11-27
  by scrubbing the full timeline: all 10 set posters were seen
  (shuffled order); no set-external example, nothing extra to
  download.
- **Images:** exactly **10** (viewer cycle: stepping Next from
  photo 10 returned to photo 1), all 1086×1448 (the highest
  rendition the viewer serves for this set), saved as
  `reference/weary-bread-world/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical 3:4 comparison poster: the original
  photograph on top, a handmade baked-dough diorama below on a
  warm off-white flour-dusted ground, with one short handwritten
  Traditional Chinese micro-poem in the dough half. Subjects with
  their printed micro-poems, in set order: 1 three men in a convex
  road mirror ("同一面鏡子，照見一樣的瘋。"), 2 woman with a camera
  at a foggy hillside campsite ("拍一點風景，也拍一點放空的自己。"),
  3 two men clinking cups by a lake at dusk ("一杯熱飲，把忙碌先暫停。"),
  4 person tying a white sneaker ("綁好鞋帶，再出發吧。"),
  5 man reclining on rattan chairs ("椅子都在等客人，只有我在等下班。"),
  6 couple playing harmonica by a lake ("湖邊聊一聊，生活也慢下來了。"),
  7 couple on a couch with a laptop ("同一個沙發，看見不一樣的日常。"),
  8 man walking a snowy street ("一步一腳印，把日子走成白色的靜。"),
  9 fisherman mending a net ("補一張網，也補一點生活的漏洞。"),
  10 delivery courier on a stair landing ("等下一單，也等一點轉機。").
  Set order (fbids): 122165367843032634, 122165367615032634,
  122165367327032634, 122165367111032634, 122165367135032634,
  122165367159032634, 122165367663032634, 122165367681032634,
  122165367363032634, 122165367345032634.
- **Filed as its OWN entry**, not folded into
  `weary-clay-world` (Nov 26) or `weary-newspaper-world` (Nov 24):
  same "厭世小世界" family — deadpan chibi figures, half-closed
  dead-fish eyes, one short Traditional Chinese micro-poem per
  scene — but a different material: this style rebuilds each scene
  as a miniature handmade baked-bread-dough diorama (golden-tan
  dough skin, crust cracks, toasted-brown edges, flour-dusted
  ground, sesame-pupil eyes, dough-ball nose), while
  weary-clay-world uses polymer clay and weary-newspaper-world
  assembles its figures from torn pieces of yellowed old newspaper.
- **Samples:** all 5 filed, in three parts. The morning run on
  Nov 27, 2026 generated none (upstream unavailable / 503). A
  same-day repair pass filed **3 of 5** full-frame outputs
  (howe-sound, book-fair, concert-stage), all accepted on first
  attempt after a contact-sheet check. A follow-up pass the same
  day, at the user's request to try the pipeline again, filed the
  last two, both on first attempt and visually checked
  (full-frame dough dioramas, no split, no embedded original, no
  text): millennium-falcon — with a generically worded request
  (subject described as a toy model spaceship, no franchise or
  ship names) after the first attempt was declined by the
  pipeline's content check — and taco-truck-dog, on a straight
  retry once the 503 outage had cleared. The earlier failed
  attempts remain recorded in their `generations.json` with
  `output: null`. The catalog now stands at **85 prompts, 823
  reference images, 416 sample outputs**.

### paris-retro-fashion — Emerson post (fetched 2026-11-28 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** 1960s Paris Retro Fashion Illustration · 1960 年代巴黎復古
  時尚插畫, photo set posted **Nov 28, 2026** (author's prompt
  comment timestamped Nov 28, 2026, 8:10 AM), the first post newer
  than the Nov 27 weary-bread-world entry. Caught by the
  daily-update routine. The Nov 28 feed holds only this set and its
  companion reel above the Nov 27 bread pair — one style, one entry
  (de-duplicated by set/reel ID before counting).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02DEYP8RFLNWTeGqXKeJhJizJ5kx995wHy4FqrJ95uSJWP9apfK8W7NdLp3HRsa1dUl&id=61580979040009
  — set ID `pcb.122165480277032634`; entry photo fbid
  `122165479995032634`. The full Gemini prompt is in the post
  caption ("Gemini指令，直接複製就能玩！") and in the author's
  comment ("完整Gemini指令"). Observed at fetch time: 26 likes,
  1 comment, 10 shares. `reference/paris-retro-fashion/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1378717624214347
  (about 0:23, music "Walk at Your Own Pace – Haze Muse"),
  author's comment timestamped Nov 28, 2026 at 8:17 AM.
  Frame-checked 2026-11-28 by scrubbing the full timeline at
  ~2-second intervals: all 12 set diptychs were seen (each once,
  shuffled order, slow zoom, slightly cropped top/bottom to fill
  the 9:16 reel frame); no set-external example, nothing extra to
  download. Observed at fetch time: 5 likes, 1 comment, 1 share.
- **Images:** exactly **12** (viewer cycle: stepping Next from
  photo 12 returned to photo 1), downloaded at the highest
  rendition the viewer serves (896×1200 for nine of them;
  1529×2048 for #1, #8 and #12), saved as
  `reference/paris-retro-fashion/post-01.jpg` … `post-12.jpg`.
  Every poster is a vertical 3:4 two-panel diptych: the original
  photograph on top, a 1960s vintage Parisian mid-century pop-art
  illustration below, same pose, clothing and composition in both.
  No poster carries an added title — the only text is in-scene
  signage in #4 (café menu board), #7 (graffiti tag, "6 5 7" on a
  dumpster) and #11 ("NYC" shop-window roundels). Subjects, in set
  order: 1 woman with ponytail and aviator sunglasses in a mustard
  knit sweater, 2 woman with black bob under magenta/teal studio
  light, 3 couple embracing under one umbrella on a rainy street,
  4 café counter with croissants and a menu board, 5 woman in a
  dark-green top against a terracotta wall, 6 woman in an oversized
  blue suit on a stair railing, 7 man walking past orange graffiti,
  8 close-up of a woman with dark-red lips touching her cheek,
  9 woman in a white blazer before a round mirror, 10 white vintage
  Vespa-style scooter, 11 woman in a black evening gown before a
  black sports car, 12 man sitting in a stone doorway (B&W photo
  above, warm yellow/orange illustration below). Set order (fbids):
  122165479995032634, 122165477331032634, 122165477451032634,
  122165477673032634, 122165477025032634, 122165477049032634,
  122165477391032634, 122165477223032634, 122165477061032634,
  122165477775032634, 122165477841032634, 122165477271032634.
- **Samples:** all 5 filed on Nov 28, 2026, all accepted on the
  first attempt after a visual check (full-frame 1960s Paris
  illustrations, no split, no embedded original, no title text):
  howe-sound, book-fair, millennium-falcon, concert-stage,
  taco-truck-dog. The millennium-falcon request used the same
  subject-neutral wording as the Nov 27 weary-bread pass (no
  franchise or ship names) and was not declined. Review notes
  recorded in the samples' `generations.json`: book-fair and
  millennium-falcon keep in-scene object lettering from the photos
  (book covers; the model's display plaque), and concert-stage
  adds a small Eiffel Tower motif in the background decoration.
  The catalog now stands at **86 prompts, 835 reference images,
  421 sample outputs**.

### absurd-little-world — Emerson post (fetched 2026-11-29 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Absurd Little World · 荒誕世界, photo set posted
  **Nov 28, 2026** (author's comment timestamped Nov 28, 2026,
  6:31 PM), the first post newer than the Nov 28 paris-retro-fashion
  entry. Caught by the daily-update routine. The Nov 28 feed holds
  only this set above the Paris pair — one style, one entry
  (de-duplicated by set/reel ID before counting). The intervening
  Paris companion reel (reel 1378717624214347) is the already-archived
  Paris set's video, not a new style.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid024k1FYrfy6p9Pek9WmQ3WZjRdnQZxMJPCqr62mFbKdve38eKqHpWFP6LWNZMPEmQRl&id=61580979040009
  — set ID `pcb.122165586171032634`; entry photo fbid
  `122165585505032634`. The full Gemini prompt is in the post
  caption ("Gemini指令，直接複製就能玩！") and repeated in the
  author's comment ("Prompt：⬇️⬇️⬇️"). Observed at fetch time:
  43 likes, 6 comments, 8 shares.
  `reference/absurd-little-world/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** none found — no reel with this caption
  appears in the feed.
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1), all 1086×1448, saved as
  `reference/absurd-little-world/post-01.jpg` … `post-09.jpg`.
  Every poster is a single-panel vertical 3:4 watercolor-doodle
  illustration on a plain white background — NOT a top/bottom
  comparison poster; no original photograph is shown. Printed
  title text appears on #2, #3, #7, #8 and #9 only; #1, #4, #5
  and #6 have none. The printed scene numbers (01, 03, 04, 05)
  do not run in set order — they are the creator's own scene
  numbers, and no "02" title was visible on any poster. Subjects,
  in set order: 1 barber on a ladder trimming a giraffe's hair
  (giraffe in a barber's cape), 2 "04 | 剛拖完地的那一刻" (woman
  leaning on her mop as a dog tracks mud across the fresh floor),
  3 "05 | 體重計上的談判專家" (woman balancing on one foot on a
  bathroom scale, cat watching, cake/donut/chips beside her),
  4 tired man eating spaghetti across from an octopus slurping
  spaghetti, 5 exhausted runner with a stopwatch racing a snail
  toward a hurdle, 6 exhausted man in a red scarf dragged along
  by an energetic dachshund, 7 "老闆說只要五分鐘" (office worker
  with a laptop trapped inside a giant hourglass, sand burying
  him), 8 "01 | 星期一的靈魂出竅" (sleepy pajama self tugging the
  suited Monday self's jacket as he drags off to work with a
  briefcase), 9 "03 | 媽媽的隱形分身" (exhausted mom drinking
  coffee while chores orbit around her). Set order (fbids):
  122165585505032634, 122165585577032634, 122165585655032634,
  122165585733032634, 122165585805032634, 122165585883032634,
  122165585955032634, 122165586033032634, 122165586111032634.
- **Samples:** none — this prompt takes no photo input. It is an
  interactive creation prompt (the AI asks about theme, humor
  style, colors and count, proposes five concepts, then generates
  original illustrations one by one), so there is no
  source-photo transformation to apply to the sample photos.
  Same standing treatment as the templated `food-poster` entry,
  which likewise gets no samples. The catalog now stands at
  **87 prompts, 844 reference images, 421 sample outputs**.

### ugly-cute-makeover — Emerson post (fetched 2026-11-30 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Absurd Little World — Ugly-Cute Makeover · 荒謬小世界：醜萌改造 —
  photo set posted **Nov 30, 2026** (the author's prompt comment
  is timestamped Nov 30, 2026, 1:29 AM), the first post newer than
  the Nov 28 absurd-little-world entry. Caught by the daily-update
  routine. No Nov 29 post exists — the feed goes straight from
  Nov 30 to Nov 28.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02qHG9HETCSEXqXCTSKt8b4KcVvCM6uB1M4HSggGCuQvT5BStm6XTJV7rDCEwFmUsSl&id=61580979040009
  — set ID `pcb.122165781651032634`; **75 likes / 11 comments /
  16 shares** (as displayed Nov 30, 2026, ~9:19 AM; it showed 73
  likes / 10 comments at 8:47 AM). The caption introduces the
  style and credits the example photos to Pexels; the full English
  GPT prompt is in the author's comment. `reference/ugly-cute-makeover/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/2938184363219250
  (0:20; author's prompt comment timestamped Nov 30, 2026,
  1:37 AM; music "miss me yet? · Hayes Mint"; 21 likes, 4 comments,
  1 share) — same caption, same prompt in its author comment;
  frame-checked by scrubbing at ~2-second intervals: it plays all
  10 set posters (in the order 1, 2, 3, 4, 5, 9, 8, 6, 7, 10, each
  with a slight slow zoom) — **no set-external example**.
- **Images:** exactly **10** (viewer cycle: stepping Next from
  photo 10 returned to photo 1; the viewer counter reads 1/10),
  all 1122×1402, saved as
  `reference/ugly-cute-makeover/post-01.jpg` …
  `post-10.jpg`. Every poster is a comparison layout: original
  photo on top, ugly-cute illustration below, separated by a thin
  white divider. Subjects: 1 dentist (patient with a huge gaping
  mouth, bulging eyes, sweat drops), 2 stock trading (man at three
  monitors, giant red downward arrow crashing out), 3 old man on a
  red city rental bike, 4 instant noodles (mustached man with a
  paper cup), 5 new parents with a newborn, 6 young couple on the
  street (huge round red-tinted glasses, big black sunglasses),
  7 man teasing a sleeping pug, 8 man ironing, 9 woman asleep on
  the sofa (laptop, stack of papers, coffee mug), 10 forest
  campsite (tent, SUV, campfire, droopy-eyed woman in a camp
  chair, cat in the tent). Printed caption text appears on photos
  1 and 4 only, despite the prompt's no-text rule — see prompt.md.
  Set order (photo-page fbids): 122165778723032634,
  122165779251032634, 122165778765032634, 122165778747032634,
  122165779197032634, 122165778783032634, 122165778825032634,
  122165779221032634, 122165779515032634, 122165779539032634.
  (Each downloaded file's internal numeric ID differs by a few
  digits from its photo-page fbid.)
- **Fetch note:** the browser downloaded the 10 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 1122×1402 with distinct contents
  matching the reported set order (spot-checked: dentist #1 and
  campsite #10 render as comparison posters, photo above,
  ugly-cute illustration below). The catalog now stands at
  **88 prompts, 854 reference images**, with 5 new sample outputs
  for this entry (426 total sample outputs across the six sample
  inputs).
- **Filed as its OWN entry**, not folded into the Nov 28
  `absurd-little-world`: that style is an interactive no-photo
  generator — the AI asks four questions and invents standalone
  illustrations from scratch, and its 9-photo set contains only
  generated illustrations, no original photos. This style instead
  requires uploading a photo and produces a split "Original vs.
  Absurd" comparison poster with six fixed themed styles — a
  photo-transformation makeover, not a from-scratch illustration
  generator. It shares only the "Absurd Little World" family name
  and the crooked-feature / ink-and-watercolor register with the
  Nov 28 style, and it likewise differs from the earlier weary-*
  little-world styles by being built around transforming a
  user-supplied photo into a two-panel comparison poster with a
  numbered theme choice rather than generating illustrations from
  a text-only brief.
- **Skipped the same morning, per the set-only rule:** the Nov 30
  reel https://www.facebook.com/reel/1716267926961078 (0:16, music
  "The Hills · Art Music", 23 likes, 1 share; caption begins
  "一本正經地做著荒唐的事！…") is a **re-presentation of the
  already-archived Nov 28 `absurd-little-world` style** — its full
  caption and prompt ("Act as my Absurd Little World illustration
  generator…", interactive, no photo needed) are verbatim the
  Nov 28 post. No companion photo set for it was found; reel-only,
  so it is not filed as a new entry.

### ugly-cute-painter — Emerson post (fetched 2026-12-01 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Absurd World — Ugly-Cute Little Painter · 荒謬世界：醜萌小畫家 —
  photo set posted **Dec 1, 2026, 2:54 AM**, the first post newer than
  the Nov 30 ugly-cute-makeover entry. Caught by the daily-update
  routine. The feed goes straight from this Dec 1 set to the Nov 30
  posts — no Nov 30 post newer than ugly-cute-makeover exists.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0RKTNcYEZH1uA6MsFezrV4QCu5tuDrVmC3EuVSiQ1kTk4Xfgi9JxwXquNLWe3iPErl&id=61580979040009
  — set ID `pcb.122165918619032634`; **39 reactions / 2 comments /
  9 shares** (as displayed Dec 1, 2026, ~9:20 AM). The caption
  introduces the style and credits the example photos to Pexels; the
  full English GPT prompt is in the caption, in condensed form in the
  author's first comment. `reference/ugly-cute-painter/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/4698407373707019
  (0:22; music "Fine Fine Fine · hinming"; posted Dec 1, 2026,
  3:01 AM; 15 reactions, 1 comment, 2 shares) — same caption, same
  prompt in its author comment; frame-checked by scrubbing at
  ~2-second intervals: it plays 10 of the 11 set posters (beach,
  supermarket, dogs, phones, dance, vacuuming, cats/armchair, baby,
  vendor, plus baking seen during free play; the teeth-brushing
  poster was not pinned by a precise seek), in a shuffled tail
  order — **no set-external example**.
- **Images:** exactly **11** (viewer cycle: stepping Next from
  photo 11 returned to photo 1; the feed preview suggested 12),
  photos 1, 2, 4, 5, 7 at 1424×1780 and photos 3, 6, 8, 9, 10, 11
  at 1122×1402, saved as
  `reference/ugly-cute-painter/post-01.jpg` …
  `post-11.jpg`. Every poster is a comparison layout: original
  photo on top, ugly-cute MS Paint redraw below, separated by a thin
  white divider. Subjects: 1 beach selfie (six women in swimwear),
  2 supermarket (mother, daughter, shopping cart), 3 baking
  (man and girl in a kitchen), 4 dogs (person in a yellow raincoat
  walking two dogs), 5 phones (two men on a city sidewalk),
  6 dance (three women in a studio), 7 teeth-brushing (man at a
  bathroom mirror), 8 street-food vendor, 9 vacuuming (woman
  vacuuming, man on a laptop), 10 baby on shoulders, 11 armchair
  (man lounging with a laptop, four cats in the redraw). Printed
  Traditional Chinese captions appear on photos 1–9; photos 10 and
  11 have none — see prompt.md. Set order (photo-page fbids):
  122165918121032634, 122165918325032634, 122165917221032634,
  122165917827032634, 122165918037032634, 122165916315032634,
  122165917605032634, 122165916633032634, 122165916657032634,
  122165916933032634, 122165916969032634. (Each downloaded file's
  internal numeric ID differs by a few digits from its photo-page
  fbid.)
- **Fetch note:** the browser downloaded the 11 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 1424×1780 / 1122×1402 with distinct
  contents matching the reported set order (spot-checked: beach
  selfie #1 and armchair #11 render as comparison posters, photo
  above, ugly-cute MS Paint illustration below). The catalog now
  stands at **89 prompts, 865 reference images**, with 5 new sample
  outputs for this entry (431 total sample outputs across the six
  sample inputs).
- **Filed as its OWN entry**, not folded into the Nov 30
  `ugly-cute-makeover`: that style is an interactive prompt with six
  numbered themes and fixed two-color palettes, rendered as an
  ugly-cute illustration in a scribbly black-ink / loose-watercolor
  register. This style instead uses a single fixed treatment — a
  hilariously bad beginner MS Paint mouse drawing (shaky jagged
  lines, leaking bucket fills, messy airbrush, saturated flat colors
  on white) — with no theme choice and no palette system, and it
  invents an absurd mini-theater with up to two ridiculous props per
  photo. It shares only the "Absurd World / Ugly-Cute" family name
  and the photo-on-top / redraw-below diptych layout with the Nov 30
  style.
- **Skipped the same morning, per the set-only rule:** the Dec 1
  reel https://www.facebook.com/reel/1957296079013619 (12:49 AM,
  《視覺越界｜After Rain》 / Visual Crossover | After Rain; 31
  reactions, 2 comments, 4 shares) is a **reel-only re-presentation
  of one example from the already-archived Sep 12 `out-of-frame`
  set** — its author's comment (12:51 AM) links
  https://www.facebook.com/share/p/1VdjnLp53x/, which resolves to
  that Sep 12 photo set (first image is the After Rain poster
  itself; 51 reactions, 3 comments, 19 shares). Reel-only, so it is
  not filed as a new entry. (The Nov 30 reel re-release of the Nov 28
  `absurd-little-world` prompt is already logged under the
  ugly-cute-makeover entry above.)

### street-caricature — Emerson post (fetched 2026-12-02 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Street Caricature · 麥克筆似顏繪 ("Original Photo vs.
  Marker Caricature") — photo set posted **Dec 2, 2026, 2:13 AM**,
  the first post newer than the Dec 1 ugly-cute-painter entry.
  Caught by the daily-update routine. The feed goes straight from
  this Dec 2 set to the Dec 1 posts — no other Dec 2 post exists.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0YSGeV6QrC3x1NhdvSWydm6NuTPXZWSYpwCwqza8BftNr5FYpC3zHSdfmShTogQjel&id=61580979040009
  — set ID `pcb.122166176487032634`; **141 reactions / 10 comments /
  36 shares** (as displayed Dec 2, 2026, ~8:51 AM; counts still
  moving — 145 reactions, 40 shares by 9:04 AM). The caption
  introduces the style and credits the example photos to Pexels; the
  full English GPT prompt is in the caption under "▌GPT 指令" and
  repeated in the author's first comment (Dec 2, 2:14 AM).
  `reference/street-caricature/prompt.md` keeps a structural summary
  plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1133553656116225
  (0:22; music "Lifted by light · sueyalike"; posted Dec 2, 2026,
  2:25 AM; 53 likes, 1 comment, 4 shares) — same caption, same
  prompt in its author comment; frame-checked by scrubbing at
  ~2-second intervals: its frames match set photos 1, 2, 3, 4, 5, 6,
  8, 9, 10 and 11 (photo 7 was not caught in the scrub samples) —
  **no set-external example**.
- **Images:** exactly **11** (viewer cycle: stepping Next from
  photo 11 returned to photo 1; the feed preview suggested 11),
  all at 1122×1402, saved as
  `reference/street-caricature/post-01.jpg` …
  `post-11.jpg`. Every poster is a comparison layout: original
  photo on top, marker-caricature redraw below on a white ground.
  Subjects: 1 bob-haired woman in a red top (teal background),
  2 film crew in a brick café/diner, 3 two older women at a street
  fruit stall, 4 older man at a vendor's cart on stairs,
  5 couple leaning on a turquoise vintage car at sunset,
  6 woman painter in a studio, 7 three young men on one electric
  scooter, 8 young man with a camera on a city street, 9 couple
  against a grey wall, 10 young woman at a glass bus shelter,
  11 two women in sunglasses on a city plaza. Printed Traditional
  Chinese captions appear on photos 1–8 and 10; photos 9 and 11
  have none — see prompt.md. Set order (photo-page fbids):
  122166175695032634, 122166174795032634, 122166174807032634,
  122166175095032634, 122166174837032634, 122166175071032634,
  122166175359032634, 122166175131032634, 122166175407032634,
  122166175431032634, 122166175635032634. (Each downloaded file's
  internal numeric ID differs by a few digits from its photo-page
  fbid.)
- **Fetch note:** the browser could not save directly into the repo
  folder, so the 11 set images were downloaded to its default store
  and copied into place, verified at 1122×1402 with distinct
  contents matching the reported set order (spot-checked: the
  bob-haired woman #1, the vintage car #5, the grey-wall couple #9
  and the plaza pair #11 all render as comparison posters, photo
  above, marker caricature below; #9 and #11 carry no printed
  caption, confirming the viewer report). The catalog now stands at
  **90 prompts, 876 reference images**, with 5 new sample outputs
  for this entry (436 total sample outputs across the six sample
  inputs). The millennium-falcon sample was filed in a repair pass
  on Dec 2, 2026: the image pipeline declined the first generation
  (content check), and the reworded generic-spaceship request's
  first take was rejected at the visual gate for legible title text
  (a "STAR WARS Millennium Falcon" sign and an "LM2935" label) —
  a text-free retake was accepted and registered; the rejected
  attempt is recorded in its `generations.json`.
- **Filed as its OWN entry**, not folded into the Dec 1
  `ugly-cute-painter`: that style is a hilariously bad beginner MS
  Paint mouse drawing (shaky jagged lines, leaking bucket fills,
  messy airbrush, saturated flat colors) that invents an absurd
  mini-theater with exaggerated actions and up to two ridiculous
  props. This style instead uses a single fixed treatment — a street
  caricature in bold marker (thick black outlines, scribbled
  hatching, blush marks, droopy half-lidded eyes on white) — with
  no absurd scenario and no props; its humour is the deadpan gap
  between the composed photo and the zoned-out drawing, delivered
  by the handwritten caption. It shares only the "Absurd World /
  Ugly-Cute" family name (its hashtags include #醜萌插畫), the
  photo-on-top / redraw-below diptych layout, and the deadpan
  register with the Dec 1 style.
- **Re-checked the same morning:** the Dec 1 After Rain reel was
  checked again at this run's follow-up — its author-comment link
  resolves to the Sep 12 `out-of-frame` set
  (`pcb.122151367809032634`, 9 photos, first photo After Rain
  itself), confirming it is the same already-archived style, not a
  distinct prompt, and there is no Dec 1 companion set. No new
  entry (already logged under ugly-cute-painter above).
- **Dec 8 repost (noted 2026-12-08, no new entry):** the Dec 8
  marker-pen reel https://www.facebook.com/reel/4492407724421782
  (0:20; posted Dec 8, 2026, 2:18 AM; music "Room. · First
  Snow") is a teaser for this style; its caption points to the
  original post. The linked original
  (https://www.facebook.com/permalink.php?story_fbid=pfbid02cRMse8NQE4gFaNhxA127qHGhpFokWVuvnML9ejN1yHgeqLQoHM2LAGfcThPKDJx7l&id=61580979040009,
  Dec 2, 2026, 2:13 AM, 378 reactions, 19 comments, 94 shares)
  carries the same set ID `pcb.122166176487032634` and the same
  11 posters — a duplicate posting of this set under a different
  permalink ID, not a different set. Facebook serves the same
  post/set under different permalink IDs; de-duplicate by set ID.

### ugly-cute-watercolor — Emerson post (fetched 2026-12-03 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Ugly-Cute Absurd Watercolor · 醜萌荒誕水彩 (English
  style name: "Absurd Little World | Gonzo Photo Remake V1.2
  (Ugly-Cute × Adaptive Color Edition)") — photo set posted
  **Dec 3, 2026**, the first post newer than the Dec 2
  street-caricature entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02TJLvizbWAnH7ytYR9wLX4xRcc8TcApmgkYjvoGaqtPE6cFRPm1YRCZvq5bg46tgGl&id=61580979040009
  — set ID `pcb.122166420657032634`; observed at fetch time
  (~8:45 AM Dec 3): 62 reactions, 1 comment, 12 shares. The
  caption introduces the style and credits the example photos to
  Pexels; the full GPT prompt is in the caption under "▌GPT指令
  ⬇️⬇️⬇️" and repeated in the author's first comment (Dec 3,
  3:11 AM). `reference/ugly-cute-watercolor/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/2340369280139491
  (0:24; music "Stay In The Moment · Ayla Corven"; posted Dec 3,
  2026, 3:18 AM; 28 reactions, 1 comment, 2 shares) — same title,
  same prompt in its author comment; frame-checked by scrubbing
  across the loop: its frames match set photos 1, 3, 5, 8, 9 and
  12 — **no set-external example**. Set + reel are one style,
  filed once.
- **Images:** exactly **12** (viewer cycle: stepping Next from
  photo 12 returned to photo 1; the feed preview suggested 12),
  all at 1122×1402 except photo 8 at 1312×1199, saved as
  `reference/ugly-cute-watercolor/post-01.jpg` …
  `post-12.jpg`. Every poster is a comparison layout: original
  photo on top, ugly-cute watercolor caricature redraw below on a
  white ground — except photo 8, a landscape-format diptych. No
  titles are printed on the posters (only incidental signage
  inside the photos themselves, e.g. "BMXBMX" in photo 8).
  Subjects: 1 woman snorkeling (underwater selfie in goggles),
  2 woman on her phone at a bus stop, man behind her with an
  absurdly stretched neck in the caricature, 3 family flying kites
  in a field at sunset, 4 man walking five dogs in a park,
  5 flushing toilet with orange/teal toy rings given queasy faces,
  6 woman with a cold on a leather sofa with tissues and a laptop,
  7 bearded man at a meeting table with giant paper stacks and
  oversized profile faces, 8 apartment building facade turned
  into a tired face (windows as droopy eyes), 9 children playing
  tug-of-war on grass, 10 child blowing soap bubbles, 11 men
  pushing a stalled car on a wet mountain road while a jeep
  watches, 12 market porter carrying a huge woven basket. Set
  order (photo-page fbids): 122166417405032634,
  122166417345032634, 122166417891032634, 122166417945032634,
  122166418443032634, 122166418419032634, 122166418503032634,
  122166419019032634, 122166419079032634, 122166418977032634,
  122166419529032634, 122166419595032634. (Each downloaded file's
  internal numeric ID differs by a few digits from its photo-page
  fbid.)
- **Fetch note:** the browser could not save directly into the repo
  folder, so the 12 set images were downloaded to its default store
  and copied into place, verified at 1122×1402 (photo 8 at
  1312×1199) with distinct contents matching the reported set order
  (spot-checked: the snorkeling woman #1, the toilet #5, the
  apartment facade #8 and the market porter #12 all render as
  comparison posters, photo above, watercolor caricature below).
  The catalog now stands at **91 prompts, 888 reference images**,
  with 5 new sample outputs for this entry (441 total sample
  outputs across the six sample inputs). The millennium-falcon
  sample was generated with a generically worded request (no
  franchise or ship names); its first take passed the visual gate
  clean — no labels or signage, unlike the Dec 2
  street-caricature repair pass.
- **Filed as its OWN entry**, not folded into `absurd-little-world`
  (Nov 28, an interactive no-photo prompt that invents
  illustrations from scratch), `ugly-cute-painter` (Dec 1, MS Paint
  mouse drawing with absurd mini-theater and up to two ridiculous
  props), `ugly-cute-makeover` (Nov 30, six numbered themes with
  fixed two-colour palettes) or `street-caricature` (Dec 2, bold
  marker caricature plus a handwritten caption): this style's
  medium is ink-and-watercolor, its absurdity is invented only
  from elements already in the photo with no added props, and it
  is strictly text-free (no caption inside the image; the witty
  caption comes as a separate chat reply). It shares only the
  "Absurd Little World" family label, the photo-on-top /
  redraw-below diptych layout, and the deadpan register with
  those styles.
- **Feed note:** the Dec 2 street-caricature reel sits directly
  below this Dec 3 set in the feed, and a same-caption Dec 2
  photo set was sighted further down — that is the already-archived
  street-caricature set (`pcb.122166176487032634`, 11 photos), not
  a new post; no action taken.

### japanese-absurd-watercolor — Emerson post (fetched 2026-12-04 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Japanese Absurd Watercolor · 日系荒誕水彩插畫 (English
  style name: "Absurd Little World | Heta-uma Watercolor Remake
  (Ugly-Cute × Adaptive Color Edition)") — photo set posted
  **Dec 4, 2026, 2:08 AM**, the first post newer than the Dec 3
  ugly-cute-watercolor entry. Caught by the daily-update routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02SZCyPQkj969cziBGsAJ9qFG5ATwPtgzkU16P1e13hZCDUbcyS9739VSe5udYSNNDl&id=61580979040009
  — set ID `pcb.122166601125032634`; observed at fetch time
  (~9:00 AM Dec 4): 103 reactions, 4 comments, 21 shares. The
  caption introduces the style and credits the example photos to
  Pexels; the full GPT prompt is in the caption under "▌GPT 指令"
  and a shorter condensed version is in the author's first comment
  (Dec 4, 2:08 AM). `reference/japanese-absurd-watercolor/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1630296311605586
  (0:22; music "Lucky to Have You · soonflow"; posted Dec 4,
  2026, 2:16 AM; 32 likes, 5 comments, 3 shares) — same title,
  same prompt in its author comment; frame-checked by scrubbing
  across the loop: all 11 set photos appear exactly once,
  shuffled — **no set-external example**. Set + reel are one style,
  filed once.
- **Images:** exactly **11** (viewer cycle: stepping Next from
  photo 11 returned to photo 1; the feed preview suggested 11),
  all at 1122×1402 except photo 7 at 1402×1122 (landscape),
  saved as `reference/japanese-absurd-watercolor/post-01.jpg` …
  `post-11.jpg`. Every poster is a comparison layout: original
  photo on top, heta-uma watercolor redraw below on a white ground.
  No titles are printed on the posters (the only printed text in
  any image is the "EuropAc" brand label on the air-conditioner in
  photo 3, blanked to solid red in the redraw). Subjects: 1 woman
  with a short black bob, chin on her hand, turquoise background,
  2 pink-haired man carrying a giant teddy bear through a street
  market, 3 repairman lying face-down on an outdoor air-conditioner
  unit, 4 bride running barefoot down a cobblestone alley with a
  red bouquet, 5 three traffic cones against a white wall, 6 little
  girl eating a huge watermelon slice on a curb, 7 tattoo artist
  tattooing a fedora-wearing man's forearm, 8 young woman leaning
  her head against a window, her reflection in the glass, 9 young
  rider adjusting the saddle on a chestnut horse, 10 orchestra
  violinists and cellists on stage, 11 fluffy brown alpaca grinning
  at the camera. Set order (photo-page fbids):
  122166600093032634, 122166599577032634, 122166599259032634,
  122166599541032634, 122166599271032634, 122166599517032634,
  122166599853032634, 122166599325032634, 122166599757032634,
  122166600027032634, 122166599829032634. (The downloaded file for
  photo 6 carries the internal numeric ID 122166599523032634, a few
  digits off its photo-page fbid.)
- **Fetch note:** the browser downloaded the 11 set images via each
  photo's Actions → Download menu into its default store and they
  were copied into place, verified at 1122×1402 (photo 7 at
  1402×1122) with distinct contents matching the reported set order
  (spot-checked: the woman #1, the tattoo artist #7 and the alpaca
  #11 all render as comparison posters, photo above, watercolor
  redraw below). The catalog now stands at **92 prompts, 899
  reference images**, with 5 new sample outputs for this entry (446
  total sample outputs across the six sample inputs). The
  millennium-falcon sample was generated with a generically worded
  request (no franchise or ship names); its first take passed the
  visual gate clean — no labels or signage.
- **Filed as its OWN entry**, not folded into `ugly-cute-watercolor`
  (Dec 3, Gonzo ink-line): both share the "Absurd Little World"
  family label, the photo-on-top / redraw-below diptych layout, the
  deadpan register and the strictly text-free rule — but this
  style's medium is Japanese transparent watercolor (heta-uma):
  thin slightly trembling lines, transparent washes, soft gradients
  and natural pigment pooling, in a gentler, more healing register
  than the Dec 3 style's sharp jittery black ink and ink drops.
  Different style name, different English prompt name ("Heta-uma
  Watercolor Remake" vs. "Gonzo Photo Remake V1.2"), different set,
  different images.
- **Feed note:** no Dec 3 post newer than the ugly-cute-watercolor
  set was found — the feed below the Dec 4 set goes straight to the
  archived Dec 3 watercolor reel and set, then the Dec 2
  street-caricature video.

### quiet-absurd-print — Emerson post (fetched 2026-12-05 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Quiet Absurd Print · 靜謐荒誕版畫 (English style
  name: "Absurd Little World | Quiet Psychedelic Woodcut V1.1 —
  Strict Text-Free Edition") — photo set posted **Dec 4, 2026,
  11:45 PM**, the first post newer than the Dec 4
  japanese-absurd-watercolor entry. Caught by the daily-update
  routine.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02fFHQvdJpBxmEDEzstZKMGGLbx8UZBvPkfNk5g3q7t3bcckqrMf9VH9VR6bTNyEPxl&id=61580979040009
  — set ID `pcb.122166741993032634`; observed at fetch time
  (~9:04 AM Dec 5): 44 reactions, 1 top-level comment, 9 shares.
  Post labeled "AI content"; example photos credited to Pexels.
  The caption introduces the style; the full GPT prompt is in
  the caption, and the same prompt is repeated in the author's
  first comment (Dec 4, 11:49 PM; its title line omits "— Strict
  Text-Free Edition"). `reference/quiet-absurd-print/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/1402157108469974
  (0:24, loops; posted Dec 4, 2026; 29 reactions, 1 comment,
  2 shares) — same intro and prompt in its caption and in its
  author comment (Dec 4, 11:57 PM, same variant as the set
  post's first comment); frame-checked by scrubbing across the
  loop: all 12 set photos appear, shuffled (approx. order 1, 2,
  5, 7, 4, 9, 3, 6, 10, 12, 8, 11, ~2s each) — **no
  set-external example**. Set + reel are one style, filed once.
- **Images:** exactly **12** (viewer cycle: stepping Next from
  photo 12 returned to photo 1; the feed preview suggested 10),
  all at 1122×1402, saved as
  `reference/quiet-absurd-print/post-01.jpg` …
  `post-12.jpg`. Every poster is a comparison layout: original
  photo on top, woodcut-print redraw below, thin white divider,
  ending in a thin orange band with white star/sparkle
  decoration. No legible printed title was visible on any poster
  (the extreme bottom edge is cut off in the viewer, so that is
  a limit of this check, not a certainty). Subjects: 1 two young
  women at a waterfront, city skyline, 2 beach wedding ceremony,
  3 fisherman mending a large orange net, 4 blonde woman riding
  a red bicycle, 5 tattooed runner (bib 1024) and a woman walking
  a grey bulldog, 6 cleanroom/semiconductor-fab worker pushing a
  cart, 7 woman presenting at a whiteboard reading "كاش = ثقة"
  (Arabic, "Cash = Trust") — the illustration redraws the
  whiteboard's Arabic text legibly, despite the prompt's strict
  text-free rule, so the generator does not always obey it,
  8 waiter pouring red wine, 9 bartender pouring from a shaker,
  10 baker sprinkling flour over dough, 11 woman eating a
  noodle/rice bowl topped with avocado, 12 woman in a white
  beanie and pink jacket in profile against mountains. Set order
  (photo-page fbids): 122166738423032634, 122166738477032634,
  122166738447032634, 122166738951032634, 122166738999032634,
  122166739353032634, 122166739053032634, 122166739257032634,
  122166739293032634, 122166738579032634, 122166738537032634,
  122166738525032634. (Each downloaded CDN filename embeds a
  photo ID a few digits off its photo-page fbid, e.g. photo 1's
  file uses 122166738429032634 vs page fbid 122166738423032634.)
- **Fetch note:** the browser downloaded the 12 set images via
  each photo's download action into its default store and they
  were copied into place, verified at 1122×1402 with distinct
  contents matching the reported set order. The catalog now stands
  at **93 prompts, 911 reference images**, with 5 new sample
  outputs for this entry (451 total sample outputs across the six
  sample inputs). The millennium-falcon sample was generated with
  a generically worded request (no franchise or ship names); its
  first take passed the visual gate clean — no labels or signage.
- **Filed as its OWN entry**, not folded into
  `ugly-cute-watercolor` (Dec 3, Gonzo ink-line) or
  `japanese-absurd-watercolor` (Dec 4, heta-uma watercolor): all
  three share the "Absurd Little World" family label, the
  photo-on-top / redraw-below diptych layout, the deadpan register
  and the strictly text-free rule — but this style's medium is a
  contemporary woodcut print: bold thick black outlines, flat
  opaque blocks in a fixed tangerine-orange / deep-teal-blue
  palette on cream-white paper, about 50% negative space, quieter
  and more composed. Different style name, different English
  prompt name ("Quiet Psychedelic Woodcut V1.1" vs. "Gonzo Photo
  Remake V1.2" vs. "Heta-uma Watercolor Remake"), different set,
  different images.

### blind-contour-drawing — Emerson post (fetched 2026-12-06 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Blind Contour Drawing · 荒謬世界：一筆到底的盲畫
  (English style name: "Absurd Little World | Blind Contour Photo
  Remake (Ugly-Cute × Adaptive Color Edition)") — photo set posted
  **Dec 6, 2026** (before the author's prompt comment, timestamped
  2:09 AM), the first post newer than the Dec 4
  quiet-absurd-print entry. Caught by the daily-update routine.
  No Dec 5 post exists in the feed — it goes straight from this
  Dec 6 set/reel pair to the archived Dec 4 quiet-absurd-print
  reel.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0VabowpgF3xmHxNFN9EgEszkQzoLn5qi9tZePjseG5t6LDiCYBDjFTtM43TcbR7UDl&id=61580979040009
  — set ID `pcb.122166861597032634`; observed at fetch time
  (~8:45–8:55 AM Dec 6): 37 likes, 1 comment, 5 shares. Post
  labeled "AI content"; example photos credited to Pexels. The
  caption introduces the style; the full GPT prompt is in the
  author's first comment (Dec 6, 2:09 AM).
  `reference/blind-contour-drawing/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/2214627746599903
  (0:18; posted Dec 6, 2026; 23 likes, 1 comment; audio
  "LouLink · Beautyful Day") — same title and prompt in its author
  comment (Dec 6, 2:18 AM); frame-checked by sampling at ~0s, ~7s
  and ~14s: the sampled frames show set photos 1, 3 and 9 in set
  order — **no set-external example**. Set + reel are one style,
  filed once.
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1), all at 1122×1402, saved as
  `reference/blind-contour-drawing/post-01.jpg` …
  `post-09.jpg`. Every poster is a comparison layout: original
  photo on top, blind-contour watercolor redraw below, thin white
  divider. No printed title or caption inside any poster (the
  witty one-liner comes as a separate chat reply, per the prompt).
  Subjects: 1 woman brushing a white dog, 2 woman doing yoga on a
  bed, 3 woman applying lipstick (phone selfie), 4 man with an
  umbrella on a park bench, 5 wet cat being bathed, 6 physio
  stretching a woman's arm, 7 woman applying makeup with a brush
  seen in a mirror (a distinct second makeup example, not a
  duplicate of #3), 8 barber washing a bearded man's hair at a
  salon sink, 9 café clerk resting on the counter with a drink.
  Set order (photo-page fbids): 122166858285032634,
  122166858171032634, 122166858213032634, 122166858321032634,
  122166858807032634, 122166858189032634, 122166858783032634,
  122166858825032634, 122166858729032634. (Each downloaded CDN
  filename embeds a photo ID a few digits off its photo-page fbid,
  e.g. photo 1's file uses 122166858303032634 vs page fbid
  122166858285032634.)
- **Fetch note:** the browser downloaded the 9 set images via each
  photo's Actions → Download menu into its default store and they
  were copied into place, verified at 1122×1402 with distinct
  contents matching the reported set order (spot-checked: the dog
  brushing #1 and the café clerk #9 both render as comparison
  posters, photo above, blind-contour redraw below). The catalog
  now stands at **94 prompts, 920 reference images**, with 5 new
  sample outputs for this entry (456 total sample outputs across
  the six sample inputs). The millennium-falcon sample was
  generated with a generically worded request (no franchise or ship
  names); its first take passed the visual gate clean — no labels
  or signage.
- **Filed as its OWN entry**, not folded into
  `ugly-cute-watercolor` (Dec 3, Gonzo ink-line),
  `japanese-absurd-watercolor` (Dec 4, heta-uma watercolor) or
  `quiet-absurd-print` (Dec 4, contemporary woodcut): all four
  share the "Absurd Little World" family label, the photo-on-top /
  redraw-below diptych layout, the deadpan register and the
  strictly text-free rule — but this style's medium is a
  blind-contour drawing: a single thin continuous wandering ink
  line with overlaps and loops, loose transparent watercolor
  patches in 1–2 photo-derived colors, about 70% white negative
  space, and no shading or hatching of any kind. Different style
  name, different English prompt name ("Blind Contour Photo
  Remake" vs. "Gonzo Photo Remake V1.2" vs. "Heta-uma Watercolor
  Remake" vs. "Quiet Psychedelic Woodcut V1.1"), different set,
  different images.

### xerox-zine — Emerson post (fetched 2026-12-07 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Xerox Zine · 荒謬世界：影印誌照片重製
  (English style name: "Absurd Little World | Xerox Zine Photo
  Remake (Ugly-Cute × Adaptive Color Edition)") — photo set posted
  **Dec 7, 2026, 3:09 AM**, the first post newer than the Dec 6
  blind-contour-drawing entry. Caught by the daily-update routine.
  No other Dec 7 post exists above it; below it sit the Dec 6
  blind-contour set/reel pair, then the Dec 4 quiet-absurd-print
  reel.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02Gzy5Pp2u2E9iEGyo8ZzurqWWeFg5T5Ut8TsWqQxYuHb19vw5C2mVwvxQ7mh966bhl&id=61580979040009
  — set ID `pcb.122167006521032634`; observed at fetch time
  (~8:52 AM Dec 7): 40 reactions (39 likes), 1 comment, 9 shares.
  Post labeled "AI content"; example photos credited to Pexels.
  The full GPT prompt is in the post caption itself, under
  "GPT指令：", and again in the author's first comment
  (Dec 7, 3:09 AM) in a slightly shorter variant (it omits the
  parenthetical edition suffix and folds the text rule into the
  prohibitions list). `reference/xerox-zine/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction.
- **Companion reel:** https://www.facebook.com/reel/2671224336723379
  (0:18; posted Dec 7, 2026, 3:23 AM; 34 reactions, 5 comments,
  4 shares; audio "Perfect Loop" by Alison Gatica) — same caption
  and prompt; frame-checked by sampling at ~0s, 3s, 5s, 8s, 10s,
  13s, 14s, 15s, 16s and 17s: every sampled frame is one of the
  9 set diptychs, and all 9 set photos appear — **no set-external
  example**. Set + reel are one style, filed once. (A
  commenter-submitted example in the reel's comments, Dec 7
  6:36 AM — two people in red jackets as a diptych — is a
  follower's own work, not part of the set and not a reel frame.)
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1; the feed grid's "+5" tile counts
  the 5th tile itself among the remaining, so the grid suggested
  10), all at 1122×1402, saved as
  `reference/xerox-zine/post-01.jpg` … `post-09.jpg`. Every
  poster is a comparison layout: original photo on top,
  photocopy-zine remake below, thin white divider. No printed
  title or caption inside any poster (the witty one-liner comes
  as a separate chat reply, per the prompt). Subjects: 1 woman
  in a yellow shirt straightening a seated woman's hair (green
  wall, vase of yellow flowers; photocopy keeps the yellow shirt,
  adds pink halftone blush cheeks), 2 woman in a brown/orange
  fuzzy sweater with tortoiseshell sunglasses, hand to her face
  (orange/red halftone), 3 concert/festival crowd at night, arms
  raised (black halftone, pink accents on clothing), 4 Taipei
  street vendor truck (onions/garlic) with yellow banners reading
  "台灣毛巾 / 北港蒜頭", vendor reclining in a chair looking at
  his phone (black halftone, yellow banners kept), 5 three
  motorcyclists on a desert road at sunset, headlights on
  (black/orange halftone, orange helmet/bike kept), 6 woman in
  profile blowing a huge pink bubble-gum bubble, pink sunglasses
  (black halftone, pink bubble/glasses kept), 7 woman with glasses
  leaning over an overstuffed blue suitcase, clothes spilling out
  (black halftone, pink clothing kept), 8 woman reaching toward a
  photocopier, handing/taking paper (black halftone, teal shirt
  and pink blush kept), 9 stressed woman at a laptop at a small
  round table, hand to forehead, takeaway cup and phone (black
  halftone, teal top/watch/phone and pink blush kept). Set order
  (photo-page fbids): 122167004919032634, 122167004937032634,
  122167004823032634, 122167004427032634, 122167004397032634,
  122167004337032634, 122167004379032634, 122167004289032634,
  122167004325032634. (Each downloaded CDN filename embeds a photo
  ID a few digits off its photo-page fbid, e.g. photo 1's file uses
  122167004943032634 vs page fbid 122167004919032634.)
- **Fetch note:** the browser downloaded the 9 set images via each
  photo's full-size viewer URL into its default store and they
  were copied into place, verified at 1122×1402 with distinct
  contents matching the reported set order (spot-checked: the hair
  straightening #1, the vendor truck #4 and the laptop woman #9
  all render as comparison posters, photo above, photocopy-zine
  remake below). The catalog now stands at **95 prompts, 929
  reference images**, with 5 new sample outputs for this entry
  (461 total sample outputs across the six sample inputs). All
  five samples passed the visual gate on the first take —
  full-frame, no split panels, no embedded original photo, no
  text. The millennium-falcon sample was generated with a
  generically worded request (no franchise or ship names).
- **Filed as its OWN entry**, not folded into
  `photocopier-print` (Sep 22) or `blind-contour-drawing`
  (Dec 6). `photocopier-print` is a photocopier print treatment
  too, but a standalone poster treatment in a different register
  (no "Absurd Little World" family label, no deadpan face
  exaggeration, no adaptive spot color); `blind-contour-drawing`
  shares the "Absurd Little World" family label, the photo-on-top
  / redraw-below diptych layout, the deadpan register and the
  strictly text-free rule, but its medium is a blind-contour
  drawing (a single thin continuous wandering ink line, loose
  transparent watercolor patches, ~70% white space, no shading
  or hatching), while this one is a photocopy zine (high-contrast
  black toner, grainy halftone dots, photocopy noise, scan
  streaks, cut-and-paste edges, bold uneven black-ink
  exaggeration, ~50% off-white space, one flat misaligned spot
  color). Different style name, different English prompt name
  ("Xerox Zine Photo Remake" vs. "Blind Contour Photo Remake"),
  different set, different images.

### ceramic-little-world — Emerson post (fetched 2026-12-08 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Ceramic Little World · 沒睡飽陶瓷公仔 (English style
  name: "Ceramic Little World — Scandinavian Glazed Figurine
  Deadpan Edition") — photo set posted **Dec 8, 2026, 3:36 AM**,
  the first post newer than the Dec 7 xerox-zine entry. Caught by
  the daily-update routine. The only other Dec 8 post is the
  marker-pen reel below; below the set sit the Dec 7 xerox-zine
  reel, then the Dec 6 blind-contour-drawing video.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02ZT2Z1Z396jHtdVrdrtXJcjBjj5xzVqobGw9cAucER3rcHbf2HzNnLCuPEz2nmPMTl&id=61580979040009
  — set ID `pcb.122167170681032634`; observed at fetch time
  (~8:51 AM Dec 8): 48 reactions (45 likes), 3 comments, 8 shares.
  Post labeled "AI content"; example photos credited to Pexels.
  The full GPT prompt is in the post caption itself, under the
  style title, and again in the author's first comment (Dec 8,
  3:36 AM) in a slightly shorter variant.
  `reference/ceramic-little-world/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** none — no companion reel/video for this
  style exists on Dec 8.
- **Images:** exactly **11** (viewer cycle: stepping Next from
  photo 11 returned to photo 1; the feed grid's "+7" tile counts
  the 4 lead photos + 7 more), all at 1086×1448, saved as
  `reference/ceramic-little-world/post-01.jpg` …
  `post-11.jpg`. Every poster is a comparison layout: original
  photo on top, ceramic-figurine remake below, no border or
  divider. Two posters (post-04, post-06) carry a short
  handwritten Traditional Chinese micro-poem in the ceramic
  panel. Subjects: 1 woman at a graffiti wall, 2 man at a laptop
  with a Shiba Inu, 3 guinea pig on a toy bridge, 4 young man at
  a metro station (micro-poem), 5 young woman with cap and
  headphones on a bridge, 6 man on a log at sunset (micro-poem),
  7 woman sprawled on a sofa with a vacuum cleaner, 8 two men,
  one in a bubble helmet, 9 owl on a branch, 10 young woman with
  glasses at a desk, 11 stone arch bridge as a ceramic landscape.
  Set order (photo-page fbids): 122167168935032634,
  122167169709032634, 122167168845032634, 122167169343032634,
  122167168815032634, 122167169535032634, 122167169307032634,
  122167169169032634, 122167168869032634, 122167169487032634,
  122167169505032634.
- **Same-day reel-only post (skipped, no new entry):** the Dec 8
  marker-pen reel https://www.facebook.com/reel/4492407724421782
  (0:20; posted Dec 8, 2026, 2:18 AM; 20 reactions, 1 comment,
  2 shares; music "Room. · First Snow") — 【麥克筆似顏繪】, a
  teaser for the already-archived Dec 2 `street-caricature`
  style; its caption points to the original post and the prompt
  is not in this reel. Its linked original
  (https://www.facebook.com/permalink.php?story_fbid=pfbid02cRMse8NQE4gFaNhxA127qHGhpFokWVuvnML9ejN1yHgeqLQoHM2LAGfcThPKDJx7l&id=61580979040009,
  Dec 2, 2026, 2:13 AM) carries the same set ID
  `pcb.122166176487032634` as the archived street-caricature
  set — a duplicate posting under a different permalink ID, not
  a different set. No new entry; the duplicate is noted under
  `street-caricature` below.

### sumi-weary-life — Emerson post (fetched 2026-12-09 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Sumi-Weary Life · 日式水墨遇上現代厭世人生 ("No
  ethereal grace, only resentment! I let Japanese ink wash meet
  modern world-weary life") — photo set posted **Dec 9, 2026,
  5:02 AM**, the first post newer than the Dec 8
  ceramic-little-world entry. Caught by the daily-update
  routine. The feed above it holds only this set and its
  companion reel — no other Dec 9 post exists.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02EhBkL1mBT3JUm99HCe8BsgswFo18cWJ795xvboJzcGWtLFTrg8kHNr9wjQFXtznSl&id=61580979040009
  — set ID `pcb.122167434693032634`; observed at fetch time
  (~9:00 AM Dec 9): 41 likes, 2 comments, 8 shares. Post
  labeled "AI content"; example photos credited to Pexels.
  The full GPT prompt is in the post caption itself, under
  「GPT指令：」, and again in the author's first comment
  (Dec 9, 5:02 AM) as a condensed single-line version
  （英文指令（精簡不換行版）) with the same requirements in
  the same order — only the formatting differs.
  `reference/sumi-weary-life/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** https://www.facebook.com/reel/1183471561034091
  (Dec 9, 2026, 5:07 AM; music jehoda · "It's Okay Today";
  16 likes, 1 comment, 1 share at last check) — same caption
  without the prompt block; its only comment is the author's,
  carrying the same condensed prompt as the set post's first
  comment. Frame-checked across the reel: every frame matches
  one of the 9 set photos (shuffled order); **no
  set-external example**.
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1; the feed grid's "+5" tile
  counts the 4 lead photos + 5 more), all at 1122×1402,
  saved as `reference/sumi-weary-life/post-01.jpg` …
  `post-09.jpg`. Every poster is a vertical 4:5 diptych:
  original photo on top, sumi-ink redraw below, thin white
  divider, no text in any image. Subjects: 1 curly-haired
  woman in a black top under a bridge, 2 two men
  forehead-to-forehead in a face-off, 3 woman in a yellow
  "STOP"-print shirt, finger to chin, pouting, 4 meeting-room
  scene (bald bearded man speaking into a mic), 5 office
  scene (woman leaning over a seated man at a laptop),
  6 bull rider on a bucking bull at a rodeo, 7 young blonde
  woman on stairs facing a man seen from behind, 8 elderly
  bearded detective with hat and pipe, 9 graffiti artist
  (woman with pink ponytail on a ladder spray-painting a
  wall). Set order (photo-page fbids):
  122167434075032634, 122167433727032634, 122167433985032634,
  122167433493032634, 122167433781032634, 122167433517032634,
  122167433475032634, 122167433805032634, 122167434129032634.
- **Deviation noted:** post-04's ink panel adds a thought
  bubble showing the speaker napping, despite the prompt's
  "No thought bubbles" rule — an AI deviation in the
  example itself, not a different example.
- **Fetch note:** the browser downloaded the 9 set images in
  set order at viewer resolution and they were copied into
  the repo folder, verified at 1122×1402 with distinct
  contents matching the reported set order (spot-checked:
  woman under bridge #1, meeting room #4, bull rider #6,
  graffiti artist #9 render as diptychs).
  The catalog now stands at **97 prompts, 949 reference
  images**, with 5 new sample outputs for this entry (471
  total sample outputs across the six sample inputs).
- **Filed as its OWN entry**, not folded into
  `japanese-hand-drawn`, the "weary" family
  (`weary-newspaper-world`, `weary-clay-world`,
  `weary-bread-world`), or the `ugly-cute-*` entries: it
  shares their world-weary deadpan mood and "ugly-cute"
  register, but the medium is different — Japanese sumi-ink
  wash with pale transparent washes, rounded forms, and
  about 65% negative space — and unlike
  `japanese-retro-manga` it forbids all text in the image.

### rubber-hose-remake — Emerson post (fetched 2026-12-10 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Rubber Hose Remake · 復古卡通厭世人生 (English prompt
  title: "Absurd Little World | Rubber Hose Photo Remake
  (Ugly-Cute × Adaptive Color Edition)") — photo set posted
  **Dec 10, 2026, 1:54 AM**, the first prompt post newer than the
  Dec 9 sumi-weary-life entry. Caught by the daily-update routine.
  The only other newer post is the Dec 10, 3:29 AM Meta Muse
  invite-code promo (below).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02LeBVUiFRrFJG6n2yNM3UDWBZzWALVYL497ALgYeodPUL2V9srGj7u7F21t1y1kxsl&id=61580979040009
  — set ID `pcb.122167562529032634`; observed at fetch time
  (~8:45 AM Dec 10): 38 reactions, 2 comments, 9 shares. Example
  photos credited to Pexels. The full GPT prompt is in the post
  caption itself, under 「GPT指令：」, and again, identical, in the
  author's first comment (Dec 10, 1:54 AM).
  `reference/rubber-hose-remake/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** none yet — at fetch time the newest reel on
  the profile was still the Dec 9 sumi-weary-life reel (verified
  on the Reels tab), so no frame-check was possible and there is
  no set-external example. No reel-only prompt post newer than
  Dec 9 exists.
- **Images:** exactly **9** (viewer cycle: stepping Next from
  photo 9 returned to photo 1), all at 1122×1402, saved as
  `reference/rubber-hose-remake/post-01.jpg` … `post-09.jpg`.
  Every poster is a vertical diptych: original photo on top,
  1920s rubber-hose cartoon remake below, thin white divider, no
  added captions. Subjects: 1 two women dancing in a sunlit
  studio, 2 woman in yellow top dancing before a graffiti mural,
  3 piggyback couple on a seaside pier, 4 blonde woman, windblown
  hair and sunglasses, desert, 5 man in denim jacket on his phone
  on the subway, 6 woman pulling a pack donkey in a mountain
  meadow, 7 figure in black leaning into coastal wind, yellow
  boots, 8 scrolling a phone in bed in the dark, 9 woman holding
  heart balloons in a field. Set order (photo-page fbids):
  122167558155032634, 122167558509032634, 122167558107032634,
  122167557873032634, 122167557891032634, 122167558473032634,
  122167558341032634, 122167557843032634, 122167558173032634.
- **Same-day non-prompt post (skipped):** Dec 10, 2026, 3:29 AM
  「Meta Muse 邀請碼」 promo, single photo reusing this set's
  post-07 wind-blown cartoon with invite-code branding,
  https://www.facebook.com/permalink.php?story_fbid=pfbid02MBJjaUMCS3yVh9uM2ZgEdtk3Gj97vriyNp6RWaYC71ruT11QMccnLzAgqvtK7VbYl&id=61580979040009
  (75 reactions, 37 comments, 5 shares at fetch). Not a prompt
  post; no entry filed.
- **Filed as its OWN entry**, not folded into
  `absurd-little-world`: it reuses that name in its English prompt
  title, but the Nov 28 entry is an interactive no-photo prompt,
  while this is a photo-transformation diptych in a different
  medium (1920s rubber-hose cartoon, adaptive vintage color, aged
  paper). The catalog now stands at **98 prompts, 958 reference
  images**, with 5 new sample outputs for this entry (476 total
  sample outputs across the six sample inputs).

### bauhaus-munch-emotion — Emerson post (fetched 2026-12-11 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Bauhaus × Munch Emotion · 情緒有點失控 ("Emotions a
  Bit Out of Control"; headline 【這組會「讀空氣」的指令，讓照片都動了起來...】,
  "This set of 'air-reading' prompts brings photos to life…") — no
  formal English style title is given in the post; the prompt
  specifies a Bauhaus-inspired reinterpretation with Munch-like
  wavy emotional brushwork. Photo set posted **Dec 11, 2026,
  3:27 AM**, the first prompt post newer than the Dec 10
  rubber-hose-remake entry and its same-day promo. Caught by the
  daily-update routine; it was the only post newer than that
  promo.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0jsj5NepiRwhmF4kPB6BkEFLGTDxsbuX1Wuw1L69V6LAqnTadDMkPb2J9qKMwbfyHl&id=61580979040009
  — set ID `pcb.122167801767032634`; observed at fetch time
  (~8:45 AM Dec 11): 62 reactions, 7 comments, 10 shares. Example
  photos credited to Pexels. The full English GPT prompt is at
  the end of the post caption under 「▍ChatGPT 指令」, and again,
  identical in substance, in the author's first comment (Dec 11,
  2026, 3:27 AM). `reference/bauhaus-munch-emotion/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** none yet — at fetch time the newest reel on
  the profile was still the Dec 9 sumi-weary-life reel (verified
  on the Reels tab), so no frame-check was possible and there is
  no set-external example. No reel-only prompt post newer than
  Dec 9 exists.
- **Images:** exactly **10** (viewer cycle: stepping Next from
  photo 10 returned to photo 1), all at 1086×1448, saved as
  `reference/bauhaus-munch-emotion/post-01.jpg` … `post-10.jpg`.
  Every poster is a vertical split poster: original photo on top,
  Bauhaus × Munch reinterpretation below. Subjects: 1 rain-soaked
  crosswalk, two men pulling a handcart, 2 acacia-like tree on a
  savanna at sunset, 3 man in yellow jacket seated in the open
  rear of a car on a plain, 4 pedestrian alley with falling
  autumn leaves, 5 drift race car among traffic cones, 6 woman
  overlooking a winding mountain road, 7 two women in a
  plant-filled courtyard / narrow street, 8 elderly couple on a
  village street, 9 sea / ocean sunset horizon, 10 black-and-white
  man standing beside a suitcase next to a car with trunk and
  hood open on a plain. Set order (photo-page fbids):
  122167798557032634, 122167798497032634, 122167799109032634,
  122167798809032634, 122167798743032634, 122167800843032634,
  122167798527032634, 122167798785032634, 122167798977032634,
  122167799085032634.
- **Fetch note:** the browser downloaded the 10 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 1086×1448 with distinct contents
  matching the reported set order (spot-checked: rain crosswalk
  #1, drift car #5, black-and-white car #10 render as split
  posters).
  The catalog now stands at **99 prompts, 968 reference
  images**, with 5 new sample outputs for this entry (481 total
  sample outputs across the six sample inputs).

### contour-line-art — Emerson post (fetched 2026-12-12 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Contour Line Art · 等高線藝術 (headline
  【地理老師可能沒教過，等高線還能這樣玩！】, "What the geography
  teacher may not have taught: contour lines can be played with
  like this!") — photo set posted **Dec 11, 2026, 7:00 PM**, the
  first prompt post newer than the Dec 11 bauhaus-munch-emotion
  set. Caught by the daily-update routine; it was the only prompt
  set newer than that entry. No non-prompt post and no reel-only
  prompt post newer than the bauhaus set was found.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0MNSxQ59g5WLiFeR3S9UocQPK1abjGejzou59GDoqJpvi4oDUeR8nmZ4VMgXoaeNJl&id=61580979040009
  — set ID `pcb.122168025951032634`; observed at fetch time
  (~8:45 AM Dec 12): 121 reactions, 8 comments, 14 shares. The
  full English GPT prompt is at the end of the post caption under
  「▍ChatGPT 繪圖指令」, and repeated identically in the author's
  first comment (Dec 11, 2026, 7:01 PM).
  `reference/contour-line-art/prompt.md` keeps a structural
  summary plus an English translation of the introduction. No
  example-photo credit is stated.
- **Companion reel:** none yet — at fetch time the newest reel on
  the profile was the bauhaus-munch-emotion companion reel
  (Dec 11, 2026, 5:35 PM, 0:20,
  https://www.facebook.com/reel/2440990669641677/, 44 reactions,
  5 shares), which appeared after that set was archived on
  Dec 11. It was frame-checked at scrub points (start, ~8s,
  ~10s, ~17s, end): animated bauhaus/Munch split examples
  consistent with the archived set; no new-style frames seen, so
  the bauhaus entry stands unchanged. No contour-line reel
  exists yet (feed + Reels tab checked), so no frame-check was
  possible for this style and there is no set-external example.
- **Images:** exactly **8** (viewer cycle: stepping Next from
  photo 8 returned to photo 1; the Photos tab's newest 8 photos
  are exactly this set), all at 1086×1448, saved as
  `reference/contour-line-art/post-01.jpg` …
  `post-08.jpg`. Photo 1 is a composite contact sheet
  (2 columns × 4 split examples) that includes two examples not
  present as individual set images (city bridge skyline; man
  with suitcase by a car with its trunk open); photos 2–8 are
  vertical split posters (original photo on top, contour-line
  reinterpretation below), and the foggy-road van (photo 7)
  appears individually but not in the sheet. Subjects:
  1 contact sheet, 2 golden coastal sunset with mountain
  headland, 3 white building with black arched door and a man
  on his phone, 4 orange/blue ocean sunset over rocky shore,
  5 aerial curved harbor pier and coastal town, 6 white arched
  chapel on water, 7 foggy road with white van and pylons,
  8 night coastal bay with road light trails. Set order
  (photo-page fbids): 122168025357032634, 122168025435032634,
  122168025507032634, 122168025591032634, 122168025669032634,
  122168025741032634, 122168025813032634, 122168025885032634.
- **Fetch note:** the browser downloaded the 8 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified at 1086×1448 with distinct contents
  matching the reported set order (contact sheet #1, harbor
  pier #5, foggy road #7 render as reported). The catalog now
  stands at **100 prompts, 976 reference images**, with 5 new
  sample outputs for this entry (486 total sample outputs
  across the six sample inputs).

### dreamy-watercolor-journal — Emerson post (fetched 2026-12-14 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Dreamy Watercolor Journal · 夢幻水彩旅行手帳
  ("dreamy watercolor travel journal"; headline
  【這組指令太會製造浪漫！小心會重新愛上那些看膩的照片】, "This set of
  prompts is so good at creating romance — careful, you may fall
  in love again with those photos you're tired of looking at!") —
  photo set posted **Dec 14, 2026, 2:00 AM**, the first prompt
  set newer than the Dec 11 contour-line-art set. Caught by the
  daily-update routine; it was the only new prompt set. No
  non-prompt post and no reel-only prompt post newer than the
  contour set was found (feed, Photos tab and Reels tab checked;
  the Photos tab's newest 7 uploads are exactly this set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid026Y6E4hjCdUioZPDx4Jwg2WrorBG2t7CguzTzQ1rWzMKDvUtdwUAVUfEC32HTwcSRl&id=61580979040009
  — set ID `pcb.122168317575032634`; observed at fetch time
  (~8:45 AM Dec 14): 102 reactions, 2 comments, 26 shares.
  Example photos credited to Pexels. The full English GPT prompt
  is at the end of the post caption under 「▍ChatGPT 繪圖指令」,
  and repeated in the author's first comment (Dec 14, 2026,
  2:01 AM). `reference/dreamy-watercolor-journal/prompt.md`
  keeps a structural summary plus an English translation of the
  introduction.
- **Companion reel:** none yet — at fetch time the newest reel
  on the profile was the Dec 14, 12:26 AM traffic-cone
  animation reel for the earlier `japanese-absurd-watercolor`
  style (https://www.facebook.com/reel/2275285810038309/, 0:40,
  23 reactions, 1 comment, 0 shares; its author comment links
  the original prompt post, so it is not reel-only and files no
  new entry), which predates this set. The contour-line-art
  companion reel has now appeared: Dec 13, 2026, 10:13 AM,
  https://www.facebook.com/reel/1646249350522170/ (0:40, 87
  reactions, 4 comments, 17 shares, ~10K views) — frame-checked
  at start/quarter/middle/three-quarters/end: an animated
  geography-textbook title sequence (set-external imagery, but a
  title/intro animation, not a new prompt example) plus the
  foggy-road van contour example duplicating the archived set;
  no set-external example photo, nothing downloaded, so the
  contour entry stands unchanged.
- **Images:** exactly **7** (viewer cycle: stepping Next from
  photo 7 returned to photo 1), saved as
  `reference/dreamy-watercolor-journal/post-01.jpg` …
  `post-07.jpg` (1082×1454 for #1–3, 1086×1448 for #4–7).
  Every image is a vertical diptych: original photo on top,
  watercolor version below. Subjects: 1 colorful mural-painted
  street buildings with scooters, 2 beer glass, two Caldera
  Saison cans and cheese/bread still life, 3 street canopied
  with rainbow umbrellas, 4 railway market with train
  approaching between stalls, 5 man feeding pigeons before a
  domed pavilion at sunset, 6 woman on a vintage sidecar
  motorcycle in a plaza, 7 cluttered vintage/antique shop
  interior with signs and bottles. Set order (photo-page
  fbids): 122168314851032634, 122168315139032634,
  122168315175032634, 122168314899032634, 122168315415032634,
  122168315385032634, 122168314881032634.
- **Fetch note:** the browser downloaded the 7 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified with distinct contents matching the
  reported set order (mural street #1, railway market #4,
  antique shop #7 render as diptychs). The catalog now stands
  at **101 prompts, 983 reference images**, with 5 new sample
  outputs for this entry (491 total sample outputs across the
  six sample inputs; the millennium-falcon sample was declined
  in the morning run and filed the same day in a repair pass
  with a generically worded request, which passed).

### modern-ink-wash — Emerson post (fetched 2026-12-15 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Modern Ink Wash · 現代水墨 (negative-space minimalism
  留白; headline 「照片什麼都不用加，刪掉多餘的，反而美到只剩靈魂！」,
  "Don't add anything to the photo — delete the excess, and it
  becomes so beautiful only the soul remains!") — photo set posted
  **Dec 15, 2026, 2:33 AM**, the first prompt set newer than the
  Dec 14 dreamy-watercolor-journal set. Caught by the daily-update
  routine; it was the only new prompt set. No reel-only prompt post
  newer than the dreamy set was found (feed, Photos tab and Reels
  tab checked; the Photos tab's newest 11 uploads are exactly this
  set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid05ExPbj1XBXecmVMLvxGDBnZs6rg7WVPuxyPGJDcPdYDBiz89tLbVsuEEGq9gWPzil&id=61580979040009
  — set ID `pcb.122168535585032634`; observed at fetch time
  (~8:50 AM Dec 15): 115 reactions, 4 comments, 21 shares.
  Example photos credited to Pexels. The full English GPT prompt
  is in the post caption itself, after the Chinese introduction;
  the author's first comment (Dec 15, 2026, 2:33 AM) is a
  links/support comment, not the prompt.
  `reference/modern-ink-wash/prompt.md` keeps a structural summary
  plus an English translation of the introduction.
- **Companion reel:** none yet — at fetch time the newest reel
  on the profile was the Dec 15, 1:11 AM companion reel for the
  earlier Dec 11 「讀空氣」 (emotion-reading) style
  (https://www.facebook.com/reel/991687453728895, 36 reactions,
  5 comments, 2 shares, ~2.6K views; headline
  【這組指令會讓你的照片開始鬧情緒！整條街的落葉突然捲上樹梢】;
  its author comment links the original Dec 11 prompt post, so it
  is not reel-only and files no new entry), which predates this
  set.
- **Images:** exactly **11** (viewer cycle: stepping Next from
  photo 11 returned to photo 1; corrects an initial Photos-tab
  grid estimate of 12), saved as
  `reference/modern-ink-wash/post-01.jpg` …
  `post-11.jpg` (all 1086×1448). Every image is a vertical
  diptych: original photo on top, modern ink-wash version below;
  no printed titles or text. Subjects: 1 woman by a white
  motorcycle outside a café, 2 person in a beige coat in a ruined
  doorway, 3 old corridor/balcony with a Turkish flag, 4 pink
  water lilies, 5 fern fiddlehead close-up, 6 woman in a robe on
  a bamboo-forest path, 7 elderly hand in a younger palm, 8 woman
  tying her hair before a mirror, 9 woman in a kimono-style dress
  with a cherry-blossom fan, 10 Himalayan village with prayer
  flags, 11 two men stringing prayer flags across stupa tiers.
  Set order (photo-page fbids): 122168535207032634,
  122168534619032634, 122168534391032634, 122168534943032634,
  122168534919032634, 122168534901032634, 122168534373032634,
  122168535159032634, 122168534361032634, 122168534661032634,
  122168534649032634.
- **Fetch note:** the browser downloaded the 11 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified with distinct contents matching the
  reported set order (motorcycle portrait #1 and prayer-flag
  stupa #11 render as diptychs). The catalog now stands at
  **102 prompts, 994 reference images**, with 5 new sample
  outputs for this entry (496 total sample outputs across the
  six sample inputs).

### ligne-claire — Emerson post (fetched 2026-12-16 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Ligne Claire · 留白 (minimalist European clear-line
  comic illustration with heavy negative space; no formal style
  name in the post — headline 「像呼吸一樣自然！這組指令把照片留白到
  簡單得剛剛好」, "As natural as breathing! This prompt leaves
  negative space in the photo until it's simply just right") —
  photo set posted **Dec 16, 2026, 3:39 AM**, the first prompt
  set newer than the Dec 15 modern-ink-wash set. Caught by the
  daily-update routine; it was the only new prompt set. No
  reel-only prompt post newer than the modern-ink-wash set was
  found (feed, Photos tab and Reels tab checked; the Photos
  tab's newest 8 uploads are exactly this set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02cKFTRbnEKDJwwSx7h3ANZmRibMXe6MUp746vBQ78a5ZJT3RwcpAyMKEgo9UjZzh2l&id=61580979040009
  — set ID `pcb.122168765163032634`; observed at fetch time
  (~8:55 AM Dec 16): 79 reactions, 3 comments, 22 shares;
  marked AI content. Example photos credited to Pexels. The
  full English GPT prompt is in the post caption itself, after
  the Chinese introduction, and repeated in the author's
  second comment (the first comment is the links/support
  text). `reference/ligne-claire/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
- **Companion reel:** none yet for this style — at fetch time
  the newest reel on the profile was the Dec 16, ~6:49 AM
  companion reel for the Dec 15 modern-ink-wash style
  (https://www.facebook.com/reel/1666665202144882, 0:22, 13
  reactions, 1 comment, 2 shares; it carries the same
  modern-ink-wash prompt and ink-wash diptych frames matching
  the Dec 15 set, so it is not reel-only and files no new
  entry).
- **Images:** exactly **8** (viewer cycle: stepping Next from
  photo 8 returned to photo 1), saved as
  `reference/ligne-claire/post-01.jpg` … `post-08.jpg` (all
  1086×1448). Every image is a vertical diptych: original
  photo on top, clear-line illustration below; no printed
  titles. Subjects: 1 woman pouring tea from a gaiwan, 2 yellow
  street-food cart under an orange umbrella, 3 teal station
  wagon overloaded with roof luggage, 4 two Japanese vending
  machines, 5 tarp-roofed street-corner shack with scooters,
  6 young woman with long wavy blonde hair looking back,
  7 blue-and-yellow tuk-tuk taxi, 8 bird-of-paradise flower.
  Set order (photo-page fbids): 122168764707032634,
  122168763333032634, 122168763795032634, 122168763885032634,
  122168763375032634, 122168763087032634, 122168762997032634,
  122168762835032634.
- **Fetch note:** the browser downloaded the 8 set images in
  set order at viewer resolution and they were copied into the
  repo folder, verified with distinct contents matching the
  reported set order (tea pouring #1 and bird-of-paradise #8
  render as diptychs). The catalog now stands at **103
  prompts, 1002 reference images**, with 5 new sample outputs
  for this entry (501 total sample outputs across the six
  sample inputs; the taco-truck-dog sample's image-conditioned
  attempts returned the photo unchanged, so that output was
  generated from a text description of the scene).


### picture-book — Emerson post (fetched 2026-12-17 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Picture Book · 繪本風 (minimalist gouache storybook
  illustration; no formal English style name in the post —
  headline 「怎麼看都還是你！日常的每一個樣子，都是自己生活的主角，
  這組指令把照片畫成繪本了…」, "However you look at it, it's
  still you! … this prompt turns your photos into a picture
  book") — photo set posted **Dec 17, 2026, 2:36 AM**, the
  first prompt set newer than the Dec 16 ligne-claire set.
  Caught by the daily-update routine; it was the only new
  prompt set. No reel-only prompt post newer than the
  ligne-claire set was found (feed, Photos tab and Reels tab
  checked; the Photos tab's newest tiles are exactly this set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02v7HYN3fZF9XMBBKyVZUwCbxqmq6ApciW39DkFwTG3e5J5KUSyLKsCat6kzLYXQoCl&id=61580979040009
  — set ID `pcb.122168964339032634`. The full English GPT
  prompt is in the post caption itself, after the Chinese
  introduction (「GPT 指令：」); the author's first/only
  comment (Dec 17, 2:37 AM) contains only portfolio and
  support links, no prompt text.
  `reference/picture-book/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
  Hashtags include #繪本風 #照片變繪本.
- **Companion reel:** none yet for this style — at fetch time
  the newest reel on the profile was still the Dec 16,
  ~6:49 AM companion reel for the Dec 15 modern-ink-wash
  style (https://www.facebook.com/reel/1666665202144882), so
  there is no picture-book companion reel to frame-check and
  no set-external example.
- **Images:** exactly **10** (viewer cycle: stepping Next
  wrapped back to photo 1), saved as
  `reference/picture-book/post-01.jpg` … `post-10.jpg` (all
  1086×1448). Every image is a vertical diptych: original
  photo on top, minimalist gouache storybook illustration
  below on warm off-white paper; no printed titles. Subjects:
  1 elderly woman with a palm fan beside a bicycle and a
  cargo-tricycle vendor in an alley, 2 man carrying a child
  in a large woven back basket outdoors, 3 blonde woman
  holding a cup with both hands in a café, 4 man with
  headphones inspecting coffee beans under a magnifying
  lamp, 5 woman and man at pink/teal "Q CRANE" claw
  machines, 6 street musician with guitar by the water, boat
  behind, 7 man on the wing of a red-nosed propeller plane,
  8 hedgehog cupped in two hands, 9 vintage dial scale on a
  small stool outdoors, 10 shepherd with a red bucket
  leading sheep through snow.
  Set order (photo-page fbids): 122168963625032634,
  122168963697032634, 122168963769032634, 122168963841032634,
  122168963913032634, 122168963985032634, 122168964051032634,
  122168964135032634, 122168964207032634, 122168964279032634.
- **Fetch note:** the browser downloaded the 10 set images in
  set order at viewer resolution and they were copied into
  the repo folder, verified with distinct contents matching
  the reported set order (alley vendor #1 and shepherd #10
  render as diptychs). The catalog now stands at **104
  prompts, 1012 reference images**, with 5 new sample outputs
  for this entry (506 total sample outputs across the six
  sample inputs).

### asymmetric-life — Emerson post (fetched 2026-12-18 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Asymmetric Life · 不對稱人生 (contemporary
  geometric editorial illustration; no formal English style
  name in the post — headline 「不對稱人生｜生活不必特別精彩，
  美好往往藏在平凡之外」, "Asymmetric life: life doesn't need
  to be especially spectacular — beauty often hides beyond
  the ordinary") — photo set posted **Dec 18, 2026, 4:30 AM**,
  the first prompt set newer than the Dec 17 picture-book
  set. Caught by the daily-update routine; it was the only
  new prompt set. No reel-only prompt post newer than the
  picture-book set was found (feed, Photos tab and Reels tab
  checked; the Photos tab's 9 newest uploads are exactly
  this set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02vMhgL2vudU7sx6nbZakD4JMPddNMzvyvY9GaoBH6dhJYYHpbbcFuX7pRNjMUa1Pvl&id=61580979040009
  — set ID `pcb.122169189537032634`; observed at fetch time
  (~8:52 AM Dec 18): 56 reactions, 2 comments, 8 shares;
  marked AI content; no photo credits visible. The full GPT
  prompt is in the post caption itself, under 「👇 GPT
  繪圖指令」; the author's comment (Dec 18, 4:31 AM) contains
  only portfolio and support links, no prompt text.
  `reference/asymmetric-life/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
  Hashtags include #幾何插畫 #照片變插畫.
- **Companion reel:** none yet for this style — at fetch time
  the newest reel on the profile was the Dec 18, 2:43 AM
  watercolor reel (https://www.facebook.com/reel/1182977730890238,
  0:45), a delayed companion to the Dec 14
  dreamy-watercolor-journal set: frame-checked, its single
  example (blonde woman on a vintage motorcycle with
  sidecar, shown through sketch/wash/animation stages) is in
  that set, so there is no set-external example and it files
  no new entry. No picture-book companion reel either.
- **Images:** exactly **9** (viewer cycle: stepping Next
  wrapped back to photo 1; the feed grid miscounted),
  saved as `reference/asymmetric-life/post-01.jpg` …
  `post-09.jpg` (all 1086×1448). Every image is a vertical
  diptych: original photo on top, geometric editorial
  illustration below; no printed titles. Subjects: 1 paint
  tubes and brushes on a table, 2 coral reef with tropical
  fish, 3 mother crouching beside a toddler on a rolling
  suitcase, 4 dim kitchen sink wall with hanging utensils,
  5 woman's night-street portrait with bokeh lights,
  6 cyclist towing a wheelchair racer (Hoyt Racing),
  7 ski jumper mid-flight, 8 aircraft marshaller with
  orange wands guiding a jet, 9 red-haired woman with a
  camera on a garden bench.
  Set order (photo-page fbids): 122169189147032634,
  122169189069032634, 122169188745032634, 122169189099032634,
  122169188877032634, 122169188925032634, 122169188853032634,
  122169188727032634, 122169188769032634.
- **Fetch note:** the browser downloaded the 9 set images in
  set order at viewer resolution and they were copied into
  the repo folder, verified with distinct contents matching
  the reported set order (paint tubes #1 and garden bench
  #9 render as diptychs). The catalog now stands at **105
  prompts, 1021 reference images**, with 5 new sample
  outputs for this entry (511 total sample outputs across
  the six sample inputs).

### ink-line-sketch — Emerson post (fetched 2026-12-19 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Ink-Line Sketch · 墨線速寫 (raw ink-and-charcoal
  sketch; no formal English style name in the post — headline
  「我讓指令把生活裡的動和靜，都畫得隨手又率性」, "I had the
  prompt draw the motion and stillness of everyday life
  loosely and freely") — photo set posted **Dec 19, 2026,
  3:07 AM**, the first prompt set newer than the Dec 18
  asymmetric-life set. Caught by the daily-update routine; it
  was the only new prompt set. No reel-only prompt post newer
  than the asymmetric-life set was found (feed, Photos tab
  and Reels tab checked; the Photos tab's 8 newest uploads
  are exactly this set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid034GAcn4wtmQRL8BTd3y1BAfvjZX4GbduJHH7CpJdH46GQG4vMtQBoAMbUgGMYgKEwl&id=61580979040009
  — set ID `pcb.122169412311032634`; observed at fetch time
  (~8:47–8:52 AM Dec 19): 48 reactions, 2 comments, 6 shares;
  marked AI content; example photos credited to Pexels. The
  full GPT prompt is in the post caption itself, after the
  introduction/steps and under 「👇 GPT 繪圖指令」; the
  author's first comment (Dec 19, 3:07 AM) contains only
  portfolio and support links, no prompt text.
  `reference/ink-line-sketch/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
  Hashtags include #照片變手繪 #墨線速寫.
- **Companion reel:** none yet for this style — at fetch time
  the newest reel on the profile was still the Dec 18,
  2:43 AM watercolor reel (https://www.facebook.com/reel/1182977730890238),
  a delayed companion to the Dec 14
  dreamy-watercolor-journal set: its single example (blonde
  woman on a vintage motorcycle with sidecar) is in that set,
  so there is no set-external example and it files no new
  entry.
- **Images:** exactly **8** (viewer cycle: stepping Next
  wrapped back to photo 1; the feed grid showed +4), saved as
  `reference/ink-line-sketch/post-01.jpg` …
  `post-08.jpg` (all 1086×1448). Every image is a vertical
  diptych: original photo on top, raw ink-and-charcoal sketch
  below on aged cream paper, mostly monochrome with one
  accent color kept; no printed titles. Subjects: 1 rainy
  tram street with wet-pavement reflections (orange accent),
  2 woman in a wide green hat painting a colorful wall
  (red/orange), 3 pond edge with tall trees and long shadows
  (orange), 4 paint jars and squeezed paint tubes (red),
  5 person sweeping before an ochre wall with a yellow door
  (orange/ochre), 6 welder in a mask with a burst of sparks
  (orange), 7 steam locomotive No. 1225 with a large smoke
  plume (yellow stripe), 8 taiko drummer mid-strike between
  two large drums (purple).
  Set order (photo-page fbids): 122169409029032634,
  122169408999032634, 122169409335032634, 122169409443032634,
  122169409221032634, 122169409053032634, 122169409287032634,
  122169409491032634.
- **Fetch note:** the browser downloaded the 8 set images in
  set order at viewer resolution and they were copied into
  the repo folder, verified with distinct contents matching
  the reported set order (rainy tram street #1 and taiko
  drummer #8 render as diptychs). The catalog now stands at
  **106 prompts, 1029 reference images**, with 5 new sample
  outputs for this entry (516 total sample outputs across
  the six sample inputs).

### banknote-wave-lines — Emerson post (fetched 2026-12-20 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Banknote Wave Lines · 照片變版畫 (euro-banknote
  security-pattern wave-line engraving; no formal style title
  in the post — headline 「換歐元的時候沒人告訴你，鈔票放大看
  全是畫！你走過的山和海，也能從鈔票裡走出來」, "Nobody tells
  you when you exchange euros that banknotes, magnified, are
  all drawings — the mountains and seas you've walked
  through can walk back out of a banknote") — photo set
  posted **Dec 20, 2026, 1:58 AM**, the first prompt set
  newer than the Dec 19 ink-line-sketch set. Caught by the
  daily-update routine; it was the only new prompt set. No
  reel-only prompt post newer than the ink-line-sketch set
  was found (feed, Photos tab and Reels tab checked; the
  Photos tab's 11 newest uploads are exactly this set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0ZmP8KMKx6FGXByiY43M2DT2Zvm19JJV2azYiE3fun2pQgULxfWME3invLktwWg9El&id=61580979040009
  — set ID `pcb.122169548637032634`; observed at fetch time
  (~8:45–8:50 AM Dec 20): 90 reactions, 3 comments, 18
  shares; marked AI content; no Pexels credit seen. The full
  GPT prompt (in English) is in the post caption itself,
  after the introduction and under 「👇 GPT 繪圖指令」; the
  author's first comment (Dec 20, 1:59 AM) contains only
  portfolio, support and Stars links, no prompt text.
  `reference/banknote-wave-lines/prompt.md` keeps a
  structural summary plus an English translation of the
  introduction. Hashtags include #照片變版畫 #旅行照片.
- **Companion reel:** none yet for this style — at fetch time
  the newest reel on the profile was still the Dec 18,
  2:43 AM watercolor reel (https://www.facebook.com/reel/1182977730890238),
  a delayed companion to the Dec 14
  dreamy-watercolor-journal set, so there is no
  set-external example and it files no new entry.
- **Images:** exactly **11** (viewer cycle: stepping Next
  wrapped back to photo 1; the feed grid showed +7), saved
  as `reference/banknote-wave-lines/post-01.jpg` …
  `post-11.jpg` (all 1086×1448). Every image is a vertical
  diptych: original photo on top, the same scene below in
  fine single-ink euro-banknote wave lines on warm off-white
  paper; no printed titles. Subjects: 1 woman in a red dress
  dancing on a reflective salt flat (red ink), 2 New York
  suspension bridge and skyline (blue), 3 Mediterranean
  old-town alley (green), 4 Mt. Fuji over rooftops (blue),
  5 orange dunes under a full moon (rust-brown), 6 Amalfi
  cliff town and bay (blue), 7 concrete spomenik with
  circular lattice (brown), 8 alpine turquoise lake with
  stilt boathouse (teal), 9 underwater sardine bait ball
  (blue), 10 Hong Kong neon-sign night street
  (magenta/burgundy), 11 aerial braided glacial river delta
  (blue).
  Set order (photo-page fbids): 122169546813032634,
  122169546855032634, 122169547449032634, 122169547317032634,
  122169547701032634, 122169546609032634, 122169547059032634,
  122169546621032634, 122169547185032634, 122169546885032634,
  122169547209032634.
- **Fetch note:** the browser downloaded the 11 set images in
  set order at viewer resolution and they were copied into
  the repo folder, verified with distinct contents matching
  the reported set order (red-dress dancer #1 and river
  delta #11 render as diptychs). The catalog now stands at
  **107 prompts, 1040 reference images**, with 5 new sample
  outputs for this entry (521 total sample outputs across
  the six sample inputs).

### dusk-cinema — Emerson post (fetched 2026-12-21 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Dusk Cinema · 黃昏電影 (also hashtagged 黃昏插畫,
  "dusk illustration"; no separate English style title in the
  post — headline 「不用等夕陽！這組指令把任何照片，都畫成
  黃昏的電影畫面」, "No need to wait for sunset — this prompt
  turns any photo into a dusk movie frame") — photo set
  posted **Dec 21, 2026, 7:27 AM**, the first prompt set
  newer than the Dec 20 banknote-wave-lines set. Caught by
  the daily-update routine; it was the only new prompt set.
  No reel-only prompt post newer than the banknote set was
  found (feed, Photos tab and Reels tab checked; the Photos
  tab's 8 newest uploads are exactly this set).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02Amvhg2PnwrE4SMSjqQEmzhfLPRzg238bZTQGwMEgXgER4yKyfp2X2VhKcUYHx5B1l&id=61580979040009
  — set ID `pcb.122169803121032634`; observed at fetch time
  (~8:46 AM Dec 21): 32 reactions, 1 comment, 2 shares. The
  full GPT prompt (in English) is in the post caption itself,
  after the introduction and under 「GPT 繪圖指令」; the
  author's first comment (Dec 21, 7:28 AM) contains only
  portfolio / free-prompt-collection links, no prompt text.
  `reference/dusk-cinema/prompt.md` keeps a structural
  summary plus an English translation of the introduction.
  Hashtags: #黃昏電影 #黃昏插畫 #照片轉插畫 #AI繪圖
  #ChatGPT指令 #EmersonPost.
- **Companion reel:** none yet for this style — at fetch
  time the newest reel on the profile was the Dec 21
  "111 天，1,003 幅作品" roundup reel
  (https://www.facebook.com/reel/1995660855152061, ~1:53 AM;
  a stats/roundup post — 1,003 works, 104 prompt sets
  through Dec 20 — not a new style, linking back to the
  older frosted-glass post), followed by the Dec 18
  watercolor reel (https://www.facebook.com/reel/1182977730890238),
  a delayed companion to the Dec 14
  dreamy-watercolor-journal set. So there is no
  set-external example and the roundup files no new entry.
- **Images:** exactly **8** (viewer cycle: stepping Next
  wrapped back to photo 1), saved as
  `reference/dusk-cinema/post-01.jpg` …
  `post-08.jpg` (all 1086×1448). Every image is a vertical
  diptych: original photo on top, the same scene below as a
  cinematic flat color-block illustration at dusk (diagonal
  golden light, indigo shadows, pink-purple sky); no printed
  titles. Subjects: 1 wet tree-lined street with umbrellas
  and puddle reflections, 2 woman in a wide-brim straw hat,
  eyes closed, 3 arched seaside pier with birds and two
  figures, 4 wet city street with tram tracks and oncoming
  lights, 5 worker scattering shells/feed on tidal flats,
  6 pier over calm water at sunset, 7 woman in profile on a
  beach, 8 sailboat with mountains and overhanging leaves.
  Set order (photo-page fbids): 122169802245032634,
  122169802563032634, 122169801915032634, 122169801933032634,
  122169802551032634, 122169802149032634, 122169801849032634,
  122169802455032634.
- **Fetch note:** the browser downloaded the 8 set images in
  set order at viewer resolution and they were copied into
  the repo folder, verified distinct (md5) and matching the
  reported set order (#1 umbrella street and #8 sailboat
  render as diptychs). The catalog now stands at
  **108 prompts, 1048 reference images**, with 5 new sample
  outputs for this entry (526 total sample outputs across
  the six sample inputs).

### pen-watercolor — Emerson post (fetched 2026-12-22 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Pen and Watercolor · 鋼筆水彩 (no separate English
  style title in the post — headline 「鋼筆和水彩在紙上作畫，
  畫的卻是你走過的巷子、看過的海」, "Pen and watercolor paint
  on paper, but what they paint is the alley you walked and
  the sea you saw") — photo set posted **Dec 22, 2026,
  2:25 AM** as shown by Facebook, the first prompt set newer
  than the Dec 21 dusk-cinema set. Caught by the
  daily-update routine; feed order was this set and the
  reel below, then the dusk-cinema set and the Dec 21
  roundup reel (Photos tab likewise begins with this set's
  10 images, then the dusk-cinema images).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0Uvc1Rzpgmfan2TDCQtYaKRPYapxwu7eaeiGRC1jH13tVubn2ASgDnE48FRJdh1ULl&id=61580979040009
  — set ID `pcb.122170020369032634`; observed at fetch time
  (~8:45–8:57 AM Dec 22): 77 reactions, 2 comments,
  12 shares. The prompt (in English) is in the post caption
  itself, after the Chinese introduction; the author's first
  comment (Dec 22, 2:25 AM) contains only portfolio /
  free-prompt-collection links, no prompt text. As served,
  the caption's prompt text breaks off mid-word after its
  opening diptych clause, before the hashtags — no fuller
  prompt text was visible anywhere on the post, so
  `reference/pen-watercolor/prompt.md` keeps a structural
  summary (treatment rules reconstructed from the
  introduction and examples) plus an English translation of
  the introduction. Hashtags include #AI繪圖 #ChatGPT
  #提示詞 #插畫 #illustration.
- **Reel-only post skipped (set-only rule):** ~16 minutes
  after the set, a separate reel-only prompt post —
  「像呼吸一樣自然！這組指令把照片留白到簡單得剛剛好」
  ("As natural as breathing! This prompt leaves so much
  white space in the photo that it's simply just right",
  https://www.facebook.com/reel/1551747578016573, 0:18;
  author's link comment Dec 22, 2:41 AM; observed:
  42 reactions, 1 comment, 5 shares). Different treatment
  from this set (flat, minimalist European-comic thin
  linework, pale color, extensive white/negative space vs.
  textured pen-and-watercolor journal), and its frames are
  all set-external examples (tea pouring, Japanese-style
  vending machines, a couple portrait, an overloaded
  vintage station wagon, a bird-of-paradise flower — none
  duplicates the 10 set images). The Photos tab contains
  no set for the reel's style, so it is skipped and files
  no entry; it is not this style's companion reel. No
  other same-day post in either style was found.
- **Images:** exactly **10** (viewer cycle: stepping Next
  wrapped back to photo 1; the feed grid showed "+6"),
  saved as `reference/pen-watercolor/post-01.jpg` …
  `post-10.jpg` (all 1086×1448). Every image is a vertical
  diptych: original photo on top, the same scene below in
  pen ink and light watercolor on white paper, washes
  bleeding into unpainted paper at the edges; no printed
  titles. Subjects: 1 rainy city night through a wet
  window (neon/traffic bokeh), 2 blonde woman in sunglasses
  by a red-and-white van ("ALL you NEED is LOVE"), 3
  two-masted sailboat on a mountain lake, 4 ginger cat
  asleep on books in a bookshop window ("ATLAS OF HUMAN
  ANATOMY"), 5 cherry-blossom tree before a Korean
  tiled-roof café (「빛의 정원」), 6 teapot and cup on a
  windowsill overlooking water, 7 bearded man in sunglasses
  holding a phone by a stone wall, 8 vivid blue stepped
  alley ("HOTEL Dar Gabriel"), 9 stone-paved alley with
  ivy walls and red lanterns, 10 woman chest-deep in the
  sea, profile view.
  Set order (photo-page fbids): 122170019763032634,
  122170020003032634, 122170019745032634, 122170019211032634,
  122170019463032634, 122170019163032634, 122170019187032634,
  122170019445032634, 122170019433032634, 122170019721032634.
- **Fetch note:** the browser downloaded the 10 set images
  in set order at viewer resolution and they were copied
  into the repo folder, verified distinct (md5) and
  matching the reported set order (rainy window #1 and
  woman in the sea #10 render as diptychs). The catalog now
  stands at **109 prompts, 1058 reference images**, with
  5 new sample outputs for this entry (531 total sample
  outputs across the six sample inputs).

### book-paper-sculpture — Emerson post (fetched 2026-12-23 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Book-Paper Sculpture · 書本紙雕 (also hashtagged
  書頁之間的世界, "the world between the pages"; no English style
  title in the caption), photo set posted **Dec 23, 2026, 2:19 AM**.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02ZwkuxKgnDMP91wXp5SMDifDcrrs1tn97SgUArCuVXL8cK9W51U3yrnGzkSB8HPd9l&id=61580979040009
  — multi-photo set, set ID `pcb.122170139511032634`; observed at
  fetch time (~8:45–8:56 AM Dec 23): 68 reactions, 2 comments
  shown, 6 shares. The prompt (in English) is in the post caption
  itself, after the Chinese introduction, plus a second shorter
  "direct" variant that returns only the transformed image without
  the diptych; the author comments are a skill-pack pointer and a
  reader reply. `reference/book-paper-sculpture/prompt.md` keeps a
  structural summary plus this link. Hashtags: #AI繪圖指令
  #ChatGPT #書本紙雕 #書頁之間的世界 #Emersonpost.
- **Companion reel:** none for this style. A separate reel-only
  prompt post followed ~18 minutes later the same morning —
  繪本 (picture-book, https://www.facebook.com/reel/29567965612844350,
  0:22, posted Dec 23, 2026, 2:37 AM; 40 reactions, 1 comment,
  7 shares) — a warm, soft picture-book illustration treatment
  with all set-external examples (man at a café table, elderly
  person with a fan by a tricycle, man and child with a basket,
  hands inspecting coffee beans, vintage dial scale on a stool).
  It has no companion photo set, so it is **skipped under the
  set-only rule** and files no entry; it is not this style's
  companion reel. The Dec 22 像呼吸一樣自然 reel
  (1551747578016573) was also re-checked in the feed and remains
  reel-only. No duplicate posting of the book-paper set was seen;
  feed order at fetch: Dec 23 繪本 reel, Dec 23 book-paper set,
  Dec 22 像呼吸一樣自然 reel, Dec 22 pen-watercolor set.
- **Images:** exactly **10** (viewer cycle: stepping Next wrapped
  back to photo 1), saved as
  `reference/book-paper-sculpture/post-01.jpg` … `post-10.jpg`
  (all 1086×1448, md5-distinct; post-01 coastal town and post-10
  canal town visually verified as diptychs in set order). Every
  image is a vertical diptych: original photo on top, the same
  scene below rebuilt as a layered book-page diorama; no printed
  titles. Subjects: 1 colorful cliffside coastal town
  (Cinque Terre-like), 2 Vinicunca rainbow mountain with
  sticker-covered sign, 3 cherry-blossom tree at a Japanese
  gate/building, 4 tree-lined wet city avenue toward a white
  temple-like building, 5 sailboat and wooden pier at sunset,
  6 chess board and pieces, 7 colorful waterside huts along a
  canal/boardwalk, 8 tour boat among icebergs, 9 vase of white
  flowers on a sunlit wooden table by sheer curtains, 10 Chinese
  canal town with arched stone bridge and red lanterns.
  Set order (photo-page fbids): 122170137969032634,
  122170138005032634, 122170137993032634, 122170138809032634,
  122170138581032634, 122170138257032634, 122170138299032634,
  122170138239032634, 122170138521032634, 122170138563032634.
- **Fetch note:** the browser downloaded the 10 set images in set
  order at viewer resolution and they were copied into the repo
  folder. The catalog now stands at **110 prompts, 1068 reference
  images**, with 5 new sample outputs for this entry (536 total
  sample outputs across the six sample inputs).

### fog-glass — Emerson post (fetched 2026-12-24 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Fog Glass · 霧玻璃 (also hashtagged 光影透射,
  "light-and-shadow transmission"; no English style title in the
  caption), photo set posted **Dec 24, 2026, 2:42 AM**, companion
  reel 2:52 AM. Thematically related to but distinct from the
  Oct 21, 2026 `frosted-glass` 磨砂玻璃 entry (translucent glass
  blocks in an abstract poster); this is a before/after diptych
  whose lower panel is a light-transmitting glass sculpture on
  black — filed as its own entry.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02GGiKFnfS4BZdnAYs6FVdearTzKq9RQb3GnsBs19o7nbzq7wLmtt6dPhSX1FoHiNQl&id=61580979040009
  — multi-photo set, set ID `pcb.122170444905032634`, AI-content
  label; observed at fetch time (~8:45–8:50 AM Dec 24): 56
  reactions, 3 comments, 8 shares. The full prompt (in English)
  is in the post caption itself, after the Chinese introduction;
  the author's first comment is a skill-pack / support pointer,
  not prompt text. `reference/fog-glass/prompt.md` keeps a
  structural summary plus this link. Hashtags: #AI繪圖指令
  #ChatGPT #霧玻璃 #光影透射 #Emersonpost.
- **Companion reel:** https://www.facebook.com/reel/1848564932961622
  (0:22, music "City Lights · Tatsuya Maruyama"; 13 reactions,
  1 comment, 0 shares) — identical caption; a slideshow of the
  set's diptychs (sampled frames: incense smoke, bridge, Ferris
  wheel, fern frond — all set images, ~2s each across 11). No
  set-external example; nothing downloaded from the reel. Feed
  order at fetch: Dec 24 fog-glass reel, Dec 24 fog-glass set,
  Dec 23 繪本 reel, Dec 23 book-paper set — no other new post,
  and no new reel-only prompt post to skip.
- **Images:** exactly **11** (viewer cycle: stepping Next wrapped
  back to photo 1), saved as `reference/fog-glass/post-01.jpg` …
  `post-11.jpg` (all 1086×1448, md5-distinct; post-01 incense
  smoke and post-11 desert dune visually verified as diptychs
  in set order). Every image is a vertical diptych: original
  photo on top, the same subject below as a frosted translucent
  glass sculpture glowing against black. Subjects: 1 incense
  stick with curling smoke, 2 dusk city skyline, 3 cable-stayed
  bridge at sunset, 4 Ferris wheel at sunset ("A FERRIS
  WHEEL"), 5 ocean wave ("A BREAKING WAVE"), 6 hanging air
  plants (Spanish moss), 7 spaghetti twirled on a fork,
  8 water-drop splash ("A WATER SPLASH"), 9 fern frond
  ("A FERN FROND"), 10 orange-and-black butterfly, 11 desert
  dune at sunrise. Set order (photo-page fbids):
  122170444311032634, 122170443555032634, 122170443837032634,
  122170444095032634, 122170443933032634, 122170443579032634,
  122170443525032634, 122170443765032634, 122170443951032634,
  122170444221032634, 122170444329032634.
- **Fetch note:** the browser downloaded the 11 set images in set
  order at viewer resolution and they were copied into the repo
  folder. The catalog now stands at **111 prompts, 1079
  reference images**, with 5 new sample outputs for this entry
  (541 total sample outputs across the six sample inputs).

### reminiscence-poster — Emerson post (fetched 2026-12-25 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Reminiscence Poster · 追憶海報 (also hashtagged 雙色印刷,
  "two-color printing"; no English style title in the caption),
  photo set posted **Dec 25, 2026, 2:22 AM**. No companion reel
  for this style existed in the feed yet at fetch time, so there
  was no same-style reel to frame-check.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02T7KtgLvBkNUgX8sB9ejLauqZpx81JKeiSWyLPH6Dxb1jVw3iRaLW3ShL2bE8JeFKl&id=61580979040009
  — multi-photo set, set ID `pcb.122170561593032634`, AI-content
  label; observed at fetch time (~8:45–8:51 AM Dec 25): 69
  reactions, 2 comments, 11 shares. The full prompt (in English)
  is in the post caption itself, after the Chinese introduction;
  the author's first comment is a skill-pack / support pointer,
  not prompt text. `reference/reminiscence-poster/prompt.md`
  keeps a structural summary plus this link. Hashtags:
  #AI繪圖指令 #ChatGPT #雙色印刷 #追憶海報 #Emersonpost.
- **Skipped reel-only post:** between this set and the Dec 24
  fog-glass boundary sits one unrelated reel-only prompt post —
  死魚眼 ("dead fish eyes") chibi, Dec 24, 2026, 7:11 PM,
  https://www.facebook.com/reel/1646702207208983 (37 reactions,
  2 comments, 2 shares; sampled frames: a chibi curly-haired
  girl with half-lidded dead-fish eyes reading a book). It has
  no companion photo set in the feed and its prompt lives in an
  older original post linked from its first comment, so it is
  **skipped under the set-only rule** and files no entry; it is
  not this style's companion reel. Feed order at fetch: Dec 25
  reminiscence-poster set, Dec 24 死魚眼 reel, Dec 24 fog-glass
  reel, Dec 24 fog-glass set.
- **Images:** exactly **11** (viewer cycle: stepping Next wrapped
  back to photo 1; the feed grid's 5 thumbnails + "+7"
  overcounts), saved as
  `reference/reminiscence-poster/post-01.jpg` … `post-11.jpg`
  (all 1086×1448, md5-distinct; post-01 beach walk "Keep going"
  and post-11 autumn island "Find peace" visually verified as
  diptychs in set order). Every image is a vertical diptych:
  original photo on top, the same subject below redrawn as a
  minimalist indigo-blue + warm ochre line-and-stipple
  illustration on warm cream paper with large negative space
  and one small handwritten blue-script English phrase.
  Subjects: 1 woman walking barefoot on a beach ("Keep going"),
  2 woman in a white turtleneck against a concrete wall ("Hold
  my ground"), 3 man in a wide-brim hat eating noodles ("A warm
  bite"), 4 couple with laptops in a café booth ("Focus
  together"), 5 boat near a small lighthouse ("Sail away"),
  6 man writing at a night café window ("Just writing"),
  7 two hikers against a stone mountain cabin ("Take a
  break"), 8 couple embracing by a golden-lit lake ("Right
  here"), 9 camper van on a rocky seashore ("Keep going"),
  10 rusty vintage sedan with roof rack ("Still runs"),
  11 aerial autumn-orange forested island ("Find peace").
  Set order (photo-page fbids): 122170558407032634,
  122170559361032634, 122170558017032634, 122170558539032634,
  122170558809032634, 122170559397032634, 122170558071032634,
  122170559139032634, 122170558503032634, 122170559421032634,
  122170557969032634.
- **Fetch note:** the browser downloaded the 11 set images in set
  order at viewer resolution and they were copied into the repo
  folder. The catalog now stands at **112 prompts, 1090
  reference images**, with 5 new sample outputs for this entry
  (546 total sample outputs across the six sample inputs).

### color-block-storybook — Emerson post (fetched 2026-12-26 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Color-Block Storybook · 色塊繪本 (also hashtagged
  照片變插畫, "photo into illustration"; no English style title in
  the caption), photo set posted **Dec 26, 2026, 1:13 AM**,
  companion reel 1:21 AM.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid021M1GdiAAYqAWej16wTWMcLqAgJXQaWfNBjtJjVtXjZKYFZxRn6YJmVM3B9J63cBJl&id=61580979040009
  — multi-photo set, set ID `pcb.122170716129032634`; observed at
  fetch time (~8:45–8:51 AM Dec 26): 64 reactions, 1 comment,
  6 shares. The full prompt (in English) is in the post caption
  itself, after the Chinese introduction;
  `reference/color-block-storybook/prompt.md` keeps a structural
  summary plus this link. Hashtags: #AI繪圖指令 #ChatGPT
  #色塊繪本 #照片變插畫 #Emersonpost.
- **Companion reel:** https://www.facebook.com/reel/1739828181190292
  (0:18, music "M.Sasuke · half asleep"; 34 reactions, 1 comment,
  10 shares) — identical caption; sampled frames are all set
  diptychs (beach woman, old house, aspen pond, graffiti mural,
  rock arch, white cliffs, SUV by lake). No set-external example;
  nothing downloaded from the reel. Feed order at fetch: Dec 26
  color-block-storybook reel, Dec 26 color-block-storybook set,
  Dec 25 reminiscence-poster set — no other new post, and no new
  reel-only prompt post to skip.
- **Images:** exactly **9** (viewer cycle: stepping Next wrapped
  back to photo 1; the feed grid's "+5" overcounts), saved as
  `reference/color-block-storybook/post-01.jpg` … `post-09.jpg`
  (all 1086×1448, md5-distinct; post-01 old house and post-09
  SUV by highland lake visually verified as diptychs in set
  order). Every image is a vertical diptych: original photo on
  top, the same scene below as a quiet modern picture-book
  illustration of large flat interlocking polygonal color facets
  with matte gouache texture and paper grain, warm
  low-saturation palette, no text. Subjects: 1 old white house
  with hanging laundry, wall meters and wash trough, 2 woman in
  orange dress with straw hat on a beach (back view), 3 golden
  autumn aspens and pines by a pond, 4 harbor breakwater with
  small lighthouse and castle hill behind, 5 alpine wooden
  cabins in a meadow under snowy peaks, 6 artist painting a
  purple-haired woman graffiti mural, 7 coastal rock arch over
  turquoise sea, 8 white cliffs and grassy headland over the
  sea, 9 dark SUV with red roof luggage by a highland lake,
  snow-capped mountain behind. Set order (photo-page fbids):
  122170714551032634, 122170714785032634, 122170714875032634,
  122170714533032634, 122170714311032634, 122170714503032634,
  122170714287032634, 122170714269032634, 122170714821032634.
- **Fetch note:** the browser downloaded the 9 set images in set
  order at viewer resolution and they were copied into the repo
  folder. The catalog now stands at **113 prompts, 1099
  reference images**, with 5 new sample outputs for this entry
  (551 total sample outputs across the six sample inputs).

### warm-light-storybook + miniature-book-city — Emerson post (fetched 2026-12-27 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Styles:** Warm-Light Storybook · 暖光繪本 and Miniature Book City ·
  微縮書城 (no English titles in the post; translations ours), presented
  together in one 3-photo post posted **Dec 26, 2026, 6:00 PM**,
  alongside the cover of his book 《ChatGPT圖片魔法關鍵字》. Each style's
  full prompt is in its own example photo's caption, not the post
  caption or comments; each `prompt.md` keeps a structural summary.
  Filed as two entries, following the flat-geometric-figures roundup
  precedent (one example photo each).
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0hR7B19DGTFTh4DSosYe2eUQVRRGXiPs23CeDAVcVUuwiNN4M6HXsqkzh29CrRrzYl&id=61580979040009
  — set ID `pcb.122170768587032634`; observed at fetch time
  (~8:45–8:54 AM Dec 27): 18 reactions, 2 comments, 1 share. No
  companion reel. Hashtags: #ChatGPT圖片魔法關鍵字 #AI繪圖 #繪圖指令
  #暖光繪本 #微縮書城.
- **Images:** exactly **3** (viewer cycle), in set order: 1 book cover
  《ChatGPT圖片魔法關鍵字》 (750×933; not a style example, not archived),
  2 bakery display case (warm-light-storybook example, saved as
  `reference/warm-light-storybook/post-01.jpg`, 1086×1448), 3 sailboat
  and pier at sunset (miniature-book-city example, saved as
  `reference/miniature-book-city/post-01.jpg`, 1086×1448). Both are
  vertical diptychs (photo top, treatment below).
- **Relations:** warm-light-storybook is distinct from `picture-book`
  (Dec 17) and `color-block-storybook` (Dec 26) — loose
  ink-and-watercolor on cold-press paper. miniature-book-city is a
  close relative of `book-paper-sculpture` (Dec 23) but presented by
  the author as a distinct named style (whole physical books,
  museum-miniature feel); filed separately, relation noted in its
  prompt.md. The miniature-book-city caption tail was cut off in the
  viewer panel at fetch; the summary covers what was visible.
- **Fetch note:** the browser downloaded the 3 set images in set order
  at viewer resolution; the two style examples were copied into the
  repo folders. Feed order at fetch: Dec 27 wire-shadow-memory reel,
  Dec 27 wire-shadow-memory set, this Dec 26 evening post, then the
  Dec 26 color-block-storybook pair — no other new post, and no new
  reel-only prompt post to skip.

### wire-shadow-memory — Emerson post (fetched 2026-12-27 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Wire & Shadow Memory · 線與影之間 (English name the
  author's, from his comment on the set; hashtagged 鐵線藝術）, photo
  set posted **Dec 27, 2026, 6:04 AM**, companion reel 6:14 AM.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02eRa4peQ812wHoxevzcRyZxb2AkA7qXcAHG2QQirALcof64XQFqQDJSQfANvsLyoMl&id=61580979040009
  — multi-photo set, set ID `pcb.122170878147032634`; observed at
  fetch time (~8:45–8:54 AM Dec 27): 64 reactions, 4 comments,
  11 shares. The full prompt (in English) is in the post caption
  itself, after the Chinese introduction; the author's comment
  (6:05 AM) only names the style and repeats the hashtags.
  `reference/wire-shadow-memory/prompt.md` keeps a structural
  summary plus this link. Hashtags: #AI繪圖指令 #鐵線藝術 #照片轉插畫
  #線條美學 #生活美學 #ChatGPT生圖 #創意指令 #EmersonPost.
- **Companion reel:** https://www.facebook.com/reel/1743764050656878
  (0:28; 10 reactions, 2 comments, 3 shares) — identical caption;
  sampled frames are set diptychs PLUS ONE set-external example at
  ~0:07, a windmill in a tulip field in the same wire style, not in
  the photo set and not downloaded. Photos-tab check confirmed no
  feed-hidden set newer than Dec 26.
- **Images:** exactly **12** (viewer cycle: stepping Next wrapped
  back to photo 1), saved as `reference/wire-shadow-memory/post-01.jpg`
  … `post-12.jpg` (all 1086×1448, md5-distinct; post-01 monstera and
  post-12 CHILE flat-lay visually verified as diptychs in set order).
  Every image is a vertical diptych: original photo on top, below the
  same scene as a minimalist black iron-wire sculpture on a
  warm-white wall, thin bent-wire outlines casting delicate shadows.
  Subjects: 1 monstera in mug-pot on windowsill, 2 cactus + plant in
  white bowls, 3 desk calendar "4 Apr. 2027", 4 umbrella figure and
  dead trees by sunset water, 5 campsite kettle/stove/mug by lake,
  6 woman in flat cap and red scarf, 7 Erasmus Bridge / Rotterdam
  waterfront, 8 silhouetted man and crane, 9 riverside stair bridge,
  skyline, "40" sign, 10 hands playing acoustic guitar, 11 train on
  converging tracks, 12 outfit flat-lay, "CHILE" tee, sneakers.
  Set order (photo-page fbids): 122170875849032634, 122170875825032634,
  122170875861032634, 122170877397032634, 122170876131032634,
  122170876161032634, 122170876599032634, 122170877331032634,
  122170876737032634, 122170876803032634, 122170877019032634,
  122170877457032634.
- **Fetch note:** the browser downloaded the 12 set images in set
  order at viewer resolution and they were copied into the repo
  folder. The catalog now stands at **116 prompts, 1113 reference
  images**, with 15 new sample outputs across the three Dec 26–27
  entries (566 total sample outputs across the six sample inputs).

### wool-felt-diorama — Emerson post (fetched 2026-12-28 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Wool-Felt Diorama · 羊毛氈 (no formal English style name
  in the post; ours, to distinguish it from the Sep 12 `wool-felt`
  picture-book style — this one rebuilds the whole scene at full
  frame as a needle-felted diorama), photo set posted **Dec 28, 2026,
  3:44 AM**, companion reel 8:15 AM. Post title: 「水不會濕，因為全變羊毛
  了！這組指令讓照片軟到想伸手摸」.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02TSsqNoDM8AaAc4jfx3YWmVstEy9dPVwj4eqHBDfc6vsRrzU37pQJm7WnFoUrgN9il&id=61580979040009
  — multi-photo set, set ID `pcb.122170987851032634`, marked AI
  content; observed at fetch time (~8:45–8:57 AM Dec 28): 66
  reactions, 1 comment, 7 shares. The full prompt is in the post
  caption itself, under 「GPT 繪圖指令」, after the Chinese
  introduction; the single comment is the author's own, linking
  prompt Skill packs and a Reels portfolio, not the prompt.
  `reference/wool-felt-diorama/prompt.md` keeps a structural summary
  plus this link. Hashtags: #AI繪圖指令 #ChatGPT #羊毛氈 #照片變手作
  #Emersonpost.
- **Companion reel:** https://www.facebook.com/reel/2072453766752993
  (0:22; 4 reactions, 1 comment, 1 share) — identical caption;
  sampled frames are set diptychs (fountain, yellow raincoat, ice
  cave, container ship). No set-external example seen; nothing
  downloaded from the reel. Feed order at fetch: Dec 28
  wool-felt-diorama reel, Dec 28 wool-felt-diorama set, Dec 27
  wire-shadow-memory reel — no other new post, and no new reel-only
  prompt post to skip. Photos-tab check confirmed no feed-hidden set
  newer than Dec 27 beyond this set.
- **Images:** exactly **11** (viewer cycle: stepping Next wrapped
  back to photo 1), saved as
  `reference/wool-felt-diorama/post-01.jpg` … `post-11.jpg` (all
  1086×1448, md5-distinct; post-01 fountain and post-11 yellow
  raincoat visually verified as diptychs in set order). Every image
  is a vertical diptych: original photo on top, below the identical
  scene rebuilt as a handcrafted needle-felted wool diorama — every
  element (water, steam, ice, metal included) made only of dyed wool
  fibers, felt, loose fuzz, stitched seams and embroidery. Subjects:
  1 park fountain jets, 2 man pressure-washing soapy black car
  ("TIEN XANH"), 3 red tractor in green field rows, 4 red-bearded
  barista at espresso machine, 5 woman holding sushi with chopsticks,
  6 pack horses crossing stone bridge, 7 woman walking red city bike
  lane, 8 street guitarist, "PORTLAND" beanie, 9 blue ice cave,
  10 container ship at terminal cranes at dusk, 11 person in yellow
  hooded raincoat before mural wall. Set order (photo-page fbids):
  122170986831032634, 122170987107032634, 122170987155032634,
  122170986549032634, 122170987089032634, 122170986609032634,
  122170987347032634, 122170986579032634, 122170986879032634,
  122170986807032634, 122170987365032634.
- **Fetch note:** the browser downloaded the 11 set images in set
  order at viewer resolution and they were copied into the repo
  folder. The catalog now stands at **117 prompts, 1124 reference
  images**, with 4 new sample outputs for this entry (570 total
  sample outputs across the six sample inputs); the
  millennium-falcon sample generation was declined by the image tool
  and is left unfilled, noted in prompt.md.

### scratch-art — Emerson post (fetched 2026-12-29 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Scratch Art · 刮畫 (scratchboard / crayon scratch art,
  framed as 刮刮樂 scratch-card picture-making; no formal English
  style name in the post — ours), photo set posted **Dec 29, 2026,
  3:47 AM**, companion reel the same morning (shown as "4h ago" at
  fetch). Caption hook: 「原來刮刮樂也可以作圖！刮著刮著，顏色就自己
  透出來」.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02z4xjN27D3HAW6R8HjbrszsntK1vT5groknouzjLZR2TkkM7XprqcKa7KqsAGvpNPl&id=61580979040009
  — multi-photo set, set ID `pcb.122171181141032634`; observed at
  fetch time (~8:45–8:55 AM Dec 29): 36 reactions, 1 comment,
  2 shares. The full prompt is in the post caption itself, under
  「GPT 繪圖指令」, after the Chinese introduction; the single
  comment is the author's own, linking prompt Skill packs, not the
  prompt. `reference/scratch-art/prompt.md` keeps a structural
  summary plus this link. Hashtags: #AI繪圖指令 #ChatGPT #刮畫
  #找回自己 #Emersonpost. Example photos credited in the caption
  to "pexles" [sic].
- **Companion reel:** https://www.facebook.com/reel/1710250407547539
  (0:18; 12 reactions, 1 comment) — sampled frames (tram, chair,
  cat, sewing machine) are set diptychs. No set-external example
  seen; nothing downloaded from the reel. Feed order at fetch:
  Dec 29 scratch-art reel, Dec 29 scratch-art set, Dec 28
  wool-felt-diorama reel — no other new post, and no new reel-only
  prompt post to skip. Photos-tab check confirmed no feed-hidden
  set newer than Dec 27 beyond this set.
- **Images:** exactly **9** (viewer cycle: stepping Next wrapped
  back to photo 1), saved as `reference/scratch-art/post-01.jpg`
  … `post-09.jpg` (all 1086×1448, md5-distinct; post-01 tram and
  post-09 bridge/waterfalls visually verified as diptychs in set
  order). Every image is a vertical diptych: original photo on
  top, below the identical scene re-rendered as scratch art —
  dense scratched crayon/scratchboard hatching revealing saturated
  color beneath a dark coating. No printed titles. Subjects:
  1 green tram on a night street, 2 beige chair against a stone
  wall, 3 rain-covered window with blurred colorful
  shapes/umbrella, 4 harbor with boats/yachts and waterfront town,
  5 sewing machine with thread spools, 6 domed palace/castle by a
  lake, 7 woman in black blazer in golden sunlight, 8 grey cat
  with green eyes, 9 stone bridge before waterfalls. Set order
  (photo-page fbids): 122171179797032634, 122171179341032634,
  122171179839032634, 122171179377032634, 122171179305032634,
  122171179401032634, 122171179281032634, 122171179323032634,
  122171179857032634.
- **Fetch note:** the browser downloaded the 9 set images in set
  order at viewer resolution and they were copied into the repo
  folder. The catalog now stands at **118 prompts, 1133 reference
  images**, with 5 new sample outputs for this entry (576 total
  sample outputs across the six sample inputs).

### minimalist-logo — Emerson post (fetched 2027-01-01 via signed-in browser)

- **Creator:** Emerson post (same profile as above).
- **Style:** Minimalist Logo · 專屬 LOGO / 把照片做兩次減法 ("your own
  personal LOGO" / "doing two rounds of subtraction on a photo"; no
  formal English style name in the post — ours), photo set posted
  **Dec 31, 2026, 9:24 PM**, companion reel **Jan 1, 2027, 3:00 AM**.
  Caption hook: 「你有想過，隨手拍一張照片，也能變成自己的專屬 LOGO
  嗎？」.
- **Photo post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0385sThiaCU2VGhs7GrPFFKKPnDCbfpvFE7eE4cNtFGfLUeCeNmX1kKU29a4A31Mscl&id=61580979040009
  — multi-photo set, set ID `pcb.122171712915032634`; observed at fetch
  time (Jan 1, 2027, ~8:45 AM): 179 reactions, 3 comments, 53 shares,
  AI-content label shown. The full prompt is in the post caption itself,
  under 「GPT 繪圖指令」, after the Chinese introduction; the author's
  comment only links Skill packs / prompt pack / Reels portfolio /
  coffee sponsorship, not the prompt.
  `reference/minimalist-logo/prompt.md` keeps a structural summary plus
  this link. Hashtags: #AI繪圖指令 #ChatGPT #品牌設計 #極簡
  #Emersonpost.
- **Companion reel:** https://www.facebook.com/reel/1217143434156939
  (Jan 1, 2027, 3:00 AM, 0:33; 10 reactions, 1 share; music "Miyako
  Miyako · Morning Serenity", no caption text) — sampled frames
  (green-hat woman/logo, yellow train, "Hello May", temple) are set
  images. No set-external example seen; nothing downloaded from the
  reel. Feed order at fetch: Jan 1 minimalist-logo reel, Dec 31
  minimalist-logo set, Dec 29 scratch-art reel — no other new post,
  and no new reel-only prompt post to skip. Photos-tab check confirmed
  no feed-hidden set newer than Dec 29 beyond this set.
- **Images:** exactly **9** (viewer cycle: stepping Next wrapped back
  to photo 1), saved as `reference/minimalist-logo/post-01.jpg` …
  `post-09.jpg` (all 1086×1448, md5-distinct; post-01 woman at railing
  and post-09 temple visually verified in set order). Every image is a
  vertical three-stage sequence on white joined by downward arrows:
  original photo, flat colour-block illustration (texture, lighting and
  fine detail stripped, characteristic colours/shapes/contours kept),
  then a further-reduced minimalist logo. Subjects: 1 woman in black
  dress/glasses at railing, 2 woman in green wide-brim hat holding
  paintbrush, 3 vintage sewing machine with red/green thread, 4 yellow
  train on curved tracks, 5 fountain with paddle boats, 6 espresso
  machine / steaming milk, 7 "Hello May" lettering with bird and
  flower, 8 bento box meal, 9 ornate multi-tier temple. Set order
  (photo-page fbids): 122171711865032634, 122171711907032634,
  122171712129032634, 122171712249032634, 122171712549032634,
  122171712201032634, 122171711883032634, 122171712453032634,
  122171712339032634.
- **Fetch note:** the browser downloaded the 9 set images in set order
  at viewer resolution and they were copied into the repo folder. The
  catalog now stands at **119 prompts, 1142 reference images**, with 5
  new sample outputs for this entry (581 total sample outputs across
  the six sample inputs).

### Roundup post — 五款照片生圖懶人包｜第二輯 (noted 2026-11-25; one style filed, four repeats)

### Roundup post — 五款照片風格指令懶人包 (noted 2026-11-23, not filed as an entry)

- **Post:** photo set posted **Nov 23, 2026** (~3:21 AM; author's
  comment timestamped Nov 23, 2026, 3:21 AM), set ID
  `pcb.122164195839032634`, first photo
  https://www.facebook.com/photo/?fbid=122164195755032634&set=pcb.122164195839032634.
  Observed: 98–99 reactions, 1 comment, 18 shares. The post
  presents the 5 most popular photo-translation styles so far, ranked
  by views, so readers don't have to search post by post; the #1
  style is 磨砂玻璃. The full prompt for each style is in that
  photo's caption, not in the post body; the author's comment links
  a free downloadable "SKILL 懶人包" (portaly.cc/Emersonpost) for use
  with ChatGPT.
- **The 5 styles, in set order, are all already archived** — no new
  entry was filed for this roundup: (a) 視覺越界 (`out-of-frame`,
  "AFTER RAIN"), (b) 磨砂玻璃 (`frosted-glass`, "CITY CONTRAST"),
  (c) 不對稱放大 (`asymmetric-enlargement`, "JUST SHOOT"), (d)
  復古極簡插畫 (`clean-illustration`, "STREET KITCHEN" No. 09),
  (e) 安靜線條 — the fifth photo is the **already-archived
  `fine-line-poster` post-01** (Hualien coastal road meeting the sea,
  handwritten phrase 「前方是海，再等一下，就出發。」), re-presented
  under the roundup's label 安靜線條. Verified by exact subject +
  phrase match against `reference/fine-line-poster/prompt.md`; the
  caption's prompt text is the fine-line-poster prompt. Do not file
  安靜線條 as a separate entry.

### Roundup post — 五款照片生圖懶人包｜第二輯 (noted 2026-11-25; one style filed, four repeats)

- **Post:** photo set posted **Nov 25, 2026** (~3:34 AM; author's
  first comment timestamped Nov 25, 2026, 3:34 AM), set ID
  `pcb.122164797153032634`, first photo
  https://www.facebook.com/photo/?fbid=122164797081032634&set=pcb.122164797153032634.
  Observed: 87 reactions, 3 comments, 16 shares (Nov 25, 2026,
  9:02 AM). The post presents the #6–10 most-viewed photo
  transformation styles as a second collection, following the
  Nov 23 roundup's #1–5; the full prompt for each style is in
  that photo's caption, not in the post body; the author's first
  comment links a free downloadable "SKILL 懶人包｜第二輯"
  (portaly.cc/Emersonpost).
- **The 5 styles, in set order:** ⑥ 扁平幾何人物 is filed as its
  OWN entry (`flat-geometric-figures` — see above; its only known
  posting is this roundup). The other four are re-presentations
  of already-archived styles — no new entry was filed for them:
  (a) ⑦ 留白小插畫 is `white-space-illustration` (Oct 31, 2026),
  a different example (elderly woman with a transparent umbrella
  on a blue bench in a rainy seaside bus shelter, "Somewhere by
  the Sea"); (b) ⑧ 明亮色塊插畫 is `bright-illustration`
  (Oct 16, 2026), a different example (street-puddle reflection,
  "AFTER THE RAIN" No. 12); (c) ⑨ 墨痕拓印 is `ink-rubbing`
  (Sep 29, 2026), a different example (woman looking up,
  「仰望」 "GAZE AT THE SKY"); (d) ⑩ 抽象水粉 is
  `abstract-gouache` (Oct 27, 2026) — the SAME example (elderly
  couple with yellow shared bikes), confirmed by the photo
  caption's link to the original reel
  (https://www.facebook.com/reel/2370054277063310). Only photo ⑩'s
  caption links to an original post; photos ⑥–⑨ carry only the
  style title and the prompt. No companion reel for this roundup
  post was seen.

### Loop completion survey (2026-10-23, batch 17)

The browser surveyed the rest of the profile to its oldest posts
(Sep 23, 2025). Findings:

- The set-bearing photo-transformation prompt era runs **Aug 19,
  2026 (geometric-poster group set) → Oct 22, 2026** and is now fully
  archived: **50 prompts, 482 reference images**.
- Duplicates resolved without downloads: an **Aug 21, 2026 紙雕 set**
  (`pcb.122147928831032634`) is an earlier posting of the archived
  paper-carving style (different examples — Paris, Venice, waterfall —
  not downloaded, per the duplicate rule); an **Aug 19, 2026 profile
  posting** duplicates the geometric-poster group set.
- Below August: July layout/font-catalog posts (text-brief templates,
  not photo transformations), June–March essays and doodle explainers,
  a February product-ad post — no archivable sets.
- Prompt posts WITHOUT a multi-photo set (not archived under the
  set-only rule; flagged for a possible directed follow-up): Apr 24,
  2026 JSON style-template post (photo-graffiti-doodle, 2 photos);
  Jan 24, 2026 "Porcelain Luminous Skin prompt" (2 photos); Jan 20,
  2026 "Tea Style / No-Makeup Makeup prompt" (2 photos); Jan 19, 2026
  interior time-lapse video prompt; Jan 16, 2026 cinematic-style video
  prompt.
- **clean-illustration reconciliation closed negatively:** no earlier
  set-bearing posting of the Oct 8, 2026 reel-only style exists
  anywhere on the profile. It remains the catalog's only reel-only
  entry.
- One multi-photo post was not opened: the Oct 26, 2025 album
  (~6 photos) — no prompt indicators in any feed render; it sits
  among personal essay posts.
- **Correction (2026-10-23):** the Oct 26, 2025 album was opened at
  the user's direction and IS a prompt post — six Google AI Studio
  (Nano Banana) cinematic-portrait prompts printed in its caption,
  with a 6-photo set — and the user chose to archive it as
  `cinematic-portraits` (bringing the catalog to **51 prompts, 488
  reference images**). The survey's "no archivable sets below
  August" finding is corrected accordingly; its other findings
  stand. Prompt-sharing on this profile therefore reaches back to
  Oct 2025, ~10 months before the poster era.

## Adding a prompt

1. Fetch the post with the browser (see above) and create
   `reference/<style-slug>/` with `prompt.md` and **all** post images.
2. Log the post in the Source post log above.
3. Add an entry to `prompts` in `index.json`:
   `slug`, `name`, `name_original` (if not English), `author`,
   `source_url`, `reference_image` (first post image), `reference_images`
   (all post images, in order), `prompt_file`, `summary` (1–2 sentences).
4. If sample inputs already exist, generate an output for the new prompt
   for each input, add it to that sample's `outputs` map, and record it
   in that sample's `generations.json`.

## Adding a sample input

1. Create `samples/<input-slug>/` with the photo as `input.<ext>`.
2. Generate one output per prompt in the collection, saved as
   `<style-slug>.<ext>` in the same folder.
3. Create `generations.json` in the same folder (schema below).
4. Add an entry to `samples` in `index.json`: `slug`, `title`, `input`,
   `generations_file`, and `outputs` mapping each prompt slug to its
   output path.

## Sample generation rules

- Generated outputs are **full-frame transformations** of the input.
  Do **not** bake the original photo into the generated image as a panel
  (no top/bottom split poster, no embedded original, no title text the
  site does not ask for) — the site displays the original separately,
  stacked **on top of** the outputs, so an embedded copy is a duplicate.
  (This overrides the source prompt's own poster layout when it asks
  for one; keep the style, drop the split.)
- Record **every** generation, including superseded ones, in the
  sample's `generations.json`:

```json
{
  "input": "input.jpg",
  "generations": [
    {
      "prompt_slug": "frosted-glass",
      "output": "frosted-glass.webp",
      "model": "Muse Image (Meta)",
      "generated_at": "2026-10-22T09:19:29-07:00",
      "tokens_used": null,
      "current": true,
      "notes": "What this version is; why it superseded an earlier one."
    }
  ]
}
```

  - `model`: the image model/tool that generated the picture.
  - `generated_at`: ISO 8601 timestamp with timezone.
  - `tokens_used`: a number when the generator reports one, otherwise
    `null` (the Muse image pipeline does not report token counts).
  - `current`: exactly one generation per `prompt_slug` is current —
    the file on disk / in `index.json`.

## Rules

- Attribute the creator and link the source post in `prompt.md` and in
  `index.json`; summarize long prompt text and link to its source rather
  than copying it wholesale.
- Translate non-English introductions/captions into English in
  `prompt.md`; keep the original alongside the translation where short.
- Slugs: kebab-case, max 3 words, no dates or author names.
- Commit images in web-friendly formats (jpg/png/webp); keep individual
  files under ~1 MB where practical.
- The site must keep working as plain static files: no build tools, no
  external assets, no frameworks.


## Model comparison outputs

Keep the existing canonical `outputs` map and `current` records intact when
adding a comparison model. Save additional images as `<style-slug>.gpt.webp`
(or the appropriate provider suffix). Append ledger records with `current: false`
and `comparison: true`; the gallery reads these alongside canonical outputs.
Archive rejected attempts with `comparison: false` and the reason in `notes`.
Record exact `prompt_text`, source `prompt_sha` and `input_sha` when available,
and report unavailable model versions, seeds and token counts honestly.
GPT comparisons use the archived structural summaries and a full-frame override,
not the creator's unarchived verbatim prompt. WebP outputs use quality 95 without
resizing; the transform is generated by the image model, then encoded for the site.
Do not chain transformations through previous generated images. Each request must
receive the original photograph. Concurrent requests may share one fixed source
attachment; do not rely on images emitted inside a still-running tool loop to
replace the image tool's conversation attachment.

Comparison records are non-canonical model observations, not approvals. Keep
first-pass instruction-following failures visible for quality comparison and
record review findings honestly. Do not silently replace a first-pass result or
claim that an unreviewed image obeys all layout rules; log every retry.

If an interrupted experiment did not retain its image or exact timestamp,
record `status: discarded`, `output: null`, `generated_at: null`,
`current: false`, `comparison: false`, and an explicit reason instead of
inventing a file path or timestamp.

When a manifest-listed legacy output lacks a current ledger entry, record its
provider as `Unknown (legacy output)` with an unavailable generation timestamp.
Do not infer a provider from other images, a filename, or surrounding entries.

Never overlap generation batches from different source photos. Withhold all
image results until every request for one fixed source has completed; progress
updates during a batch must be text-only. Review the resulting contact sheet
before admitting any output as a valid source-photo comparison.

Before treating legacy model metadata as unknown, inspect historical ledgers.
Restore an old record only when its output file's Git blob SHA still matches
the current image; record the source commit and verification hash.
