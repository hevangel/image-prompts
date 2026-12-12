# Contour Line Art — 等高線藝術

- **Style slug:** `contour-line-art`
- **Name:** Contour Line Art — 等高線藝術 ("contour-line art"). The post's headline is ("What the geography teacher may not have taught: contour lines can be played with like this!"), and the caption names the style 「等高線藝術」.
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0MNSxQ59g5WLiFeR3S9UocQPK1abjGejzou59GDoqJpvi4oDUeR8nmZ4VMgXoaeNJl&id=61580979040009 — photo set posted **Dec 11, 2026, 7:00 PM** (set `pcb.122168025951032634`). The full English GPT prompt is at the end of the post caption under 「▍ChatGPT 繪圖指令」, and repeated identically in the author's first comment (Dec 11, 2026, 7:01 PM). Observed at fetch time (~8:45 AM Dec 12): 121 reactions, 8 comments, 14 shares. No example-photo credit is stated. Hashtags: #AI繪圖 #AI指令 #ChatGPT #等高線藝術 #極簡插畫 #照片轉譯 #Emerson.
- **Companion reel:** none yet — at fetch time the newest reel on the profile was the Dec 11, 5:35 PM companion reel to the already-archived `bauhaus-munch-emotion` set (https://www.facebook.com/reel/2440990669641677/), verified on the Reels tab, so there is no contour-line companion reel to frame-check and no set-external example. No reel-only prompt post newer than the bauhaus set exists.
- **Reference images:** 8 — `post-01.jpg` … `post-08.jpg`, downloaded at the highest rendition the viewer serves (1086×1448). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo.
- **Collected:** Dec 12, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 8 post images

Image 1 is a composite contact sheet (2 columns × 4 split examples); images 2–8 are vertical split posters: the original photograph on top, the contour-line reinterpretation below. The contact sheet includes two examples not present as individual set images (a city bridge skyline, and a man with a suitcase by a car with its trunk open), while the foggy-road van (image 7) appears individually but not in the sheet.

1. `post-01.jpg` — Composite contact sheet of eight split examples: city bridge skyline, white arched chapel, curved harbor pier, white building with black door, ocean sunset, coastal sunset mountain, man with suitcase by open car trunk, night bay light trails.
2. `post-02.jpg` — Golden coastal sunset with a mountain headland, sun and small boat; below, the same scene in flowing contour lines.
3. `post-03.jpg` — White building with a black arched door, a man on his phone walking past; below, the contour remake.
4. `post-04.jpg` — Orange-and-blue ocean sunset over a rocky shore with a distant island; below, the remake.
5. `post-05.jpg` — Aerial curved harbor pier and coastal town; below, the remake.
6. `post-06.jpg` — White arched chapel/pavilion on water with its reflection under a blue sky; below, the remake.
7. `post-07.jpg` — Foggy road with a white van, power lines and pylons; below, the remake.
8. `post-08.jpg` — Night coastal bay with town lights and road light trails; below, the remake.

Set order (photo-page fbids): 122168025357032634, 122168025435032634, 122168025507032634, 122168025591032634, 122168025669032634, 122168025741032634, 122168025813032634, 122168025885032634.

## The prompt

The full prompt sits at the end of the set post's caption, in English, under 「▍ChatGPT 繪圖指令」, and again, identical, in the author's first comment. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the English prompt into ChatGPT, uploads a photo, and gets a before/after poster. The prompt's rules, in brief:

- **Role and format.** Turn the uploaded photo into a vertical 3:4 poster with two exactly equal halves, edge to edge, no border or divider: the top half is the original photo unchanged (only proportional scaling / minimal cropping), the bottom half is the reinterpretation. If no photo is attached, ask for one.
- **Style.** The identical scene — same subjects, poses, proportions and spatial layout — redrawn as minimalist topographic / modernist artwork on subtly grained matte paper, built from thin flowing contour lines that densify around key features and shadows and spread out in open areas, so line density carries outline, light and volume the way a map's contour lines carry terrain height.
- **Color and blocks.** The palette is limited to 1–2 signature colors sampled from the photo plus warm off-white. Solid geometric blocks appear only where they follow structures already in the scene.
- **Prohibitions.** No added decorative circles, semicircles, ellipses or sun discs and no unrelated shapes (naturally occurring round objects are preserved, not enlarged or duplicated); no text, numbers, map labels, grids, compasses or new objects.

> Full prompt text: see the post caption and the author's first comment on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): remember the dense, winding contour lines in geography textbooks? They used to show how high a mountain is; now they can draw your own everyday photos. This is a set of 「等高線藝術」 (contour-line art) AI drawing prompts: just as a map uses lines to show terrain rising and falling, these prompts use the density of lines to draw a photo's outlines, light and sense of volume, paired with one or two representative colors taken from the original image. Simple lines can make a familiar photo feel full of art. Usage is three steps — open ChatGPT, upload a favorite photo, and copy the prompt at the end of the post — and, as the caption puts it, every photo hides a map waiting to be drawn. It closes with a like/follow/share invitation and notes about the first comment and sponsorship.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, concert-stage, taco-truck-dog, millennium-falcon), following the repo's standing sample rule: full-frame transformations only — the source prompt's split-poster layout is adapted, keeping the contour-line treatment as a standalone full image, with no embedded original photo and no title text. The millennium-falcon sample was generated with a generically worded request (no franchise or ship names). Each output is registered in its sample's `generations.json` and outputs map in `index.json`.
