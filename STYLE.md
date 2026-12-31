# Small Kitchen Espresso — Reel Style Guide for Antigravity

Definitive, 31 December 2026. This file is the single source of truth for every reel. Do not invent a different style.

## Roles — who does what
- **Stefano** gives the topic.
- **Pinuccio (Muse) writes the script**: hook, facts, numbers, voiceover text, caption, article link. Facts and prices come from the site article, checked before production.
- **Antigravity executes**: animation (HyperFrames), cuts/assembly (FFmpeg), voice (Kokoro), word captions (Whisper), cover, export, QC frames.
- Antigravity must **never invent style, facts, prices, dimensions or product details**. If a fact, asset or pose is missing, stop and ask. Never fill a gap with a plausible invention.
- Nothing is published without Stefano's explicit approval of the finished preview. Silence = hold, even if the slot is skipped.

## The channel in one line
Espresso judged by centimetres in a small flat. Slogan: dimensions decide. Every reel teaches one concrete, measurable thing and points to one site article.

## Visual world — hybrid clay-motion + clean diagrams (Stefano, 31 Dec 2026)
- **Hybrid style, definitive**: a cute clay-motion / miniature stop-motion kitchen world (warm, tactile, handmade, mascot-led) with clean diagram overlays on top for numbers, flows, dials, spectra and checklists. Clay world carries emotion and memorability; diagrams carry clarity and saveability. Neither alone is the style: no flat empty diagram scenes, no clay scenes without readable numbers.
- One kitchen set, always the same: warm wood counter, cream cupboards, sage tiles, terracotta accents, window light, cabinets/props filling the set.
- **Full frame, always**: every scene fills the 1080x1920 frame top to bottom with kitchen, counter, cabinets, props or diagram content. **No empty lower half, no dead cream/brown bands, no wasted space** (check contact sheet: if bottom third is empty, redo framing before render).
- Products realistic and solid within the clay world: faithful real-model shape/controls, grounded with contact shadows, perceptible in space; never generic cartoon machines, floating, tilted or white-rectangle cutouts.
- **Counter reference: 60 cm deep × 120 cm wide. Shelf/cupboard underside: 50 cm above the counter**, visible in frame so fit under the shelf can be judged at a glance.
- Small white asterisk label bottom-right in product scenes: `* counter 60x120cm · shelf 50cm`.
- Camera: fixed height and perspective across scenes and across reels, so sizes are comparable. Products are concrete, solid 3D objects grounded on the counter with contact shadows. Nothing floats, tilts, or sits in a white rectangle/inset.
- **Perfect measures, non-negotiable**: real width/depth/height from spec, correct W/H ratio, one px/cm scale per scene, verified numerically (pixel bounding box vs spec) before delivery. **Never stretch a product to fit the card, shelf or frame. No anisotropic resize, ever.** If it does not fit, change framing, not proportions.
- Products faithful to the real model from reference photos: correct dials, displays, spouts, hopper, wand. No invented manometers, displays or knobs. One machine identity throughout a reel, never swapped mid-video. Espresso extracts only from the basket spouts, handle still, never from the handle or sides.
- Comparisons: same counter, side by side, same baseline, coherent real-height scale.

## Mascot D
- Terracotta espresso cup, thick golden crema always visible (no milk foam, no latte art), dot eyes, thin dark legs, sage saucer. No judge, gavel or bowtie (rejected).
- Starts seated on the saucer, jumps down, walks the counter **without** the saucer, returns to the saucer for the satisfied closing.
- Pose/expression reasoned per scene, only where she acts or hosts meaningfully. Mouth/brows only if perfectly centred and integrated, otherwise none. Never crooked, pasted-on, repeated static, or senseless (no angry checklist).
- Use the pose assets in the Drive artifacts folder (Mockups mascotte). If the needed pose is missing, ask Stefano to generate it with Gemini; do not improvise a deformed pose.
- Link stickers/captions/CTAs never cover the mascot.

