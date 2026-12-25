# Reminiscence Poster — 追憶海報

- **Style slug:** `reminiscence-poster`
- **Name:** Reminiscence Poster — 追憶海報 (also hashtagged 雙色印刷, "two-color printing"; the post gives no separate English style title).
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02T7KtgLvBkNUgX8sB9ejLauqZpx81JKeiSWyLPH6Dxb1jVw3iRaLW3ShL2bE8JeFKl&id=61580979040009 — photo set posted **Dec 25, 2026, 2:22 AM** as shown by Facebook (set `pcb.122170561593032634`, AI-content label); observed at fetch time (~8:45–8:51 AM Dec 25): 69 reactions, 2 comments, 11 shares. The full prompt (in English) is in the post caption itself, after the Chinese introduction; the author's first comment is a skill-pack / support pointer, not prompt text. Hashtags include #AI繪圖指令 #ChatGPT #雙色印刷 #追憶海報 #Emersonpost.
- **Companion reel:** none yet at fetch time — no reel for this style sits between the set and the Dec 24 fog-glass posts below it in the feed, so there was no same-style reel to frame-check. The one intervening post is an unrelated reel-only 死魚眼 ("dead fish eyes") chibi post (Dec 24, 2026, 7:11 PM, https://www.facebook.com/reel/1646702207208983), skipped under the set-only rule; its prompt lives in an older original post linked from its first comment.
- **Reference images:** 11 — `post-01.jpg` … `post-11.jpg`, downloaded at the highest rendition the viewer serves (1086×1448). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo (the feed grid's 5 thumbnails + "+7" overcounts). Each lower panel carries one small handwritten blue-script English phrase of two or three words.
- **Collected:** Dec 25, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 11 post images

Every image is a vertical diptych: the original photograph on top, below it the same subject redrawn as a minimalist two-color (indigo-blue + warm ochre) line-and-stipple illustration on warm cream paper, with large negative space and a small handwritten phrase.

1. `post-01.jpg` — Woman in a white tee and denim shorts walking barefoot on a beach toward the sea, "Keep going".
2. `post-02.jpg` — Woman in a white turtleneck against a concrete wall, low angle, "Hold my ground".
3. `post-03.jpg` — Man in a wide-brim hat eating steaming noodles with chopsticks, "A warm bite".
4. `post-04.jpg` — Couple side by side with laptops in a café booth, "Focus together".
5. `post-05.jpg` — Boat on a turquoise sea near a small lighthouse on rocks, "Sail away".
6. `post-06.jpg` — Man writing in a notebook at a night café window, "Just writing".
7. `post-07.jpg` — Two hikers resting against a stone mountain cabin, "Take a break".
8. `post-08.jpg` — Couple embracing on a rock by a golden-lit lake, "Right here".
9. `post-09.jpg` — Camper van parked on a rocky seashore, "Keep going".
10. `post-10.jpg` — Rusty vintage sedan with a roof rack, "Still runs".
11. `post-11.jpg` — Aerial view of an autumn-orange forested island in a lake, "Find peace".

Set order (photo-page fbids): 122170558407032634, 122170559361032634, 122170558017032634, 122170558539032634, 122170558809032634, 122170559397032634, 122170558071032634, 122170559139032634, 122170558503032634, 122170559421032634, 122170557969032634.

## The prompt

The prompt sits in the set post's caption, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads a photo they cannot bear to delete, and gets a quiet, postcard-like poster of it. The prompt's rules, in brief:

- **Layout.** A strictly vertical 3:4 premium minimalist poster split into two stacked halves: the uploaded photo full-bleed on top, the reinterpretation below.
- **Fidelity.** The lower half keeps the same subject, pose and composition, with background clutter removed.
- **Treatment.** The subject is redrawn as a minimalist two-color line illustration — indigo-blue plus warm ochre — on warm cream paper, with large negative space and a grainy print texture.
- **Text.** One small handwritten blue-script English phrase of two or three words in the lower half ("Keep going", "Find peace"); no other text and no border.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): put the excess down, and our everyday life can be this calm. Our days are packed full and our messages never end, and our photos are as crowded as our lives, without a gap anywhere. But looking back, what actually matters to us was always just that person, that trip, that meeting, and the words we never said aloud at the time. This prompt keeps the photo's protagonist and redoes them in line and two simple colors, leaving one large stretch of blank space and adding one small phrase — like a poster, and like a postcard written to yourself. A reminder: let go of the excess in moderation, and life gets a little calmer.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the two-color line illustration on cream paper as a standalone full image, with no embedded original photo and no handwritten phrase or other text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
