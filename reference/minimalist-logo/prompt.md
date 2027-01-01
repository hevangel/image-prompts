# Minimalist Logo — 專屬 LOGO（把照片做兩次減法）

- **Style slug:** `minimalist-logo`
- **Name:** Minimalist Logo — 專屬 LOGO / 把照片做兩次減法 ("your own personal LOGO" / "doing two rounds of subtraction on a photo"; the English name is ours). Caption hook: 「你有想過，隨手拍一張照片，也能變成自己的專屬 LOGO 嗎？」 ("Have you ever thought a casual snapshot could become your own personal LOGO?").
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0385sThiaCU2VGhs7GrPFFKKPnDCbfpvFE7eE4cNtFGfLUeCeNmX1kKU29a4A31Mscl&id=61580979040009 — photo set posted **Dec 31, 2026, 9:24 PM** as shown by Facebook (set `pcb.122171712915032634`); observed at fetch time (Jan 1, 2027, ~8:45 AM): 179 reactions, 3 comments, 53 shares, AI-content label shown. The full prompt is in the post caption itself, under 「GPT 繪圖指令」, after the Chinese introduction; the author's comment only links free Skill packs / prompt pack / Reels portfolio / coffee sponsorship, not the prompt. Hashtags: #AI繪圖指令 #ChatGPT #品牌設計 #極簡 #Emersonpost.
- **Companion reel:** https://www.facebook.com/reel/1217143434156939 (Jan 1, 2027, 3:00 AM, 0:33; 10 reactions, 1 share; music "Miyako Miyako · Morning Serenity", no caption text) — same style; sampled frames (green-hat woman/logo, yellow train, "Hello May", temple) are all set images, no set-external example seen. Above this pair in the feed there was nothing newer; below it sits the already-archived Dec 29 scratch-art pair; no reel-only prompt post to skip, and the Photos tab showed no feed-hidden set newer than scratch-art beyond this set.
- **Reference images:** 9 — `post-01.jpg` … `post-09.jpg`, downloaded at the highest rendition the viewer serves (1086×1448, md5-distinct). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo.
- **Collected:** Jan 1, 2027 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 9 post images

Every image is a vertical three-stage sequence on white, joined by downward arrows: the original photograph on top, below it a flat colour-block illustration of the same subject, and below that a further-reduced minimalist logo.

1. `post-01.jpg` — Woman in a black dress and glasses at a railing → logo.
2. `post-02.jpg` — Woman in a green wide-brim hat holding a paintbrush → green logo.
3. `post-03.jpg` — Vintage sewing machine with red/green thread → green logo.
4. `post-04.jpg` — Yellow train on curved tracks → circular green/yellow logo.
5. `post-05.jpg` — Fountain with paddle boats → circular green logo.
6. `post-06.jpg` — Espresso machine / steaming milk → coffee-cup logo.
7. `post-07.jpg` — "Hello May" lettering with bird and flower → bird/M logo.
8. `post-08.jpg` — Bento box meal → green bento logo.
9. `post-09.jpg` — Ornate multi-tier temple → red temple logo.

Set order (photo-page fbids): 122171711865032634, 122171711907032634, 122171712129032634, 122171712249032634, 122171712549032634, 122171712201032634, 122171711883032634, 122171712453032634, 122171712339032634.

## The prompt

The prompt sits in the set post's caption, under 「GPT 繪圖指令」, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads a photo, and gets one vertical 3:4 minimalist visual-abstraction image composed as a three-stage vertical sequence joined by downward arrows. The prompt's rules, in brief:

- **Stage 1 (top).** The original photo.
- **Stage 2 (middle).** A flat colour-block illustration of the same subject and composition, with texture, lighting/shadow and fine detail stripped away, retaining the characteristic colours, shapes and contours.
- **Stage 3 (bottom).** A further-reduced minimalist logo version — simplified silhouette/forms and a very limited palette, instantly recognisable, on a clean white background.
- **Fidelity.** The same subject identity and composition must carry through all three stages; each stage subtracts, it does not redesign.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): have you ever thought a casual snapshot could become your own personal LOGO? Under the heading "doing two rounds of subtraction on a photo", it explains: the first subtraction removes texture, light/shadow and fine lines, keeping the distinctive colour, shape and contour — a flat colour-block illustration, a middle stage the author says they unexpectedly loved, good for avatars, business cards, stickers and brand inspiration; the second subtraction simplifies shape and colour further into a simple, recognisable minimalist LOGO. Tip: choose a photo with a clear subject and an uncomplicated background. Then three steps (open ChatGPT, upload a photo, copy the full prompt below the post).

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's three-stage sequence is adapted, keeping only the final minimalist logo as a standalone full image, with no embedded original photo, no arrows and no text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
