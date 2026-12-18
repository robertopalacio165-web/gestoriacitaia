# House style — the approved look (use for every new video unless the user asks otherwise)

Approved by the user on the 60 s "MIDO CARS × PALACIO CARS — Black Friday" reel.
Full worked example: `references/examples/house_style_60s_plan.json` (copy it, then retime everything to the new transcript).

## Recipe
1. Footage untouched (no cuts, no zoom, no grade), its own voice + music kept. **No captions. No added music.**
2. Find car shots first (1 frame/s contact sheet): **nothing over car footage, never split a car shot.**
3. On people shots, one motion element every ~2–5 s, timed on the spoken word:
   - **Checklist** = WIDE GOLD style (user's pick): `"style": "gold", "y": 0.05, "title": "..."`, ✓ on the exact word.
   - **Split-screen card** (`split.only_during_cards`) for a reveal word: yellow card, headline + mono tag, photo card, quote.
   - **Kinetic title** (GSAP `kinetic`) for the offer name (e.g. BLACK FRIDAY) + 🔥 Noto emoji on both sides.
   - **Light wipe** right before a full-screen **offer poster** (`inserts`) on the sentence that announces the offer.
   - **Price counter** (`price_counter`, numbers rolling up) EVERY time money/prices are said on a non-car shot — the user loves it.
   - **Lower thirds** when a person is named (name + business, e.g. المهدي / MIDO CARS, ROBERTO / PALACIO CARS).
   - **Flags** when countries are listed, flags pop on each spoken country + 🌍.
   - Reaction emoji (🤩 surprise, 👍 guarantee, 👋 welcome) small at x≈0.84, never on faces.
   - **CTA** "تابعونا" + brand line in the last 1.5–3 s.
   - **End card with the numbers** (`whatsapp_contacts`, last 6–8 s, after the CTA):
     title "عيطو لينا ولا واتساب", 🇧🇪 +32 465 38 47 33 and 🇳🇱 +31 6 84 34 46 74, each with the WhatsApp icon.
4. Arabic text: Tajawal Black/ExtraBold only. Latin: Montserrat Black / Anton.
5. Sound: whoosh on every picture change (card in/out, poster, title), click on each ✓, impact on counters/titles,
   pop on emoji/flags. sfx_volume 0.3 (user: effects must be light, never louder than the voice). Check true peak ≤ -1 dB.

## Phone numbers on screen (platform rules, checked Nov 2026)
- A phone number is not a copyright issue (copyright strikes are about music/footage you don't own).
- TikTok: off-platform contact details in promotional content can get posts removed/restricted (explicit for
  TikTok Shop sellers); commercial content must use the content-disclosure setting or it can lose For You eligibility.
- Instagram: no explicit ban found; recommendation limits target spam, unoriginal and low-quality content.
- Safest practice: show the number briefly (2–4 s, `contact` template) near the end, put it permanently in the bio /
  contact button, and say "النمرة ف البيو". Avoid a number burned on screen for the whole video.

## New pro motion (approved)
notification (iPhone WhatsApp banner), sale_badge (rotating gold starburst), doodle (hand-drawn circle + arrow + label),
progress_ring (ring filling, e.g. ضمانة عام), map_pins (pins drop + dotted route for country lists), marker_words
(coloured marker sweeps for 2–3 key words). Mix them in: one element every 3–6 s, never two at once.
Offer poster: the user's WHITE Black Friday poster (not the black one).
Phone numbers (`whatsapp_contacts`) in the MIDDLE of the video (a calm non-car shot) and again at the end.

## Dealer plates (user rule)
Advertising plates of other dealers (e.g. orange/white "KUBIKA") must never show: set `"fx": {"blank_plates": true}`
(auto-detect + inpaint from the car body — never white boxes, never on people; `scripts/plates.py`). Check every car shot on the final file; add `fx.blank_boxes`
[{start,end (source s), box:[x0,y0,x1,y1] (0..1)}] for any plate the detector misses.

## Retention toolkit (MrBeast-style, added Nov 29)
GSAP templates: `mb_text` (giant white text, black stroke, red 3D drop, slams in + wiggles — hooks/punchlines),
`price_slash` (old price struck, new price slams in + SAVE tag), `red_arrow` (fat red arrow flying in, pointing),
`money_rain` (bills/coins falling), `confetti` (burst). Engine: `shakes` [{t,amount,dur}] camera shake on impacts,
`spotlights` [{start,end,x,y,r}] darken all but a circle (focus on a person), `zoom_punches` on key words.
All get automatic SFX. Use 1 element every 2–4 s on people shots only; hook (first 1.5 s) = mb_text + punch + shake.

## Team workflow (how a reel is produced)
Write `WORK/brief.md` (shot map with car shots, transcript with times, rules). Then run the 4 agents in parallel:
reels-cutter → cutter.json (punches, shakes) · reels-motion-designer → motion.json (motion, lotties, checklists,
spotlights) · reels-sound-designer → sound.json (audio + extra sfx_events) · reels-typographer → type.json (wording).
The lead merges them into plan.json, sets fx.blank_plates + fx.car_shots (+ blank_boxes for missed plates), renders,
checks frames of the final file (plates, overlaps, faces) and QA, then delivers.

## Pro toolkit 2 (added Nov 29)
`target_lock` (camera corner brackets snapping onto a person/car + label), `stamp` (rubber stamp slam, e.g. "كلشي كامل ✓"),
`chapter` (full-width numbered section bar), `emoji_burst`, `compare_bars` (only with real numbers that were said),
`price_slash` for price drops that are said (e.g. 25,000€ → 23,000€). Plates: `fx.protect_people` (default on) restores
every person pixel after plate removal (u2net), so blur can never land on a human; `fx.car_shots` limits the
red-letters detector to car shots; manual `blank_boxes` are applied after the protection.
Delivery quality: final encode crf 18, maxrate 10M, 1080x1920 (source upscaled with Lanczos + sharpen).

## Sound level (user rule Nov 29)
Effects were too loud at 0.55–0.6. Use sfx_volume 0.3 and keep manual sfx_events ≤ 0.25; the voice always dominates.

## Islamic pack (Quran / Hadith / prophets-stories look) — no SFX
GSAP templates in `assets/motion/templates.html`, fonts Amiri (verses, with tashkeel), Aref Ruqaa (gold calligraphy titles/kickers), Reem Kufi.
- `isl_cover` — FULL-SCREEN cover over the face while the verse is said: night/emerald/royal sky, stars, crescent, swinging lanterns,
  mosque silhouette, rotating 8-point star pattern, light rays, rising gold dust; verse word-by-word (`words` = reveal times) inside ﴿ ﴾,
  surah cartouche. params: kicker, text, ref, words, bg (emerald|night|royal), size, seed.
- `isl_card` — ayah/hadith card on the shirt area (y≈0.64): emerald glass, double gold border, rotating medallion. kicker "قال رسول الله ﷺ" / "قال الله تعالى".
- `isl_title` — big gold Ruqaa title over the head (y≈0.03) + divider + sub.
- `isl_frame` — 4 s loop gold ornamental border + vignette for the whole talking part.
Recipe: transcribe → cover when he quotes / paraphrases Quran, cards for hadith, titles for the theme. Only authentic verses/hadith (Bukhari/Muslim).
Fast composite: render overlays with motion_render.js, then ffmpeg overlay chain on the 1080x1920 scaled source, `-c:a copy` (no added sound).
Example: reels/islam (Reel_Islamic.mp4).
- Roberto's notes (v2): cards go ABOVE the head, compact (isl_card y≈0.045, ksize 50, size 58–72, med 86) — never over the face.
  Cut his pauses (word timings, gaps > 0.12 s removed, pad -0.07/+0.16) but keep the Quran recitation uncut.
  A Quran clip at the end gets a full-screen isl_cover with a generated background picture (`bgimg`, Ken Burns) and the verse revealed word by word with the recitation.
