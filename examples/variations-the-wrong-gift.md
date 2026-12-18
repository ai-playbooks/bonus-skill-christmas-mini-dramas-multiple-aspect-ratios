# The Wrong Gift in 4 variations: 9:16 and 16:9, 3D cartoon and Realistic

> One story, four finished videos. This pack takes the 45 s drama in [christmas-the-wrong-gift.md](christmas-the-wrong-gift.md) (STAR JESS, 15 shots) and shows what changes when the user asks for both ratios and both styles.
>
> **Only S01, S11 and S12 are written out here.** The remaining 12 shots follow the same pattern from `christmas-the-wrong-gift.md`: take that file's prompt for the shot, swap the tag's code for the variation's (`A-S05 —` → `B-S05 —`), and swap the ratio phrase, the composition sentence, the screen positions (16:9 only) and the style texts exactly as shown below. Story, lines, Short Tags, shot lengths and trim targets do not change.

STAR = JESS, made from the user's photo (an imagined photo here, described in words; never commit a real photo). Invented cast: NANA ROSE, COUSIN DEV and PUDDING the corgi. Nothing in this pack has been run in the live app yet.

## 1. Intake answers

The user replied to the intake like this:

```
1. Photo: uploaded as STAR - photo. Call me Jess.
2. Story: The Wrong Gift.
3. Style: (left blank)
4. Theme: (left blank)
5. Co-star: none
6. Length: (left blank)
7. Aspect ratios: (left blank)
8. Style variations: both styles
```

What the agent reads from it:

| Question | Answer | Result |
|---|---|---|
| Style | blank | 3D cartoon (default) |
| Theme | blank | Christmas (default) |
| Length | blank | 45 s → 15 shots |
| Aspect ratios | blank | BOTH: 9:16 and 16:9 (the default for this bonus skill) |
| Style variations | "both styles" | 3D cartoon AND Realistic |
| Variations | 2 ratios × 2 styles | **4 videos**, about 4× the credits and time of one |

## 2. Production card (posted once, then production starts)

```
🎬 **The Wrong Gift** · Christmas · ~45 s · 15 shots
**Variations:** A 9:16 3D cartoon · B 16:9 3D cartoon · C 9:16 Realistic · D 16:9 Realistic
**Hook:** Jess dives across the rug to stop Nana opening the wrong present.
**Cast:** Jess (you), Nana Rose, Cousin Dev, Pudding the corgi
Producing now. I'll come back with all 4 videos.
```

## 3. Variation matrix

| Code | Ratio button (dialog and canvas) | Style | Image Type | Anchors used | Tag example | Export |
|---|---|---|---|---|---|---|
| **A** | **Vertical 9:16** | 3D cartoon | **3D** | 3D anchors | `A-S01 —` | 1080×1920 |
| **B** | **Landscape 16:9** | 3D cartoon | **3D** | 3D anchors | `B-S01 —` | 1920×1080 |
| **C** | **Vertical 9:16** | Realistic | **Photorealistic (Cinematic)** | Realistic anchors | `C-S01 —` | 1080×1920 |
| **D** | **Landscape 16:9** | Realistic | **Photorealistic (Cinematic)** | Realistic anchors | `D-S01 —` | 1920×1080 |

Build order A → B → C → D. Every shot is generated again for every variation: 15 shots × 4 = 60 images and 60 videos. A 9:16 clip is never cropped or reused for 16:9.

**Shared by all four** (written once, in `christmas-the-wrong-gift.md`): title, script, shot list, lines, cast, theme kit, Short Tags, VOICE lines (only the closing clause changes for Realistic), shot lengths (5 s dialogue, 4 s silent) and trim targets (total 44.3 s).

## 4. Per-style constants

Copied character for character from `PLAYBOOK.md` Section 3. The only change between the two ratio forms is the ratio phrase: `vertical 9:16` (A, C) or `horizontal 16:9` (B, D).

### 3D cartoon (A and B)

STYLE NOUN: `3D Pixar-style animated feature-film` · Stylize preset: **Style: 3D Pixar** · Image Type: **3D**

