# Wire & Shadow Memory — 線與影之間

- **Style slug:** `wire-shadow-memory`
- **Name:** Wire & Shadow Memory — 線與影之間 ("between line and shadow"; the English name is the author's, from his comment on the set).
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02eRa4peQ812wHoxevzcRyZxb2AkA7qXcAHG2QQirALcof64XQFqQDJSQfANvsLyoMl&id=61580979040009 — photo set posted **Dec 27, 2026, 6:04 AM** as shown by Facebook (set `pcb.122170878147032634`); observed at fetch time (~8:45–8:54 AM Dec 27): 64 reactions, 4 comments, 11 shares. The full prompt (in English) is in the post caption itself, after the Chinese introduction; the author's comment (Dec 27, 6:05 AM) only names the style and repeats the hashtags. Hashtags include #AI繪圖指令 #鐵線藝術 #照片轉插畫 #線條美學 #生活美學 #ChatGPT生圖 #創意指令 #EmersonPost.
- **Companion reel:** https://www.facebook.com/reel/1743764050656878 (Dec 27, 2026, 6:14 AM, 0:28; 10 reactions, 2 comments, 3 shares at fetch) — same caption; sampled frames are set diptychs plus **one set-external example** at ~0:07, a windmill in a tulip field in the same wire style, which is not in the photo set and was not downloaded. Below this pair in the feed sits the Dec 26 evening two-style post (`warm-light-storybook` + `miniature-book-city`, archived the same day), then the already-archived Dec 26 color-block-storybook pair; no reel-only prompt post to skip.
- **Reference images:** 12 — `post-01.jpg` … `post-12.jpg`, downloaded at the highest rendition the viewer serves (1086×1448, md5-distinct). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo.
- **Collected:** Dec 27, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 12 post images

Every image is a vertical diptych: the original photograph on top, below it the same scene rebuilt as a minimalist black iron-wire sculpture mounted on a warm-white wall, its thin bent-wire outlines casting delicate shadows.

1. `post-01.jpg` — Monstera in a mug-shaped pot on a windowsill.
2. `post-02.jpg` — Cactus and plant in white bowls.
3. `post-03.jpg` — Desk calendar ("4 Apr. 2027").
4. `post-04.jpg` — Umbrella figure and dead trees by sunset water.
5. `post-05.jpg` — Campsite kettle, stove and mug by a lake.
6. `post-06.jpg` — Woman in a flat cap and red scarf.
7. `post-07.jpg` — Erasmus Bridge / Rotterdam waterfront.
8. `post-08.jpg` — Silhouetted man and crane.
9. `post-09.jpg` — Riverside stair bridge and city skyline ("40" sign).
10. `post-10.jpg` — Hands playing an acoustic guitar.
11. `post-11.jpg` — Train on converging tracks.
12. `post-12.jpg` — Outfit flat-lay ("CHILE" tee, sneakers).

Set order (photo-page fbids): 122170875849032634, 122170875825032634, 122170875861032634, 122170877397032634, 122170876131032634, 122170876161032634, 122170876599032634, 122170877331032634, 122170876737032634, 122170876803032634, 122170877019032634, 122170877457032634.

## The prompt

The prompt sits in the set post's caption, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads a photo, and gets one vertical 3:4 poster of two exactly equal stacked halves with no border, margin, frame or caption. The prompt's rules, in brief:

- **Top half.** The uploaded photo preserved unchanged — proportional scaling only; no cropping, stretching, recoloring or redrawing.
- **Bottom half.** The same scene rebuilt as a minimalist black-iron-wire sculpture mounted on a warm-white textured wall: thin continuous bent-wire outlines, mostly monochrome with at most a restrained hint of the original color, soft natural side light casting delicate wire shadows, generous negative space, a calm gallery feel.
- **Fidelity.** Subjects, poses, objects, composition, viewpoint and proportions are preserved; nothing is added, removed or moved, and the two panels stay aligned — fidelity over decoration.
- **Text and exclusions.** No new text, labels, logos or watermarks; only text already present in the photo may remain.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): one wire, a few shadows — how can a memory become three-dimensional again? This set of instructions hangs the picture on a white wall as a keepsake; that monstera is really lovely. I hand the photo to the wire, and the shadows fill in the emotion. It is simple: upload a photo, paste the instruction below, and let the picture grow its own lines. Anyone who tries it is invited to post their result in the comments.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the black-wire-on-warm-white-wall sculpture as a standalone full image, with no embedded original photo and no text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
