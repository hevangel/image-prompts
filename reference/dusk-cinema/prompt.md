# Dusk Cinema — 黃昏電影

- **Style slug:** `dusk-cinema`
- **Name:** Dusk Cinema — 黃昏電影 ("dusk movie"; also hashtagged 黃昏插畫, "dusk illustration" — the post gives no separate English style title). The post's headline is 「不用等夕陽！這組指令把任何照片，都畫成黃昏的電影畫面」 ("No need to wait for sunset — this prompt turns any photo into a dusk movie frame").
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02Amvhg2PnwrE4SMSjqQEmzhfLPRzg238bZTQGwMEgXgER4yKyfp2X2VhKcUYHx5B1l&id=61580979040009 — photo set posted **Dec 21, 2026, 7:27 AM** (set `pcb.122169803121032634`); observed at fetch time (~8:46 AM Dec 21): 32 reactions, 1 comment, 2 shares. The full GPT prompt (in English) is in the post caption itself, after the Chinese introduction and under 「GPT 繪圖指令」; the author's first comment (Dec 21, 7:28 AM) contains only portfolio / free-prompt-collection links, no prompt text. Hashtags: #黃昏電影 #黃昏插畫 #照片轉插畫 #AI繪圖 #ChatGPT指令 #EmersonPost.
- **Companion reel:** none yet for this style — at fetch time the newest reel on the profile was the Dec 21 "111 天，1,003 幅作品" roundup reel (https://www.facebook.com/reel/1995660855152061, a stats/roundup post, not a new style), followed by the Dec 18 watercolor reel (https://www.facebook.com/reel/1182977730890238), a delayed companion to the Dec 14 dreamy-watercolor-journal set; there is no dusk-cinema companion reel to frame-check, and no reel-only prompt post newer than the banknote-wave-lines set exists.
- **Reference images:** 8 — `post-01.jpg` … `post-08.jpg`, downloaded at the highest rendition the viewer serves (1086×1448). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo; the Photos tab's 8 newest uploads are exactly this set. No image carries any printed title.
- **Collected:** Dec 21, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 8 post images

Every image is a vertical diptych: the original photograph on top, below it the same scene redrawn as a cinematic flat color-block illustration at dusk — diagonal golden light, indigo shadows, pink-purple sky.

1. `post-01.jpg` — Wet tree-lined street, pedestrians with umbrellas, puddle reflections.
2. `post-02.jpg` — Woman in a wide-brim straw hat, eyes closed, hand on hat.
3. `post-03.jpg` — Arched seaside pier with birds and two figures.
4. `post-04.jpg` — Wet city street with tram tracks, parked car, oncoming lights.
5. `post-05.jpg` — Worker scattering shells/feed on tidal flats, sack on shoulder.
6. `post-06.jpg` — Pier over calm water at sunset, hills behind.
7. `post-07.jpg` — Woman in profile on a beach, hand in hair.
8. `post-08.jpg` — Sailboat on water with mountains and overhanging leaves.

Set order (photo-page fbids): 122169802245032634, 122169802563032634, 122169801915032634, 122169801933032634, 122169802551032634, 122169802149032634, 122169801849032634, 122169802455032634.

## The prompt

The full prompt sits in the set post's caption, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads any photo, and gets a before/after diptych in which the scene is moved to dusk. The prompt's rules, in brief:

- **Layout.** A vertical 3:4 diptych of two exactly equal top/bottom halves with identical crop, scale and positions so they align: the uploaded photo untouched on top (no filter, no repainting, edge to edge, no border or margin), the dusk illustration below.
- **Fidelity.** The lower half redraws the identical scene — same people, poses, buildings, objects, camera angle and composition; nothing added, removed or rearranged — but always at dusk, even if the original was daytime, overcast or rainy.
- **Dusk treatment.** Bold diagonal golden-orange light rays and long shadows; golden-orange highlights, a pink-purple sky, deep indigo-blue shadows, warm rim light on silhouettes. The sky is simplified into flat pink/orange/purple bands with a few elongated clouds and a low sun glow, even if the original sky was plain; reflections (wet ground, water, glass) mirror the dusk colors.
- **Rendering.** Simple flat shapes and large color blocks, minimal linework, no outlines or hatching, smooth color transitions, soft painterly edges, subtle grain, detail simplified away.
- **Prohibitions.** No text, watermark, signature, logo, border or frame; no photorealism, 3D-render or anime look in the lower half.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): he loves the last ten minutes before sunset — the light slants in, shadows stretch long, and even an ordinary street looks like a movie frame — but that moment is hard to catch every day. This prompt moves that moment into any photo: overcast, rainy or midday shots all become dusk, with golden light cutting in diagonally, indigo-blue shadows, a pink-purple sky, and detail simplified into large color blocks. No need to wait for sunset or go to the seaside; an everyday photo can be frozen at the day's most beautiful moment. The steps follow (open ChatGPT, upload a photo, paste the prompt below), with his portfolio and free-prompt collection in the first comment and Stars tipping instructions after.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the dusk-cinema treatment as a standalone full image, with no embedded original photo and no title text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