STYLE TAG, 9:16 (A):
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, vertical 9:16.
```
STYLE TAG, 16:9 (B):
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, horizontal 16:9.
```
STYLE TAG SHORT, 9:16 (A): `3D Pixar-style animated feature-film look, vertical 9:16.`

STYLE TAG SHORT, 16:9 (B): `3D Pixar-style animated feature-film look, horizontal 16:9.`

AVOID LINE (has no ratio phrase, so it is the same for A and B):
```
No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```
MOUTH CLAUSE: `Clear animated mouth shapes in sync with the words` · VOICE closing clause: `animated-feature voice acting: clear, expressive delivery with crisp diction` · Bible lines end with `; round shape language.` (COUSIN DEV: `angular`).

### Realistic (C and D)

STYLE NOUN: `photorealistic live-action` · Stylize preset: none (skip Stylize Character; the photo itself is the reference) · Image Type: **Photorealistic (Cinematic)**

STYLE TAG, 9:16 (C):
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16.
```
STYLE TAG, 16:9 (D):
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, horizontal 16:9.
```
STYLE TAG SHORT, 9:16 (C): `Photorealistic cinematic live-action look, vertical 9:16.`

STYLE TAG SHORT, 16:9 (D): `Photorealistic cinematic live-action look, horizontal 16:9.`

AVOID LINE (same for C and D):
```
No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```
MOUTH CLAUSE: `Natural lip movement in sync with the words`

**Realistic Bible line ending:** the closing "shape language" part is left out, so each line ends at the signature detail:
```
JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar.
NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan.
COUSIN DEV — man in his late 20s: long narrow face with a pointed chin, messy black curly hair, thin straight black brows, narrow dark brown eyes, long straight nose, lopsided grin, medium brown skin with a warm golden undertone, thin black moustache clear of the lips; wearing a forest-green sweater with a white reindeer-shape pattern, grey jeans and red-and-white striped socks; signature detail: a generic Santa hat worn askew.
PUDDING — adult dog: a chubby Pembroke Welsh corgi with a fluffy ginger-and-white coat, tall pointed ears, a white blaze down the muzzle, round dark brown eyes, a shiny black nose, a wide happy grin, short stubby legs and a fluffy fox-like tail; wearing a red leather collar with a small brass bell; signature detail: the brass bell on the red collar.
```
**Realistic VOICE CLAUSE:** only the closing clause changes; every other word of each VOICE line stays the same:
```
VOICE JESS = a woman's voice in her early thirties, mid-pitched, warm and slightly husky, quick natural pace, good-humoured, speaking English with a neutral General American accent, natural film acting: believable, conversational delivery with clear diction
VOICE NANA ROSE = an elderly woman's voice in her late seventies, mid-pitched, warm and raspy, unhurried, gentle, speaking English with a warm Irish accent, natural film acting: believable, conversational delivery with clear diction
VOICE COUSIN DEV = a man's voice in his late twenties, mid-pitched, crisp, quick natural pace, deadpan, speaking English with a neutral British accent, natural film acting: believable, conversational delivery with clear diction
```

### Ratio texts (both styles)

| | 9:16 (A, C) | 16:9 (B, D) |
|---|---|---|
| Framing sentence | `Close-up, vertical 9:16 composition.` | `Close-up, horizontal 16:9 composition.` |
| Composition sentence (where the base has it, just before the AVOID LINE) | `Dynamic composition, subject fills the frame.` | `Wide cinematic composition: subject on a third with clear lead room, the set visible on both sides, nothing important within the outer 5% of the frame.` |
| Two-character shots | may be stacked in depth (foreground and background) | side by side at the same depth |

Same action, same props and same eyeline in both ratios. Only the screen position moves.

## 5. Anchors (two per character: one 3D, one Realistic)

All anchors are made with **Vertical 9:16** selected. An anchor is a reference image, so its own ratio does not matter; both ratios of a style use the same anchors.

