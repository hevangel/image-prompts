# Pen and Watercolor — 鋼筆水彩

- **Style slug:** `pen-watercolor`
- **Name:** Pen and Watercolor — 鋼筆水彩 ("pen and watercolor"; the post gives no separate English style title). The post's headline is 「鋼筆和水彩在紙上作畫，畫的卻是你走過的巷子、看過的海」 ("Pen and watercolor paint on paper, but what they paint is the alley you walked and the sea you saw").
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid0Uvc1Rzpgmfan2TDCQtYaKRPYapxwu7eaeiGRC1jH13tVubn2ASgDnE48FRJdh1ULl&id=61580979040009 — photo set posted **Dec 22, 2026, 2:25 AM** as shown by Facebook (set `pcb.122170020369032634`); observed at fetch time (~8:45–8:57 AM Dec 22): 77 reactions, 2 comments, 12 shares. The prompt (in English) is in the post caption itself, after the Chinese introduction; the author's first comment (Dec 22, 2:25 AM) contains only portfolio / free-prompt-collection links, no prompt text. Hashtags include #AI繪圖 #ChatGPT #提示詞 #插畫 #illustration.
- **Companion reel:** none for this style. A separate reel-only prompt post followed ~16 minutes later the same morning — 「像呼吸一樣自然！這組指令把照片留白到簡單得剛剛好」 ("As natural as breathing! This prompt leaves so much white space in the photo that it's simply just right", https://www.facebook.com/reel/1551747578016573, 0:18) — a different treatment (flat, minimalist European-comic thin linework, pale color, extensive white/negative space) with all set-external examples (tea pouring, vending machines, a couple portrait, an overloaded vintage station wagon, a bird-of-paradise flower). It has no companion photo set, so it is **skipped under the set-only rule** and files no entry; it is not this style's companion reel.
- **Reference images:** 10 — `post-01.jpg` … `post-10.jpg`, downloaded at the highest rendition the viewer serves (1086×1448). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo. No image carries a printed poster title.
- **Collected:** Dec 22, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 10 post images

Every image is a vertical diptych: the original photograph on top, below it the same scene redrawn in pen ink and light watercolor on white paper, the washes bleeding into unpainted paper at the edges.

1. `post-01.jpg` — Rainy city night through a wet window, neon and traffic bokeh.
2. `post-02.jpg` — Blonde woman in sunglasses by a red-and-white van; sign text "ALL you NEED is LOVE".
3. `post-03.jpg` — Two-masted sailboat on a mountain lake at sunrise/sunset.
4. `post-04.jpg` — Ginger cat asleep on books in a bookshop window; book text "ATLAS OF HUMAN ANATOMY", plate "DU 18820".
5. `post-05.jpg` — Cherry-blossom tree before a Korean tiled-roof café/building; sign 「빛의 정원」.
6. `post-06.jpg` — Teapot and cup on a wooden windowsill overlooking water, a fence and a bare tree.
7. `post-07.jpg` — Bearded man in sunglasses and a white shirt holding a phone, leaning on a stone wall.
8. `post-08.jpg` — Vivid blue stepped alley with textiles and pots; sign "HOTEL Dar Gabriel".
9. `post-09.jpg` — Old stone-paved alley with ivy-covered walls and red lanterns.
10. `post-10.jpg` — Woman in a black long-sleeve top chest-deep in the sea, profile view.

Set order (photo-page fbids): 122170019763032634, 122170020003032634, 122170019745032634, 122170019211032634, 122170019463032634, 122170019163032634, 122170019187032634, 122170019445032634, 122170019433032634, 122170019721032634.

## The prompt

The prompt sits in the set post's caption, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary. Note: as served at fetch time, the caption's prompt text breaks off mid-word after its opening clause (the diptych specification), before the hashtags — no fuller prompt text was visible anywhere on the post, so the treatment rules below are reconstructed from the introduction and the example images.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads any photo, and gets a before/after diptych in which the scene is redrawn as a hand-drawn travel-journal page. The prompt's rules, in brief:

- **Layout.** A vertical 3:4 diptych of two exactly equal top/bottom halves, edge to edge with no border or gap: the uploaded photo untouched on top, the pen-and-watercolor redraw below, aligned with it.
- **Fidelity.** The lower half redraws the identical scene — same composition, subjects, poses, signage and viewpoint; nothing added, removed or rearranged.
- **Treatment.** Fine dark pen-ink linework defining every form, with light, imperfect watercolor washes over it: colors slightly off from the photograph, pigment pooling, white paper showing through, and the washes bleeding softly into unpainted paper at the edges — the feel of a travel journal drawn by hand, the scene as remembered years later rather than as photographed.
- **Prohibitions.** None visible in the truncated caption text beyond the diptych/alignment rules above; the examples carry no printed titles, watermarks or frames.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): it isn't that the photo isn't beautiful; it's that memory always has another way of looking. The top half is the moment as it was; the bottom half is how you remember it years later — colors a little off, edges a little white, like a travel journal drawn by hand. Which of your photos deserves to be redrawn this way? Send it to me and let's try together.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the pen-and-watercolor treatment as a standalone full image, with no embedded original photo and no title text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
