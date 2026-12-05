# STATE - Abdul Basit murattal mushaf, ayah-by-ayah

Written 2026-12-04 06:25 (Africa/Cairo) when cutting was parked. A fresh agent should be able to resume from this file alone.

## Live and verified (all pushed, both repos)

Repos: `github.com/mahmoud01090723076-max/abdulbasit-murattal-radio-128kbps-ayat` and `...-64kbps-ayat`. Format: mp3 stereo, 128 kbps (48 kHz, except 079-081 at 44.1 kHz) and 64 kbps 44.1 kHz. Naming: `SSSAAA.mp3`, surah + ayah, zero-padded, plus `SSS000.mp3` for the basmala of a surah where the plan calls for it.

| surah | files | 128k head | 64k head |
| --- | --- | --- | --- |
| 006 (ayat 106-165 only, additive) | 60 | 359a502 | 6f64474 |
| 007 Al-A'raf | 207 | 2cef74e | bf01390 |
| 008 Al-Anfal | 76 | b90b9b2 | 730a939 |
| 009 At-Tawbah | 129 | 1d974ec | 01194ab |
| 010 Yunus | 110 | 63ab75d | d421c49 |
| 011 Hud | 124 | 6d73ce1 | a6a8420 |
| 012 Yusuf | 112 | 1831729 | 5ccf843 |
| 013 Ar-Ra'd | 44 | 3e16da8 | 3994f4b |
| 051 (level pass only, -23.7 to -19.0 LUFS) | 61 | f68c5c8 | 4623b08 |
| 067 Al-Mulk | 31 | d1c02c4 | 4883b09 |
| 068 Al-Qalam | 53 | 5c26c9f | 21ce58e |
| 069 Al-Haqqah | 53 | b3e21a4 | a4fce4d |
| 070 Al-Ma'arij | 45 | b6c696c | e32068d |
| 071 Nuh | 29 | 2bd4e7e | eb4b91c |
| 072 Al-Jinn | 29 | db7ef25 | fc184ab |
| 073 Al-Muzzammil | 21 | f5c1857 | 3c84e21 |
| 074 Al-Muddaththir | 57 | b6ec690 | e33be04 |
| 075 Al-Qiyamah | 41 | d006ce2 | e47fc7c |
| 079 An-Nazi'at | 47 | c4d0c3c | abe85c8 |
| 080 Abasa | 43 | 8878e68 | 5b55907 |
| 081 At-Takwir | 30 | 0aa3099 | f0a1202 |

007's head commit is the newest one, carrying the 007156|007157 repair and the source-repeat log. EXCEPTIONS.md in both repos records every deliberate exception: level misses, sample rates, 072's single gain across parts 248/249, the 007 join repairs, and the seven source repeats with master timestamps.

## Left to do

1. **Count-audit reading, 006-013.** 204 files carry a count or ratio flag. 35 have been read by full-file transcription and are recorded in `work/countaudit.json`; every one so far is ASR noise (single short words like في, يا, من, عن) or a source repeat. 192 remain. The worklist is `/tmp/flagged.txt` (regenerate: run `audit2.py <part>` for 219-226 and keep keys starting 006-013). Resume with:
   `cd /downloads/ab && python3 batchaudit.py 219,220,221,222,223,224,225,226 @/tmp/flagged.txt 95`
   It is checkpointed in `work/countaudit.json` and prints only files with foreign or missing words. Roughly 8 s a file.
2. **The verifier's AB per-part level table.** Nothing may be gained until it lands. When it does: 072 spans parts 248 and 249 and carries one combined gain (+3.95 dB), so its 249-side files must not be given a part-249 figure. 051 already sits at -19.0 LUFS measured after the final encode and must not be re-pushed.
3. Nothing else. Every surah in this range is cut, measured, pushed and live-counted.

## Method rules that are load-bearing here

- Cut only from the official radio master (`api.misrquran.gov.eg`, HLS, AES-128, mp3 128k/48k stereo) at the midpoint of the sheikh's natural pause.
- `-45 dB` silencedetect, not -32: a softly spoken word reads as silence at -32. For any boundary whose silence is under 0.5 s, check RMS 150 ms either side and move the cut if it lands inside speech.
- Merged-silence rule: two silences separated by less than 0.3 s of noise, whose merged run exceeds 8 s, are one pause; cut at the merged midpoint. This is what fixed 007156|007157.
- The sheikh repeats phrases inside long ayat. Confirm by reading the master at the file's own span; a repeat found that way stays and is logged in EXCEPTIONS.md.
- A file's head or tail silence ceilings are 1.5 s and 2.0 s; ceilings only, never pad, never lengthen.
- One gain per surah, measured on the surah's own concatenated audio, never per-file medians. Re-encoding costs about 0.4-0.5 LU, so always re-measure after the final encode.
- Never trust `raw.githubusercontent.com`; it is stale. Use the git blob API or `ls-remote`.
- GitHub token: `/home/sandbox/.vault/github-token-2ddc96/password` (never print). Push with an `https://x-access-token:$tok@...` URL, `git pull --ff-only` first, explicit `git add -- <paths>`, never `git add -A`, never rebase, never force-push, never delete.

## Tooling in /downloads/ab

`pipe.py` (fetch, silence, transcribe, expected words), `align.py` (chunked checkpointed ASR, plan build), `run.py` (checkpointed driver), `repair.py`, `refix.py`, `setbound.py` (move a boundary and re-cut both neighbours), `recutg.py` (re-cut named files with a fixed gain into both trees), `bcheck.py` (RMS either side of short boundaries), `lsil.py`, `tailfrag.py`, `clipchk.py`, `gain.py` (per-surah gain + apply), `multigain.py`, `loud.py`, `stale.py`, `dcheck.py`, `audit2.py` (speech seconds, fraction, sub-1.2 s, count vs ayah), `vchk3.py` (full-file transcription against the ayah's own words), `mw.py` (master read at a file's own span, with timestamps), `batchaudit.py` (resumable read of flagged files), `push.py` (per-surah push with explicit paths and live count), `vocab.py`.

Masters in `raw/` (219-226, 248, 249, 250), plans and transcripts in `work/`, output trees in `out/128` and `out/64`, working repos in `repo-128` and `repo-64`.