| Character | 3D anchor (A, B) | Realistic anchor (C, D) |
|---|---|---|
| JESS | Stylize Character (**Style: 3D Pixar**) → photo anchor with **Image Type: 3D**, Reference Photo = the stylized JESS image. Prompt: "JESS anchor prompt" in `christmas-the-wrong-gift.md` | No Stylize step. Photo anchor with **Image Type: Photorealistic (Cinematic)**, **Use Consistent Character** ON, Reference Photo = `STAR - photo` from **Images**. Prompt below |
| NANA ROSE | invented anchor, **Use Consistent Character** OFF, prompt in `christmas-the-wrong-gift.md` | invented anchor, **Use Consistent Character** OFF, prompt below |
| COUSIN DEV | invented anchor, prompt in `christmas-the-wrong-gift.md` | invented anchor, prompt below |
| PUDDING | invented anchor (full body, sitting), prompt in `christmas-the-wrong-gift.md` | invented anchor (full body, sitting), prompt below |

Save each with **Save Image** to **My AI Images** and note which tile is which: 8 anchors in total (4 characters × 2 styles).

**JESS Realistic anchor prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16. Character reference of JESS: the person in the reference image, re-created as a photorealistic live-action character and instantly recognisable as them. Keep their face shape, hairline, hair colour and style, brow shape, eye shape, spacing and colour, nose, smile and skin tone; keep any glasses, facial hair, freckles or marks. True to life: same apparent age and build, nothing beautified or slimmed. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar. One single character, chest-up, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one person and no one else. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```
**NANA ROSE Realistic anchor prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16. Character reference of NANA ROSE, an original photorealistic live-action character. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan. One single character, chest-up, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one character and no one else. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```
**COUSIN DEV Realistic anchor prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16. Character reference of COUSIN DEV, an original photorealistic live-action character. COUSIN DEV — man in his late 20s: long narrow face with a pointed chin, messy black curly hair, thin straight black brows, narrow dark brown eyes, long straight nose, lopsided grin, medium brown skin with a warm golden undertone, thin black moustache clear of the lips; wearing a forest-green sweater with a white reindeer-shape pattern, grey jeans and red-and-white striped socks; signature detail: a generic Santa hat worn askew. One single character, chest-up, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one character and no one else. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```
**PUDDING Realistic anchor prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16. Character reference of PUDDING, an original photorealistic live-action character. PUDDING — adult dog: a chubby Pembroke Welsh corgi with a fluffy ginger-and-white coat, tall pointed ears, a white blaze down the muzzle, round dark brown eyes, a shiny black nose, a wide happy grin, short stubby legs and a fluffy fox-like tail; wearing a red leather collar with a small brass bell; signature detail: the brass bell on the red collar. One single character, full body, sitting, slight three-quarter turn toward camera, warm friendly expression, lips closed, plain softly lit warm-grey background, soft key light from front-left, cool rim light. Exactly one character and no one else. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

## 6. Shots, all four variations

Generate all 15 shots of A, then all of B, then C, then D. At the first shot of each variation re-check the ratio button and the **Image Type** before anything else. Every other dialog setting is as in `christmas-the-wrong-gift.md` (Creative mode ON after Image Type, enhancers OFF, Lipsync HD and Narration OFF, public gallery OFF, Advanced Mode ON).

### S01 — HOOK, JESS alone

Dialogue, 5 s, Manual Video Length 5. Slots: JESS anchor / empty.

#### A-S01 · 9:16 · 3D cartoon

**Vertical 9:16** · **Image Type: 3D** (set before ticking **Use Creative mode**) · slots hold the 3D cartoon anchors.

**Image Prompt**
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close-up, vertical 9:16 composition. Reference image 1 is JESS. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar; round shape language, mid-dive toward camera with one arm stretched out, hair flying, panicked, centre frame, eyes locked on a lumpy wrapped present at the bottom edge of the frame. Living room on Christmas morning, glowing tree and crackling fireplace behind her, warm fireplace key from the left, cool blue window rim light from the right. One lumpy present with a red satin bow. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
A-S01 — The dive for the box. 3D Pixar-style animated feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. JESS (the woman with wavy chestnut hair in the red snowflake sweater) launches across the rug in a full dive, arm reaching for the lumpy present, panicked, and after one quick breath says in a woman's voice in her early thirties, mid-pitched, warm and slightly husky, quick natural pace, good-humoured, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, quickly: "Nobody open that box!" Sound: Jess's voice up front, the whoosh of her dive, baubles clinking on the tree, a crackling log fire. No music. No subtitles. No on-screen text.
```

