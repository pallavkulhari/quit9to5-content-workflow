# Content rules

Applies to every piece of Quit 9to5 content. Where a playbook and this file disagree, the newer dated rule from Pallav wins; when unsure, ask.

## 1. The goal and the only CTA link

- The goal of everything is waitlist signups at **quit9to5.in** (`https://www.quit9to5.in/`).
- It is the only CTA destination. Do not send people anywhere else as the call to action.

## 2. CTA on every reel

Every reel ends with this exact spoken line, in the voiceover, the burned-in captions and the end card:

> My book Quit 9to5 is coming out soon. Join the waitlist in bio.

- No URL in the reel's voice or on screen. The end card shows the cover, "Coming soon." and a pill "Join the waitlist → link in bio".
- The Instagram, LinkedIn and Threads captions of a reel also end with the same line.
- Older scripts that end "From my book, Quit 9to5. Join the waitlist at quit9to5.in." use the retired close; replace it.

Other formats:
- **Cards and image posts** follow the link-in-5 counter: every fifth Buffer post carries the waitlist link in its caption, the four before it carry none (newest rule, 10 Nov 2026). LinkedIn and Threads use the plain `https://quit9to5.in` (long UTM links look broken there). Reels count towards the counter but never carry a URL.
- **Blog posts** carry soft waitlist links with UTMs (see [docs/blog.md](../docs/blog.md)).

## 3. Hooks come from the idea itself

- Do **not** force "Want to quit your 9to5?" onto every hook. Use a quitting opener only when the topic genuinely leads there (savings, runway, EMIs). Reel 004 (runway) opens with it; reel 005 (a job offer) does not.
- Never open on a term the viewer has no reason to care about yet ("runway"). Give the why first, then name the concept.
- No greeting, no "in this video", no clickbait formulas.
- Open on a **concrete moment** the viewer recognises, not an abstract claim or a definition (see section 9).

## 4. Pull ideas from the book where they exist