## Reel structure (viral mechanics, verified 31 Dec 2026)
1. **Frame 1 hook**: a concrete number, error or cost, readable instantly. No logo intro, no slow build.
2. **Payoff within 5 seconds**: the visual proof (fit/no-fit, flow, spectrum, before/after).
3. **A/B comparison** wherever possible: two grinds, two machines, two widths, sour vs bitter.
4. One variable at a time; dial-in logic always: fast + sour → grind finer; slow + bitter → grind coarser; 18 g in → 36 g out in 25–30 s.
5. **Final summary/checklist card, beautifully designed** (not a plain note): verdict FIT / FIT WITH WORKAROUND / DON'T BUY FOR A FLAT, the 3–4 numbers that matter, held still ≥2 s for the save. This card is a designed scene in the same kitchen/palette, mascot on saucer.
6. Loop-friendly ending where natural; binary question in caption.
- Length: 20–30 s, 1080×1920, 9:16. Publish slot 18:15 Europe/London unless Stefano says otherwise.

## Animation and editing
- **HyperFrames** for animated diagrams: bars, footprints to scale, burr cross-sections, flow/timer numbers, kinetic type. Numbers are generated in code, never by an image model.
- **FFmpeg** for cuts, assembly, loudness (−14 LUFS, −1 dBTP), export H.264 BT.709, ffprobe verification.
- Motion: **movement in every scene** — mascot hops/walks/points, animated flows, turning dial, popping labels, sliding comparisons; miniature stop-motion feel in the clay world, clean flat-vector diagram overlays for numbers. No static scene held without motion except the final checklist hold. No morphing faces, no changing colours, no extra limbs/characters, no generated text inside scenes except code-rendered labels.
- Transitions: hard cuts on action or quick 6–10 frame slides matching the diagram direction. No dissolves that blur measurements, no random zooms.
- Safe zones: keep hook text top-third, captions lower-third above Instagram UI, nothing essential in the bottom 320 px or right rail.

## Colours and typography
- Terracotta `#C96F4A`, sage `#8FA98F`, cream `#F6EFE3`, warm wood brown `#7A5230`, ink `#2B2118`. White only for labels/asterisk reference.
- Typography: bold rounded sans for hook/numbers (large, few words), clean sans for checklist. Numbers bigger than words. Sentence case, no ALL-CAPS walls except short verdicts (FIT).

## Voice, sound, captions
- Voice: **calm British male, natural delivery** (Kokoro), never the rejected remake-v2 voice. Confirm a new voice with a short sample before a full reel.
- Music warm and low, ducked under voice; synchronised SFX (tape, dial click, extraction) where they teach.
- **Whisper word-level captions**, burned in, current word highlighted, safe zone, checked against the script word for word. Captions never cover mascot, product or numbers.

## Cover and caption
- Cover: hook frame with the number and mascot/product, readable at thumbnail size.
- Caption: keyword first line, binary question, then `Full guide: https://small-kitchen-espresso.pages.dev/#guide/<article-id> (also linked in bio)`, hashtags only on Instagram (5–10 niche), never on Pinterest. No Amazon/affiliate link in reel or caption; route is reel → article → buy link on site.
- AI label on. Alt text with the key numbers.

## QC gate — nothing ships below 8
Isolated critic, nobody self-approves. Every category ≥8/10 honestly, no inflation: hook, visual clarity, mascot, product correctness, measures/scale, full-frame/no-empty-space, movement every scene, subtitles, audio, saveability, caption/CTA. Verify zoomed frames, pixel measures vs spec, extraction from spouts, one machine identity, final card design, loudness. Below 8 in any category = fix or hold, never publish.

## Prompt template for Stefano
Stefano gives only the topic; Pinuccio returns script + assets; then this prompt goes to Antigravity:

```text
Make this Small Kitchen Espresso reel. Follow STYLE.md in this repo exactly; do not invent style or facts.
Topic: <topic>
Script (voiceover, exact): <script from Pinuccio>
Article: https://small-kitchen-espresso.pages.dev/#guide/<article-id>
Assets: Drive artifacts folder (mascot poses, product references): <link>
Numbers that must appear: <list>
Deliver: 1080x1920 MP4, cover, caption, QC frames and pixel-measure verification. Do not publish.
```

## Reference reels that define the mechanics
Infusion Lab animated dial-in (57k views, small author), W Motion miniature clay, Tanner Colson flow comparison, grind-spectrum five cups, compact coffee-station before/after. Copy mechanics, never footage or identity. Full research: `viral-reels-research-2026-12-31.md` in Drive artifacts.
