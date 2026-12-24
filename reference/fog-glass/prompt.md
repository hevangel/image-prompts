# Fog Glass — 霧玻璃

- **Style slug:** `fog-glass`
- **Name:** Fog Glass — 霧玻璃 (also hashtagged 光影透射, "light-and-shadow transmission"; the post gives no separate English style title).
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02GGiKFnfS4BZdnAYs6FVdearTzKq9RQb3GnsBs19o7nbzq7wLmtt6dPhSX1FoHiNQl&id=61580979040009 — photo set posted **Dec 24, 2026, 2:42 AM** as shown by Facebook (set `pcb.122170444905032634`, AI-content label); observed at fetch time (~8:45–8:50 AM Dec 24): 56 reactions, 3 comments, 8 shares. The full prompt (in English) is in the post caption itself, under the Chinese introduction; the author's first comment is a skill-pack / support pointer, not prompt text. Hashtags include #AI繪圖指令 #ChatGPT #霧玻璃 #光影透射 #Emersonpost.
- **Companion reel:** https://www.facebook.com/reel/1848564932961622 (0:22, posted Dec 24, 2026, 2:52 AM; music "City Lights · Tatsuya Maruyama") — identical caption; a slideshow of the set's diptychs (sampled frames: incense smoke, bridge, Ferris wheel, fern frond — all set images, ~2s each across 11 images). No set-external example; nothing downloaded from the reel. No other new post that morning, and no new reel-only prompt post to skip.
- **Relation to `frosted-glass`:** thematically related but a distinct treatment — the Oct 21, 2026 磨砂玻璃 entry renders the subject as translucent glass blocks in an abstract poster, while this Dec 24 霧玻璃 post is a before/after diptych whose lower panel is a light-transmitting glass sculpture on black. Filed as its own entry.
- **Reference images:** 11 — `post-01.jpg` … `post-11.jpg`, downloaded at the highest rendition the viewer serves (1086×1448). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo. Four lower panels carry a small letterspaced serif English title; the rest have no printed title.
- **Collected:** Dec 24, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 11 post images

Every image is a vertical diptych: the original photograph on top, below it the same subject re-rendered as a frosted, translucent glass sculpture glowing against black.

1. `post-01.jpg` — Incense stick with curling smoke.
2. `post-02.jpg` — Dusk city skyline / city lights.
3. `post-03.jpg` — Cable-stayed bridge at sunset.
4. `post-04.jpg` — Ferris wheel at sunset, titled "A FERRIS WHEEL".
5. `post-05.jpg` — Ocean wave, titled "A BREAKING WAVE".
6. `post-06.jpg` — Hanging air plants (Spanish moss).
7. `post-07.jpg` — Spaghetti twirled on a fork.
8. `post-08.jpg` — Water-drop splash, titled "A WATER SPLASH".
9. `post-09.jpg` — Fern frond, titled "A FERN FROND".
10. `post-10.jpg` — Orange-and-black butterfly.
11. `post-11.jpg` — Desert dune at sunrise.

Set order (photo-page fbids): 122170444311032634, 122170443555032634, 122170443837032634, 122170444095032634, 122170443933032634, 122170443579032634, 122170443525032634, 122170443765032634, 122170443951032634, 122170444221032634, 122170444329032634.

## The prompt

The prompt sits in the set post's caption, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads a photo (backlit, sunset or window light works best), and gets a before/after diptych in which the scene becomes a light-transmitting fog-glass sculpture. The prompt's rules, in brief:

- **Layout.** A strictly vertical 3:4 full-bleed diptych of two exactly equal stacked panels separated by a thin white line: the uploaded photo unchanged on top, the fog-glass reinterpretation below.
- **Fidelity.** The lower panel keeps the same subject and composition, on a background darkened to black.
- **Treatment.** The subject is re-rendered as a frosted, translucent glass sculpture lit only by the light already in the photo — thin parts glow bright, thick parts stay foggy, with soft internal diffusion and warm amber/gold highlights while retaining some subject color (teal wave, green fern, orange butterfly).
- **Text.** Some examples add a small, widely letterspaced serif English title in the lower panel ("A FERRIS WHEEL", "A BREAKING WAVE", "A WATER SPLASH", "A FERN FROND"); others have none.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): light always finds its own way out — like this piece of fog glass, which turns translucent and bright at the right angle; and you, once you stand in the right place, will eventually shine too. The fog glass needs no one to light it: light finds its way through its body, bright where it is thin, misty where it is thick, and at the right angle the whole piece lights up at once. People are the same — not good enough yet? You just haven't found your position. You don't need to understand lighting or learn photography; whether or not your photo captured light, it can now become a light-transmitting sculpture.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the fog-glass sculpture treatment as a standalone full image, with no embedded original photo and no title text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
