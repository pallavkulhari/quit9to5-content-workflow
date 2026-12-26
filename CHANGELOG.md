# Changelog

Dates are IST. Add an entry after every Saturday sync review (see [SYNC.md](SYNC.md)).

## 2026-12-26: Saturday sync

Changed
- Recorded Pallav's 19 Dec 2026 topic-fit rule for Quit 9to5 Instagram cards and posts: every card and post must be visibly and unmistakably about 9to5 jobs, quitting a 9to5, or building an independent career beyond it, and generic self-help or productivity lines must not be pulled out of context from the book, even if verbatim. Added in `docs/carousels-and-cards.md`, `rules/content-rules.md` (section 10), `rules/approval-gates.md` and `prompts/carousel-or-cards.md`.
- Recorded Pallav's 19 Dec 2026 editorial-quality rule for autonomous Quit 9to5 drafts: never low-effort filler; generate and benchmark candidates with the installed Anti-gravity, Claude and ChatGPT CLIs and compare which is actually good. Autonomous Instagram posting is not enabled. Added in the same four files.
- The sync script regenerated nothing. No newly approved reel scripts or captions, and no new pipelines, were added this week.

## 2026-12-19: Saturday sync

Changed
- Recorded Pallav's 8 Dec 2026 text-first rule for Quit 9to5 cards (send the card text: headline, body, caption to Pallav for approval first; design or render card images only after he approves the text, so no time or tokens are wasted on rejected designs) in `docs/carousels-and-cards.md`, `rules/approval-gates.md` and `prompts/carousel-or-cards.md`.
- The sync script found no generated-file or upstream-script changes.

## 2026-12-05: Saturday sync

Changed
- `playbooks/SCRIPT_PLAYBOOK.md` regenerated from the box (voice speed from reel 015, avatars cancelled, default voice Pallav v2).
- New Quit 9to5 reel rules added as `rules/content-rules.md` section 9 and carried into `rules/voice-and-style.md`, `rules/approval-gates.md`, `docs/reels.md`, `docs/captions.md`, `docs/substack-notes.md`, `docs/memes.md`, `README.md`, the reel, caption, Note and carousel prompts, and `skills/instagram-reel-script/PLAYBOOK_PATCH.md` (the patch tail of the generated `SKILL.md` was rebuilt to match):
  - each reel stands alone, with no book jargon (coined framework names, chapter titles); the book is named only in the CTA;
  - open on a concrete moment the viewer recognises;
  - every voiceover line is a complete sentence;
  - approved scripts are kept word for word (only `9to5` → "nine-to-five" in the TTS input);
  - voiceover about 10% faster after reel 014 (about 188 wpm from reel 015; 014 and earlier untouched);
  - review reels go to Pallav as 540p mp4 attachments (ffmpeg command added to `docs/reels.md`);
  - no avatars; no memes (`docs/memes.md` kept for history only); no "Educational, not financial advice." line anywhere;
  - captions go to Pallav one per message.
- `docs/reels.md` voice settings brought in line with the playbook: Pallav v2, `eleven_v4`, language `en`, stability 0.65, similarity 0.9, no audio tags, no pause cuts.
- `scripts/process_vo.py` re-ported from upstream: from reel 015 (read from the folder number) it applies ffmpeg `atempo = clamp(188 / raw_wpm, 1.0, 1.25)` before loudnorm, pitch preserved and never `asetrate`; Whisper tokens "9" and "5" now align to "nine" and "five"; the printout adds raw duration, trim, cuts, tempo, raw and output wpm. The upstream hard-coded per-reel scripts and trim table were not ported (still `audio/script.txt` and `--trim`). `scripts/UPSTREAM.tsv` hash updated for this file only.

Known leftovers
- Generated files still carry superseded lines, to be fixed at the box source: the fine-print rule and S3 "name it" beat in `SCRIPT_PLAYBOOK.md`, the fine print in `COMMON_REEL_BRIEF.md` and the 004/005 examples. The curated rules say to ignore them.

## 2026-11-28: Saturday sync

Changed
- `playbooks/SCRIPT_PLAYBOOK.md` regenerated from the box (new playbook rules).
- `scripts/process_vo.py` re-ported: caption tokens drop double quotes; silence trim is tunable with `--trim MIN_SIL KEEP_SIL` (default 0.45 0.34, gentler 0.9 0.55 for long-form pacing).

## [Unreleased] – 2026-11-24: initial packaging

First portable packaging of the Quit 9to5 content-creation workflow from the box.

Added
- README with the workflow diagram, channel map and cadence (two reels a day at 2 PM and 7 PM IST; a carousel can replace the 7 PM reel).
- SETUP (tools, accounts, env vars), SYNC (Saturday refresh, generated vs curated split), NOTICE, `.env.example`, `.gitignore`.
- `docs/`: reels (idea → script → voice → L2 build → QA → Drive → Buffer → review bot), blog, Substack Notes, captions, Buffer scheduling, carousels and cards, memes, cross-posting, secrets-scan log.
- `rules/`: voice and style, content rules, approval gates.
- `prompts/`: reel script (Claude, Gemini), caption pack, blog post, Substack Note, cards/carousel.
- `scripts/`: `process_vo.py`, `splice_cta.py`, `sheet.py`, `run_agy.sh` ported with paths parameterised; card generators (`var.py`, `make_insta.py`, `fmt12.py`); blog tools (`autochecks.py`, `build_html.py`, `live_qa.py`, `make_thumb.py`); X cover generator; meme helper; L2 reference builder from reel 005 (`art.py`, `build.py`, `captions4.js`); `sync_from_box.sh` with `lib/sanitise.py`, `lib/secret_scan.py`, `UPSTREAM.tsv`.
- Generated by the first sync: `playbooks/` (SCRIPT_PLAYBOOK, APPROVED_IDEAS, INSTAGRAM_SCRIPT_METHOD, COMMON_REEL_BRIEF, style-study, WAITLIST-PLAN), `examples/004_runway`, `examples/005_toxic_hike`, `skills/instagram-reel-script/SKILL.md` (patched with the 21 Nov playbook rules the box skill lacks).

State captured
- Reel CTA: "My book Quit 9to5 is coming out soon. Join the waitlist in bio." (20 Nov 2026).
- Hooks come from the idea; no forced "Want to quit your 9to5?" (21 Nov 2026).
- Reference scripts: reels 004 and 005, called "perfect" on 22 Nov 2026.
- Builder order: P1 agy `gemini-4-neon-high`, P2 Claude Code (Opus); Hyperframes 0.9.72.
- Voice: Pallav clone, `eleven_v4`, language `hi`, similarity 0.9, stability 0.5.
- Buffer: Instagram automatic Reels (no music), LinkedIn Page, Threads; X dropped; free plan 10 posts per channel.

Left out on purpose
- Quora and Reddit pipelines; the book manuscript and part-one draft; all media; `.env`, tokens and account IDs; `SCRIPTS.md` and the 006 drafts (they quote the manuscript); `gsap.min.js`; the AI-cards helper (a different brand); launch plan and content bank (contain contract details and book-derived drafts).