#### B-S01 · 16:9 · 3D cartoon

**Landscape 16:9** · **Image Type: 3D** (set before ticking **Use Creative mode**) · slots hold the 3D cartoon anchors.

**Image Prompt**
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, horizontal 16:9. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close-up, horizontal 16:9 composition. Reference image 1 is JESS. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar; round shape language, mid-dive toward camera with one arm stretched out, hair flying, panicked, on the left third of the frame with lead room to the right, eyes locked on a lumpy wrapped present in the lower right of the frame. Living room on Christmas morning, crackling fireplace on the left and glowing tree on the right behind her, warm fireplace key from the left, cool blue window rim light from the right. One lumpy present with a red satin bow. Exactly one person in frame and no one else. Wide cinematic composition: subject on a third with clear lead room, the set visible on both sides, nothing important within the outer 5% of the frame. No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
B-S01 — The dive for the box. 3D Pixar-style animated feature-film look, horizontal 16:9. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. JESS (the woman with wavy chestnut hair in the red snowflake sweater) launches across the rug in a full dive, arm reaching for the lumpy present, panicked, and after one quick breath says in a woman's voice in her early thirties, mid-pitched, warm and slightly husky, quick natural pace, good-humoured, speaking English with a neutral General American accent, animated-feature voice acting: clear, expressive delivery with crisp diction, quickly: "Nobody open that box!" Sound: Jess's voice up front, the whoosh of her dive, baubles clinking on the tree, a crackling log fire. No music. No subtitles. No on-screen text.
```

#### C-S01 · 9:16 · Realistic

**Vertical 9:16** · **Image Type: Photorealistic (Cinematic)** (set before ticking **Use Creative mode**) · slots hold the Realistic anchors.

**Image Prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close-up, vertical 9:16 composition. Reference image 1 is JESS. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar, mid-dive toward camera with one arm stretched out, hair flying, panicked, centre frame, eyes locked on a lumpy wrapped present at the bottom edge of the frame. Living room on Christmas morning, glowing tree and crackling fireplace behind her, warm fireplace key from the left, cool blue window rim light from the right. One lumpy present with a red satin bow. Exactly one person in frame and no one else. Dynamic composition, subject fills the frame. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
C-S01 — The dive for the box. Photorealistic cinematic live-action look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Natural lip movement in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. JESS (the woman with wavy chestnut hair in the red snowflake sweater) launches across the rug in a full dive, arm reaching for the lumpy present, panicked, and after one quick breath says in a woman's voice in her early thirties, mid-pitched, warm and slightly husky, quick natural pace, good-humoured, speaking English with a neutral General American accent, natural film acting: believable, conversational delivery with clear diction, quickly: "Nobody open that box!" Sound: Jess's voice up front, the whoosh of her dive, baubles clinking on the tree, a crackling log fire. No music. No subtitles. No on-screen text.
```

#### D-S01 · 16:9 · Realistic

**Landscape 16:9** · **Image Type: Photorealistic (Cinematic)** (set before ticking **Use Creative mode**) · slots hold the Realistic anchors.