- The North Star is the book. Where a book idea exists for a topic, use the idea (career dimensions, runway, irreplaceability, the cost of a misaligned job, money as a painkiller, and so on).
- In reels, use the idea, never the book's jargon: no coined names (Alignment Tax, Career Satisfaction Score), no chapter titles, no "in my book I call this". Explain it in plain words so the reel stands alone (section 9).
- Approved fact sources only: the book (`manuscript.md`, private, not included; ask Pallav or the box agent for the relevant passage), published blog posts, `blog/facts.md` on the box, and Pallav's own statements. Label every claim's source in the script notes.
- Never invent a personal story, quote, number or statistic. Do not imply something happened to Pallav unless he has said so (reel 005's notes record that he did not take a toxic job for a hike, so no script may suggest it).
- Never paste book text into public content beyond what Pallav has approved, and never into this repo.

Facts that are already public in captions and scripts, and may be restated:
- *Quit 9to5* is published by Embassy Books, out January 2027.
- Waitlist: quit9to5.in.
- Pallav kept his spending low and saved 50–75 per cent of his earnings (blog and LinkedIn also give "40% rising to 70–75%"; use the figure your source gives and say which).
- He uses the startup "runway" framing: savings divided by spending. When he quit he had a runway of roughly three years (some sources say three to four years).

## 5. Money numbers

- **No financial-advice line.** Do not add "Educational, not financial advice." (or any other disclaimer line) to reels, captions, Threads text or Notes. This replaces the older fine-print rule, which still appears in the generated playbooks, `COMMON_REEL_BRIEF.md`, the skill snapshot and the 004 example; ignore it there.
- Label illustrative figures as an **example** ("Example, not a target") and keep them on screen, not in a stream of spoken maths.
- Recompute every calculation. Show exact figures (₹19.2 lakh, not 19). Use Indian formatting (₹12 lakh, ₹6,00,000).
- Do not give advice Pallav has not given (specific investments, insurance products, debt order) unless he confirms it.

## 6. Notify the review bot after anything goes live

After any public content goes live (reel, caption post, card, blog post, Substack post or Note, X Article), send the live link(s) to **RRRI, "The Viewer"**, Pallav's post-publish review bot. It reviews live content against rubrics and logs flags; it does not edit or publish. Its ID and contact are placeholders in `.env.example` (`REVIEW_BOT_ID`, `REVIEW_BOT_CONTACT`). If you cannot reach it, tell Pallav the links so he can forward them.

## 7. Paid services

- **ElevenLabs is the only paid service allowed without asking.**
- Log every paid call (including failed ones that cost $0) as a row in the paid-call ledger (`PAID_CALL_LEDGER`), with columns `timestamp_ist,bot,provider,model_or_service,purpose,units,unit_type,cost_usd,cost_basis,notes`. Example from reel 005: `eleven_v4`, one take, about 818 credits, estimate about $0.15.
- Do one take per voiceover. Retake only a line that speech-to-text mishears (reel 003 retook one line and spliced it).
- Anything else that costs money needs Pallav's approval first.

## 8. Spelling, format, channel hygiene

- British spelling: per cent (in prose and captions), optimising, practise (verb), learnt, programme. Rupees with ₹ and lakh.
- No em or en dashes in published copy. No hashtags on cards. No engagement bait ("comment YES").
- Original content only: no tweet screenshots, no watermarks from other tools.
- **No memes** and **no avatars** (section 9).
- Do not schedule anything to X via Buffer; X is not a Buffer channel any more.
- Do not resume Reddit or Quora work; both are outside this workflow.

## 9. Reel rules (recorded 5 Dec 2026)

Pallav's rules from 28 Nov 2026 onward. They override older lines in the generated playbooks, the skill snapshot, `COMMON_REEL_BRIEF.md` and the reference reels.

1. **Each reel stands alone, with no book jargon.** Write for someone who has never seen the account or read the book. Do not use the book's coined names, chapter titles or internal terms, and do not say "in my book I call this". Explain the idea in plain words. The book is named only in the CTA. This replaces the playbook's S3 "name it" beat.
2. **Open on a concrete moment.** The first line puts the viewer inside a specific moment they recognise (reel 005: "You get a job offer with a fifty percent hike."). Do not open on an abstract claim, a definition, or a question about a concept.
3. **Every line is a complete sentence.** Each voiceover line has a subject and a verb and reads on its own. No one-word or fragment lines ("Runway.", "Salary.", "Same salary."). Reels 004 and 005 still contain a few fragments; copy their explaining voice, not those lines.
4. **Approved scripts are kept word for word.** Once Pallav approves a script, the TTS input, burned-in captions, on-screen text and caption pack use its exact words. Do not trim, tidy, re-punctuate or "improve" it. The only allowed change is writing `9to5` as "nine-to-five" in the TTS input. Any other change goes back to Pallav (see [approval-gates.md](approval-gates.md)).
5. **Voiceover about 10% faster after reel 014.** From reel 015 on, process the take to about 188 words per minute with ffmpeg `atempo` (pitch preserved). `scripts/process_vo.py` does this automatically from the reel folder number. Do not re-render or speed up reel 014 or earlier. Details: [docs/reels.md](../docs/reels.md), step 5.
6. **Review reels go to Pallav as 540p mp4 attachments.** Attach a 540×960 mp4 file to the review message. Do not send a Drive link, a contact sheet on its own, or the posting-quality mp4.
7. **No avatars.** No HeyGen, no face panel, no talking-head hook or close, no split-screen layout. Quit 9to5 reels are full-frame L2 motion graphics only.
8. **No memes.** Do not make, propose or schedule memes for Quit 9to5, and do not use meme templates or meme formats inside reels. [docs/memes.md](../docs/memes.md) is kept for history only.
9. **No financial-advice line.** See section 5.
10. **Captions go one per message.** Send each caption (Instagram/LinkedIn, Threads, Substack Note) to Pallav as its own message, one caption per message, so he can reply to each.

## 10. Instagram cards and autonomous drafts (19 Dec 2026)

- **Unmistakably about Quit 9to5:** every Quit 9to5 Instagram card and post must be visibly and unmistakably about 9to5 jobs, quitting a 9to5, or building an independent career beyond it. Never pull generic self-help or productivity lines (such as a cheap-dopamine or screen-time line) out of context from the book. A line can be verbatim from the book and still fail if, on its own, it reads like generic self-help rather than Quit 9to5.
- **High editorial bar for autonomous drafts:** autonomous Quit 9to5 content must meet a high editorial quality bar and must never be low-effort filler. When drafting autonomous Instagram content, generate and benchmark candidates with the installed Anti-gravity, Claude and ChatGPT CLIs, then compare which is actually good. If a CLI cannot be reached, ask before treating the benchmark as complete. Autonomous Instagram posting is not enabled.
