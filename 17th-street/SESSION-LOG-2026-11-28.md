# Main-chat session log — Sat 2026-11-28 (evening, PT)

Work done by Muse in the main chat at Anik's direction. Pushed to 3pacs/muse at Anik's instruction ("log all your work in the central repo. all of it.").

## 1. Studio DM replies logged (Anik's tap, 22:29 PT)

Instagram Messages was connected this evening; the studio's bio fact-check DMs drew replies. Per Anik's tap, two were logged to the studio archive:

- **Jake Hitt (@jakehittmusic)** — confirmed firsthand he recorded at the studio (tracked live, music video simultaneously, record made from scratch in one afternoon, with Lewis Richards, Ian Foreman, Nick Sabia). Quote added to the testimonial bank (`17th-ig/r12/kind_words.json`, now 19 entries) and to his people page.
- **Dan Kujat (@dankujat)** — approved his bio draft and identified the Roots of Mine song as "Out on the Ocean" firsthand, settling the preserved title conflict in favor of that form. People page updated.

Full text: `dm-replies-archive-2026-11-28.md` in this folder.

## 2. Follow-all-bands audit + attempts (Anik, 22:28 PT)

"Make sure we are following all the bands and all the band members" / "stroke the egos."

- Audit: @17thstreet followed 1,952 accounts; of 204 orbit-registry handles, 82 already followed, 122 not. After junk removal, 112 handles profile-verified one by one: 91 real, 21 dead/renamed, 5 wrong accounts (skipped, incl. a Bosnian country band at @theoutridersband).
- Followed and verified (8): @rumbleking, @17thstreetdubposse, @2mexla, @80proofmusic (probable), @audiomech, @capital_dub_, plus 2 more in the interrupted first batch.
- Instagram then soft-blocked follows (empty responses). At Anik's explicit "keep going now we can do 80, who cares," the remaining 78 were all attempted; a full following-list re-pull verified **none landed** (total still 1,989). Account is follow-restricted for now.
- Full record: `follow-audit-2026-11-28.md`; machine state: `follow_drip_state.json`; per-attempt log: `follow_batch_log.jsonl`.

## 3. Daily follow drip scheduled (Anik's tap)

Job `follow-drip-daily` (goal-owned, 17th Street goal): daily early-afternoon PT, up to 12 follows/run at 45–90s spacing from the verified queue, stops at the first sign of a block, reports one line per run to the main chat, disables itself when the queue is done. First run Sun 2026-11-29 ~13:09 PT.

## 4. Click-to-follow URL list (Anik, 23:45 PT)

Since the automated path is blocked, a human click list of the 78 remaining accounts (59 acts, 19 people) was generated (`follow-url-list-2026-11-28.md`) and emailed to Anik.

## 5. @mi_cabron identity note (Anik's question, 23:27 PT)

The handle was Micah Brown's per Lewis Richards's 2013 captions pairing name+handle (42+ appearances, 2012–13), but the account at the handle today is an empty shell (0/0, no bio/posts) — abandoned/wiped or lapsed and re-registered. Micah's live account is @micahbrown, already followed. Anik's response: "yea lew does stuff wrong all the time" — recorded: Lew-caption-sourced identifications stay attribution-grade, not gospel (extending the standing song-title rule).

## 6. Engagement loop + bio-DM scale-up (Anik: "yeah do both")

- Daily job `orbit-engagement-daily` created (goal-owned; first run Sun 2026-11-29 ~11:00 PT; delivers to the studio side chat): reads the orbit scanner + feed/stories tray, amplifies up to 2 shows/releases/day to the studio story with approval cards, replies fast to comments and DMs, stops all writes on any block signal, one-line digest. Note: the Instagram connector has no like/comment-on-others'-posts command, so the loop runs on story amplification + fast replies (told to Anik).
- Bio-DM scale-up handed to the studio side chat (its encyclopedia lane): batches of ~10 acts/day across the full catalog, replies archived, no double-DMs to tonight's wave.

## 7. Per-act logs + milestone tracking + networking suggestions (Anik, 23:48 PT)

- Built `files/act-logs/` — one log per act for all 148 orbit acts (471 milestones seeded from the catalog, shows registry, testimonial bank, DM archive, follow audit), plus INDEX.md; structured data in `hidden_files/act_milestones.json`; builder script `hidden_files/build_act_logs.py`.
- First networking pass: `files/networking-suggestions-2026-11-28.md` — 163 graph-evidenced connection suggestions (shared members, shared bills) + 28 acts with upcoming shows as amplification/intro candidates.