**Image Prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, horizontal 16:9. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close-up, horizontal 16:9 composition. Reference image 1 is JESS. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar, mid-dive toward camera with one arm stretched out, hair flying, panicked, on the left third of the frame with lead room to the right, eyes locked on a lumpy wrapped present in the lower right of the frame. Living room on Christmas morning, crackling fireplace on the left and glowing tree on the right behind her, warm fireplace key from the left, cool blue window rim light from the right. One lumpy present with a red satin bow. Exactly one person in frame and no one else. Wide cinematic composition: subject on a third with clear lead room, the set visible on both sides, nothing important within the outer 5% of the frame. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
D-S01 — The dive for the box. Photorealistic cinematic live-action look, horizontal 16:9. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Quick push-in. Keep faces, hair, outfits and props identical to the start image. Natural lip movement in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. JESS (the woman with wavy chestnut hair in the red snowflake sweater) launches across the rug in a full dive, arm reaching for the lumpy present, panicked, and after one quick breath says in a woman's voice in her early thirties, mid-pitched, warm and slightly husky, quick natural pace, good-humoured, speaking English with a neutral General American accent, natural film acting: believable, conversational delivery with clear diction, quickly: "Nobody open that box!" Sound: Jess's voice up front, the whoosh of her dive, baubles clinking on the tree, a crackling log fire. No music. No subtitles. No on-screen text.
```


### S11 — TWIST, two characters, NANA ROSE speaks

Dialogue, 5 s, Manual Video Length 5. Slots: JESS anchor / NANA ROSE anchor.

#### A-S11 · 9:16 · 3D cartoon

**Vertical 9:16** · **Image Type: 3D** (set before ticking **Use Creative mode**) · slots hold the 3D cartoon anchors.

**Image Prompt**
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium two-shot, vertical 9:16 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar; round shape language. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan; round shape language. NANA ROSE in the green wingback armchair in the right foreground, whipping an identical lumpy green knitted sweater with uneven sleeves out from beside the chair, tender, lips closed, facing camera; JESS kneeling on the rug in the left background, staring at it with her jaw dropped. Living room on Christmas morning, the fireplace flaring warm amber behind them, cool blue window light fading at the edge of frame. Exactly two people in frame and no one else. Dynamic composition, subject fills the frame. No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
A-S11 — Nana's twist. 3D Pixar-style animated feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Static. JESS (the woman with wavy chestnut hair in the red snowflake sweater) stares, jaw dropped, lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) whips out an identical lumpy sweater, tender, and after one quick breath says in an elderly woman's voice in her late seventies, mid-pitched, warm and raspy, unhurried, gentle, speaking English with a warm Irish accent, animated-feature voice acting: clear, expressive delivery with crisp diction, warmly: "Fourteen months, actually, sweetheart." Sound: Nana Rose's voice up front, a paper rustle, log fire, distant. No music. No subtitles. No on-screen text.
```

#### B-S11 · 16:9 · 3D cartoon

**Landscape 16:9** · **Image Type: 3D** (set before ticking **Use Creative mode**) · slots hold the 3D cartoon anchors.

**Image Prompt**
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, horizontal 16:9. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium two-shot, horizontal 16:9 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar; round shape language. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan; round shape language. NANA ROSE in the green wingback armchair on the right third, whipping an identical lumpy green knitted sweater with uneven sleeves out from beside the chair, tender, lips closed, facing camera; JESS kneeling on the rug on the left third at the same depth, staring at it with her jaw dropped. Living room on Christmas morning, the fireplace flaring warm amber behind them, cool blue window light fading at the edge of frame. Exactly two people in frame and no one else. Wide cinematic composition: subject on a third with clear lead room, the set visible on both sides, nothing important within the outer 5% of the frame. No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
B-S11 — Nana's twist. 3D Pixar-style animated feature-film look, horizontal 16:9. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Static. JESS (the woman with wavy chestnut hair in the red snowflake sweater) stares, jaw dropped, lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. Clear animated mouth shapes in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) whips out an identical lumpy sweater, tender, and after one quick breath says in an elderly woman's voice in her late seventies, mid-pitched, warm and raspy, unhurried, gentle, speaking English with a warm Irish accent, animated-feature voice acting: clear, expressive delivery with crisp diction, warmly: "Fourteen months, actually, sweetheart." Sound: Nana Rose's voice up front, a paper rustle, log fire, distant. No music. No subtitles. No on-screen text.
```

#### C-S11 · 9:16 · Realistic

**Vertical 9:16** · **Image Type: Photorealistic (Cinematic)** (set before ticking **Use Creative mode**) · slots hold the Realistic anchors.

**Image Prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium two-shot, vertical 9:16 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan. NANA ROSE in the green wingback armchair in the right foreground, whipping an identical lumpy green knitted sweater with uneven sleeves out from beside the chair, tender, lips closed, facing camera; JESS kneeling on the rug in the left background, staring at it with her jaw dropped. Living room on Christmas morning, the fireplace flaring warm amber behind them, cool blue window light fading at the edge of frame. Exactly two people in frame and no one else. Dynamic composition, subject fills the frame. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
C-S11 — Nana's twist. Photorealistic cinematic live-action look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Static. JESS (the woman with wavy chestnut hair in the red snowflake sweater) stares, jaw dropped, lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. Natural lip movement in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) whips out an identical lumpy sweater, tender, and after one quick breath says in an elderly woman's voice in her late seventies, mid-pitched, warm and raspy, unhurried, gentle, speaking English with a warm Irish accent, natural film acting: believable, conversational delivery with clear diction, warmly: "Fourteen months, actually, sweetheart." Sound: Nana Rose's voice up front, a paper rustle, log fire, distant. No music. No subtitles. No on-screen text.
```

