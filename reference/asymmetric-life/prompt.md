# Asymmetric Life — 不對稱人生

- **Style slug:** `asymmetric-life`
- **Name:** Asymmetric Life — 不對稱人生 ("asymmetric life"; the post gives no formal English style name — the hashtags include #幾何插畫, "geometric illustration", and #照片變插畫, "photo into illustration"). The post's headline is 「不對稱人生｜生活不必特別精彩，美好往往藏在平凡之外」 ("Asymmetric life: life doesn't need to be especially spectacular — beauty often hides beyond the ordinary").
- **Creator:** Emerson post (Facebook)
- **Source post:** https://www.facebook.com/permalink.php?story_fbid=pfbid02vMhgL2vudU7sx6nbZakD4JMPddNMzvyvY9GaoBH6dhJYYHpbbcFuX7pRNjMUa1Pvl&id=61580979040009 — photo set posted **Dec 18, 2026, 4:30 AM** (set `pcb.122169189537032634`); observed at fetch time (~8:52 AM): 56 reactions, 2 comments, 8 shares; marked AI content; no photo credits visible. The full GPT prompt is in the post caption itself, under 「👇 GPT 繪圖指令」; the author's comment (Dec 18, 4:31 AM) contains only portfolio and support links, no prompt text. Hashtags: #AI繪圖 #ChatGPT #照片變插畫 #幾何插畫 #Emersonpost.
- **Companion reel:** none yet for this style — at fetch time the newest reel on the profile was the Dec 18, 2:43 AM watercolor reel (https://www.facebook.com/reel/1182977730890238), a delayed companion to the Dec 14 dreamy-watercolor-journal set (its single motorcycle example is in that set, so no set-external example); there is no asymmetric-life companion reel to frame-check and no picture-book companion reel. No reel-only prompt post newer than the picture-book set exists.
- **Reference images:** 9 — `post-01.jpg` … `post-09.jpg`, downloaded at the highest rendition the viewer serves (1086×1448). Set size confirmed by cycling the photo viewer with Next until it returned to the first photo; the Photos tab's 9 newest uploads are exactly this set. No poster carries any printed title.
- **Collected:** Dec 18, 2026 (via the signed-in browser — see the Source post log in [AGENTS.md](../../AGENTS.md)).

## The 9 post images

Every image is a vertical diptych: the original photograph on top, below it the same subject re-rendered as a contemporary geometric editorial illustration — disproportionate figures and oversized asymmetric geometric shapes, bold flat color blocks, on warm off-white paper.

1. `post-01.jpg` — Paint tubes and brushes on a table.
2. `post-02.jpg` — Coral reef with tropical fish, sun rays underwater.
3. `post-03.jpg` — Mother crouching beside a toddler sitting on a rolling suitcase in an airport corridor.
4. `post-04.jpg` — Dim kitchen sink wall with hanging utensils, pans and scissors.
5. `post-05.jpg` — Woman's night-street portrait with bokeh lights.
6. `post-06.jpg` — Cyclist towing a wheelchair racer (Hoyt Racing) on a seaside road.
7. `post-07.jpg` — Ski jumper mid-flight against a blue sky.
8. `post-08.jpg` — Aircraft marshaller with orange wands guiding a jet, seen from behind.
9. `post-09.jpg` — Red-haired woman with a camera on a garden bench.

Set order (photo-page fbids): 122169189147032634, 122169189069032634, 122169188745032634, 122169189099032634, 122169188877032634, 122169188925032634, 122169188853032634, 122169188727032634, 122169188769032634.

## The prompt

The full prompt sits in the set post's caption, after the Chinese introduction. The creator publishes it for followers to copy; the full text lives there, linked above; what follows is a structural summary.

This is a **photo-transformation prompt**: the user copies the prompt into ChatGPT, uploads a photo, and gets a before/after diptych. The prompt's rules, in brief:

- **Layout.** A vertical 3:4 diptych of two exactly equal halves divided by a thin white line, with the same crop and alignment in both halves: the uploaded photo unchanged on top, the illustration below.
- **Transformation.** The lower half re-renders the same subject as a contemporary geometric editorial illustration: deliberately disproportionate figures (small heads, elongated rounded limbs, exaggerated clothing, oversized asymmetric geometric shapes), bold flat color blocks with crisp edges, soft airbrush-like gradients, and fine print grain/stippling on a warm off-white paper background with generous negative space — a playful, sophisticated, collectible-magazine feel.
- **Fidelity.** Subjects stay recognizable through hairstyle, outfit, pose and personality, even as proportions are distorted.
- **Prohibitions.** No added text, logos, watermarks, floating shapes, or photorealism in the illustration half.
- **Behavior.** If no photo is attached, ask for one; otherwise generate immediately.

> Full prompt text: see the post caption on the source post, linked above.

## English translation of the introduction

The post's caption opens in Chinese (translated in substance): this time the prompt turns the AI into a contemporary painter who doesn't pursue realism, reinterpreting the people and everyday scenes in your photos. Life has no standard proportions, and beauty has no fixed shape — let the photo keep its truth, and let art imagine freely. The GPT prompt follows in the caption.

## Samples in this repo

- Five sample outputs were generated for this style (howe-sound, book-fair, millennium-falcon, concert-stage, taco-truck-dog), following the repo's standing sample rule: full-frame transformations only — the source prompt's diptych layout is adapted, keeping the geometric-illustration treatment as a standalone full image, with no embedded original photo and no title text. Each generated output is registered in its sample's `generations.json` and outputs map in `index.json`.
