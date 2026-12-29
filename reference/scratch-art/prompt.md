# Scratch Art — 刮畫

- **Style slug:** `scratch-art`
- **Name:** Scratch Art — 刮畫 (scratchboard / crayon scratch art, framed in the post as 刮刮樂 scratch-card picture-making; no formal English style name in the post — the English name is ours). Caption hook: 「原來刮刮樂也可以作圖！刮著刮著，顏色就自己透出來」 ("So a scratch card can make pictures too! As you scratch, the colors show through on their own").
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02z4xjN27D3HAW6R8HjbrszsntK1vT5groknouzjLZR2TkkM7XprqcKa7KqsAGvpNPl&id=61580979040009 — photo set posted **Dec 29, 2026, 3:47 AM** as shown by Facebook (set `pcb.122171181141032634`); observed at fetch time (~8:45–8:55 AM Dec 29): 36 reactions, 1 comment, 2 shares. The full prompt is in the post caption itself, under 「GPT 繪圖指令」, after the Chinese introduction; the single comment is the author's own, linking prompt Skill packs, not the prompt. Hashtags: #AI繪圖指令 #ChatGPT #刮畫 #找回自己 #Emersonpost. Example photos credited in the caption to "pexles" [sic].
- **Companion reel:** https://www.facebook.com/reel/1710250407547539 (Dec 29, 2026, shown as "4h ago" at fetch, 0:18; 12 reactions, 1 comment) — same style; sampled frames (tram, chair, cat, sewing machine) are all set diptychs, no set-external example seen. Below this pair in the feed sits the already-archived Dec 28 wool-felt-diorama pair; no reel-only prompt post to skip, and the Photos tab showed no feed-hidden set newer than Dec 27 beyond this set.
- **Reference images:** 9 — `post-01.jpg` … `post-09.jpg`, downloaded at the highest rendition the viewer serves (1086×1448, md5-distinct). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo.
- **Collected:** Dec 29, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 9 post images

Every image is a vertical diptych: the original photograph on top, below it the same scene re-rendered as scratch art — dense scratched crayon/scratchboard hatching revealing saturated color beneath a dark coating. No printed titles.

1. `post-01.jpg` — Green tram on a night street.
2. `post-02.jpg` — Beige chair against a stone wall.
3. `post-03.jpg` — Rain-covered window with blurred colorful shapes/umbrella.
4. `post-04.jpg` — Harbor with boats/yachts and a waterfront town.
5. `post-05.jpg` — Sewing machine with thread spools.
6. `post-06.jpg` — Domed palace/castle by a lake.
7. `post-07.jpg` — Woman in a black blazer in golden sunlight.
8. `post-08.jpg` — Grey cat with green eyes.
9. `post-09.jpg` — Stone bridge before waterfalls.

Set order (photo-page fbids): 122171179797032634, 122171179341032634, 122171179839032634, 122171179377032634, 122171179305032634, 122171179401032634, 122171179281032634, 122171179323032634, 122171179857032634.

## The prompt

The prompt sits in the set post's caption, under 「GPT 繪圖指令」, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads a photo, and gets one vertical 3:4 full-bleed diptych of two exactly equal stacked panels. The prompt's rules, in brief:

- **Top panel.** The uploaded photo preserved as-is.
- **Bottom panel.** The identical scene re-rendered as scratch art (刮畫): as if the image were first laid down in saturated crayon color, coated over in black, then scratched back open with dense hand-scratched lines and hatching, so the hidden colors emerge through the dark coating — brightest where the light falls, deep coated darkness in the shadows.
- **Fidelity.** Composition and subject preserved between the panels; the transformation changes the medium, not the scene.
- **Text.** No printed title or added lettering in any of the 9 examples.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): so a scratch card can make pictures too — as you scratch, the colors show through on their own. It recalls childhood scratch art: cover the paper with colored crayon, coat it black, then scratch lines so the hidden colors emerge; you never know what color will appear, because it was there all along. The post extends this as a metaphor for adults layered over by work, parenting and other people's expectations, forgetting their own colors — the prompt "scratches open" a photo the same way. Tip: choose a photo with a clear subject and distinct light for cleaner scratched lines. Closing line, in effect: sometimes we haven't changed — the coating is just too thick. Then three steps (open ChatGPT, upload a photo, paste the prompt below), an invitation to post results in the comments, and a note that the first comment has free prompt Skill-pack links.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the scratch-art rendering as a standalone full image, with no embedded original photo and no text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