#### D-S11 · 16:9 · Realistic

**Landscape 16:9** · **Image Type: Photorealistic (Cinematic)** (set before ticking **Use Creative mode**) · slots hold the Realistic anchors.

**Image Prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, horizontal 16:9. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Medium two-shot, horizontal 16:9 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan. NANA ROSE in the green wingback armchair on the right third, whipping an identical lumpy green knitted sweater with uneven sleeves out from beside the chair, tender, lips closed, facing camera; JESS kneeling on the rug on the left third at the same depth, staring at it with her jaw dropped. Living room on Christmas morning, the fireplace flaring warm amber behind them, cool blue window light fading at the edge of frame. Exactly two people in frame and no one else. Wide cinematic composition: subject on a third with clear lead room, the set visible on both sides, nothing important within the outer 5% of the frame. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
D-S11 — Nana's twist. Photorealistic cinematic live-action look, horizontal 16:9. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Static. JESS (the woman with wavy chestnut hair in the red snowflake sweater) stares, jaw dropped, lips closed and does not speak. Keep faces, hair, outfits and props identical to the start image. Natural lip movement in sync with the words; the line ends by second 4 and the clip ends on the action, with no lingering hold, no slow motion and no settling camera. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) whips out an identical lumpy sweater, tender, and after one quick breath says in an elderly woman's voice in her late seventies, mid-pitched, warm and raspy, unhurried, gentle, speaking English with a warm Irish accent, natural film acting: believable, conversational delivery with clear diction, warmly: "Fourteen months, actually, sweetheart." Sound: Nana Rose's voice up front, a paper rustle, log fire, distant. No music. No subtitles. No on-screen text.
```


### S12 — HEART BEAT, silent

Silent, 4 s, Manual Video Length 4. Slots: JESS anchor / NANA ROSE anchor.

#### A-S12 · 9:16 · 3D cartoon

**Vertical 9:16** · **Image Type: 3D** (set before ticking **Use Creative mode**) · slots hold the 3D cartoon anchors.

**Image Prompt**
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close two-shot, vertical 9:16 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar; round shape language. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan; round shape language. JESS on her knees beside the armchair on the left, eyes welling with tears, moved; NANA ROSE on the right leaning forward and squeezing JESS's hand in both of hers, their eyes on each other, the two lumpy green sweaters in a heap on her lap. Living room on Christmas morning, full warm amber firelight, snow drifting past the window behind them. Exactly two people in frame and no one else. Dynamic composition, subject fills the frame. No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
A-S12 — Hand squeeze. 3D Pixar-style animated feature-film look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked. JESS (the woman with wavy chestnut hair in the red snowflake sweater) blinks back tears, moved. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) grabs her hand and squeezes it tight. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: a crackling log fire, wind against the window, distant. No music. No subtitles. No on-screen text.
```

