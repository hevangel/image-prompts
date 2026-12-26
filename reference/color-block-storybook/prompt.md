# Color-Block Storybook — 色塊繪本

- **Style slug:** `color-block-storybook`
- **Name:** Color-Block Storybook — 色塊繪本 (also hashtagged 照片變插畫, "photo into illustration"; the post gives no separate English style title).
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid021M1GdiAAYqAWej16wTWMcLqAgJXQaWfNBjtJjVtXjZKYFZxRn6YJmVM3B9J63cBJl&id=61580979040009 — photo set posted **Dec 26, 2026, 1:13 AM** as shown by Facebook (set `pcb.122170716129032634`); observed at fetch time (~8:45–8:51 AM Dec 26): 64 reactions, 1 comment, 6 shares. The full prompt (in English) is in the post caption itself, after the Chinese introduction. Hashtags include #AI繪圖指令 #ChatGPT #色塊繪本 #照片變插畫 #Emersonpost.
- **Companion reel:** https://www.facebook.com/reel/1739828181190292 (Dec 26, 2026, 1:21 AM, 0:18, music "M.Sasuke · half asleep"; 34 reactions, 1 comment, 10 shares) — identical caption; sampled frames are all set diptychs, no set-external example, nothing downloaded from the reel. No other new post sits between this style and the Dec 25 reminiscence-poster set below it in the feed, and there is no new reel-only prompt post to skip.
- **Reference images:** 9 — `post-01.jpg` … `post-09.jpg`, downloaded at the highest rendition the viewer serves (1086×1448). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo (the feed grid's "+5" overcounts).
- **Collected:** Dec 26, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 9 post images

Every image is a vertical diptych: the original photograph on top, below it the same scene reinterpreted as a quiet modern picture-book illustration built from large flat interlocking polygonal color facets.

1. `post-01.jpg` — Old white house with hanging laundry, wall meters and a wash trough.
2. `post-02.jpg` — Woman in an orange dress with a straw hat on a beach, back view.
3. `post-03.jpg` — Golden autumn aspens and pines by a pond.
4. `post-04.jpg` — Harbor breakwater with a small lighthouse, castle hill behind.
5. `post-05.jpg` — Alpine wooden cabins in a meadow under snowy peaks.
6. `post-06.jpg` — Artist painting a graffiti mural of a purple-haired woman.
7. `post-07.jpg` — Coastal rock arch over a turquoise sea.
8. `post-08.jpg` — White cliffs and a grassy headland over the sea.
9. `post-09.jpg` — Dark SUV with red roof luggage by a highland lake, snow-capped mountain behind.

Set order (photo-page fbids): 122170714551032634, 122170714785032634, 122170714875032634, 122170714533032634, 122170714311032634, 122170714503032634, 122170714287032634, 122170714269032634, 122170714821032634.

## The prompt

The prompt sits in the set post's caption, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads a photo, and gets a vertical 3:4 full-bleed diptych of two equal stacked panels with no border, margin or gap. The prompt's rules, in brief:

- **Top half.** The original photograph reproduced faithfully — same subject, composition, camera angle, lighting, colors and proportions; no cropping, rearrangement, added or removed elements, or beautifying filters.
- **Bottom half.** The exact same scene as a quiet modern picture-book illustration of large flat interlocking polygonal color facets (like cut colored paper / low-poly), with soft matte gouache-like texture, visible paper grain, subtle dry-brush edges, gentle tonal shifts within facets, and simplified rounded shapes for clouds, foliage, water and clothing.
- **Fidelity.** Composition, subject placement, horizon, perspective, proportions and object count match the top photo exactly; every major element is simplified, never removed, merged or invented. People keep pose, clothing and hair color but become faceless, minimally-featured storybook figures.
- **Palette and mood.** Warm, low-saturation, sunlit and harmonious — muted blues, warm beige, soft greens, gentle orange accents — with a serene, nostalgic mood.
- **Text and exclusions.** No readable text, letters, numbers, logos, watermarks, signatures, captions or speech bubbles anywhere (lettering in the photo becomes abstract plain color shapes); no outlines or heavy black linework, no gradients, gloss, 3D, photorealism or anime in the bottom panel, and no extra panels or frames. If no photo is attached, the model should ask for one instead of inventing a scene.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): just-right facets, softly-spoken colors, a just-right comfort. Photos often feel unremarkable when they are taken, yet years later they tug at the heart — the beach shot, a lone figure quietly watching the sea, and the old-house shot, with its hanging laundry, wall meters and doorway wash trough, ordinary daily scenery that now feels like opening a childhood storybook. This treatment does not invent a new story for the photo; it simply re-savors the original story another way.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the faceted color-block storybook illustration as a standalone full image, with no embedded original photo and no text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