#### B-S12 · 16:9 · 3D cartoon

**Landscape 16:9** · **Image Type: 3D** (set before ticking **Use Creative mode**) · slots hold the 3D cartoon anchors.

**Image Prompt**
```
3D Pixar-style animated feature-film look: appealing stylized characters with clear shape language, soft matte skin with gentle subsurface glow, lively glossy eyes with catchlights, sculpted hair with fine flyaways, rich fabric and knit textures, lived-in detailed sets, warm motivated key light, cool rim light, soft bounce light, shallow depth of field, horizontal 16:9. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close two-shot, horizontal 16:9 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar; round shape language. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan; round shape language. JESS on her knees beside the armchair on the left third, eyes welling with tears, moved; NANA ROSE on the right third at the same depth, leaning forward and squeezing JESS's hand in both of hers, their eyes on each other, the two lumpy green sweaters in a heap on her lap. Living room on Christmas morning, full warm amber firelight, snow drifting past the window behind them. Exactly two people in frame and no one else. Wide cinematic composition: subject on a third with clear lead room, the set visible on both sides, nothing important within the outer 5% of the frame. No plastic, waxy or glossy vinyl-toy skin, no photoreal pores or uncanny semi-realistic faces, no dead or vacant eyes, no bobblehead or toddler proportions, no anime, 2D or outline style, no video-game render look, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
B-S12 — Hand squeeze. 3D Pixar-style animated feature-film look, horizontal 16:9. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked. JESS (the woman with wavy chestnut hair in the red snowflake sweater) blinks back tears, moved. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) grabs her hand and squeezes it tight. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: a crackling log fire, wind against the window, distant. No music. No subtitles. No on-screen text.
```

#### C-S12 · 9:16 · Realistic

**Vertical 9:16** · **Image Type: Photorealistic (Cinematic)** (set before ticking **Use Creative mode**) · slots hold the Realistic anchors.

**Image Prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, vertical 9:16. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close two-shot, vertical 9:16 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan. JESS on her knees beside the armchair on the left, eyes welling with tears, moved; NANA ROSE on the right leaning forward and squeezing JESS's hand in both of hers, their eyes on each other, the two lumpy green sweaters in a heap on her lap. Living room on Christmas morning, full warm amber firelight, snow drifting past the window behind them. Exactly two people in frame and no one else. Dynamic composition, subject fills the frame. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
C-S12 — Hand squeeze. Photorealistic cinematic live-action look, vertical 9:16. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked. JESS (the woman with wavy chestnut hair in the red snowflake sweater) blinks back tears, moved. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) grabs her hand and squeezes it tight. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: a crackling log fire, wind against the window, distant. No music. No subtitles. No on-screen text.
```

#### D-S12 · 16:9 · Realistic

**Landscape 16:9** · **Image Type: Photorealistic (Cinematic)** (set before ticking **Use Creative mode**) · slots hold the Realistic anchors.

**Image Prompt**
```
Photorealistic cinematic live-action look: real people, natural skin texture with fine detail, true-to-life proportions, shot on a cinema camera with a 35mm lens, shallow depth of field, motivated practical lighting, gentle film grain, rich but natural colour, horizontal 16:9. Cosy Christmas world: twinkling warm fairy lights, a decorated tree, soft falling snow outside, a palette of cranberry red, pine green, warm gold and cream, warm amber glow inside against cool blue winter twilight. Cards, gift tags, stockings, sweaters, signs and wrapping paper are plain or simply patterned, with no letters, numbers or logos. Close two-shot, horizontal 16:9 composition. Reference image 1 is JESS; reference image 2 is NANA ROSE. JESS — woman in her early 30s: soft oval face with a rounded chin, shoulder-length wavy chestnut-brown hair with a side part, thick gently arched dark brows, warm hazel almond-shaped eyes, small straight nose, wide smile with a dimple on the left cheek, light olive skin with a warm undertone, small gold stud earrings; wearing a cranberry-red cable-knit sweater with a cream snowflake band, dark green corduroy trousers and brown ankle boots; signature detail: a gold star pin on her collar. NANA ROSE — woman in her late 70s: small round face with rosy cheeks, silver-white hair pinned in a tight bun, thin arched silver brows, bright grey-blue eyes behind half-moon glasses on a beaded chain, small button nose, thin knowing smile, fair skin with a pink undertone; wearing a plum velvet cardigan over a cream blouse, a charcoal skirt and burgundy fuzzy slippers; signature detail: a holly brooch on her cardigan. JESS on her knees beside the armchair on the left third, eyes welling with tears, moved; NANA ROSE on the right third at the same depth, leaning forward and squeezing JESS's hand in both of hers, their eyes on each other, the two lumpy green sweaters in a heap on her lap. Living room on Christmas morning, full warm amber firelight, snow drifting past the window behind them. Exactly two people in frame and no one else. Wide cinematic composition: subject on a third with clear lead room, the set visible on both sides, nothing important within the outer 5% of the frame. No cartoon, 3D-render, anime or painted look, no airbrushed plastic or waxy skin, no dead or vacant eyes, no distorted or asymmetrical faces, no oversaturated colours, no flat front lighting, no extra people or duplicate figures, no extra limbs or malformed hands, no text, letters, logos or watermark.
```

**Video and Audio Prompt**
```
D-S12 — Hand squeeze. Photorealistic cinematic live-action look, horizontal 16:9. Cosy Christmas scene. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked. JESS (the woman with wavy chestnut hair in the red snowflake sweater) blinks back tears, moved. NANA ROSE (the silver-haired old woman in the plum velvet cardigan) grabs her hand and squeezes it tight. Nobody speaks. Keep faces, hair, outfits and props identical to the start image. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Sound: a crackling log fire, wind against the window, distant. No music. No subtitles. No on-screen text.
```


## 7. Projects, assembly and export

Project names:

| Code | Project name |
|---|---|
| A | `The Wrong Gift – 9:16 – 3D cartoon` |
| B | `The Wrong Gift – 16:9 – 3D cartoon` |
| C | `The Wrong Gift – 9:16 – Realistic` |
| D | `The Wrong Gift – 16:9 – Realistic` |

Assemble in the order A → B → C → D, one project each:
1. Click **New** in the project menu to start a clean project (the previous one is already saved and its export queued).
2. Set the canvas format above the preview: **Vertical 9:16** for A and C, **Landscape 16:9** for B and D.
3. From **My AI Videos**, drag ONLY this variation's clips (titles starting `A-`, `B-`, `C-` or `D-`) onto track 1 in order S01 → S15.
4. **Auto Align Clips**, then the dead-air trim to the Trim s column of `christmas-the-wrong-gift.md`. For B, C and D start from A's trim amounts, then check each clip's first and last good frame.
5. **Save** with the project name above.
6. **Export Video** → **High** / **FullHD** / **mp4** (1080×1920 for A and C, 1920×1080 for B and D).
7. Do not wait for the export; go straight to the next variation's **New** project.

If one variation cannot be finished, the others still go out, and the delivery says in one line which one failed and why.

## 8. Final delivery

```
✅ **The Wrong Gift** is ready in 4 versions, Christmas, 15 shots each, dead air trimmed.
**A · 9:16 · 3D cartoon** — 44 s, 1080×1920 · Download: [link] · Project: "The Wrong Gift – 9:16 – 3D cartoon"
**B · 16:9 · 3D cartoon** — 44 s, 1920×1080 · Download: [link] · Project: "The Wrong Gift – 16:9 – 3D cartoon"
**C · 9:16 · Realistic** — 44 s, 1080×1920 · Download: [link] · Project: "The Wrong Gift – 9:16 – Realistic"
**D · 16:9 · Realistic** — 44 s, 1920×1080 · Download: [link] · Project: "The Wrong Gift – 16:9 – Realistic"
**Your character:** saved in Media Library → My AI Images
```

VideoExpress hosts each download for 40 days. Report each duration as read from the finished export.
