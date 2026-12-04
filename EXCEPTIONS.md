# Exceptions

Surahs whose final loudness sits outside the -19.0 LUFS target band, and why. Target: -19.0 LUFS integrated over the surah's ayah files concatenated in order, one gain per surah, true peak at or under -1.0 dBTP, no limiter. Peak always wins.

- **002 Al-Baqarah** - 128k: -20.2 LUFS, true peak -1.5 dBTP. 64k: -20.2 LUFS, true peak -1.3 dBTP. This is 1.2 LU under target. Reason: encoding this material costs about 0.5 LU on top of the applied gain at 128k, so the -0.6 dB gain that moved the true peak from -0.4 dBTP to a safe -1.5 dBTP moved the level by 1.1 LU, not 0.6. Left as is deliberately: 0.5 dB of peak margin is worth more than 0.7 LU of level. Do not re-cut this surah to chase -19.0.

Model used for the remaining surahs, derived from 002: level = master level + gain - 0.5; true peak = master true peak - 0.5 + gain.

- **005 Al-Ma'idah** - 128k: -19.8 LUFS, true peak -1.1 dBTP. 64k: -20.3 LUFS, true peak -1.4 dBTP. Peak-bound: the surah started at -20.4 LUFS with a true peak of -1.6 dBTP, so the level needed +1.4 dB to reach -19.0, but that would have put the true peak at about -0.2. The most gain the peak ceiling allows is +1.1, and +1.0 was applied, leaving a small margin rather than sitting exactly on -1.0. Landed 0.8 LU under target. Do not re-cut this surah to chase -19.0.

- **110 An-Nasr** - the live files are a natural-silence cut from the official radio master, not from an mp3quran copy. An earlier report said the radio drops words in this surah; the four live files were transcribed on 4 Dec and all three ayat read complete ("إذا جاء نصر الله والفتح", "ورأيت الناس يدخلون في دين الله أفواجا", "فسبح بحمد ربك واستغفره إنه كان توابا"). Left as is deliberately: no missing words showed up in the bytes. 128k level -19.0 LUFS, true peak -4.9 dBTP.

- **006 Al-An'am** - 128k: -19.5 LUFS, true peak -1.2 dBTP. 64k: -19.9 LUFS, true peak -2.1 dBTP. Peak-bound: started at -20.3 LUFS with a true peak of -1.9 dBTP, so -19.0 needed +1.8 dB, which would have put the peak near -0.1. The peak ceiling allows about +1.4; +1.3 was applied to keep a margin, landing 0.5 LU under target. Do not re-cut this surah to chase -19.0.

## Accepted: uneven pause splits

In these surahs a boundary sits near the start of its pause (about 0.1 s of silence before the cut, 0.9 s after) instead of at the midpoint. Nothing is clipped, no word is split, and the total pause is intact across the two files, so this is not audible. Left as cut on purpose; do not re-cut for this alone.

- **081 At-Takwir**: 11 boundaries.
- **084 Al-Inshiqaq**: 4 boundaries.
- **088 Al-Ghashiyah**: 2 boundaries.
- **106 Quraysh**: 1 boundary (106003, 0.83 s / 0.62 s).

## Station announcement inside a retained span

- **007 Al-A'raf, file 007049 (re-cut 2026-12-04)**: master part 220 carries a station announcement at 807.0-809.0 s, continuous speech at -13.6 to -17.4 dB, unintelligible, containing no word of ayah 49. The earlier cut placed it at the head of 007049. 007048 now ends at 805.50 s, the midpoint of the real silence after ayah 48 (804.25-807.0 s), and 007049 begins at 809.30 s, just before ayah 49's first word "أهائلاء" at 809.82 s. The announcement is excluded from the mushaf; no ayah audio is lost and no word is split. 007049 is 25.45 s.

## Joins rebuilt from the master (2026-12-04)

Fifteen files of 007 were re-cut from the master at the pause midpoint after the word-end test showed a misaligned boundary: 007006, 007007, 007020, 007021, 007097, 007098, 007124, 007125, 007129, 007130, 007156, 007157, 007158, 007179, 007180. Three of them had a word of the ayah missing from the mushaf entirely (007021 "وقاسمهما", 007129 "تعملون", 007125 "قالوا"), and 007158 had lost "قل يا أيها الناس". All are restored. 007063|007064 was the only one of the eleven flagged joins that needed nothing.

## Per-part gain, 007 Al-A'raf (2026-12-04)

The master's three parts carry different source levels, so the surah is normalised per master part, not per file and not as a whole. Gains applied on top of the earlier -0.2 dB surah pass, target -19.0 LUFS, 0.5 LU included for the re-encode cost:

| part | ayat | 128k gain | 64k gain |
| --- | --- | --- | --- |
| 219 | 1-26 | +0.9 dB | +1.3 dB |
| 220 | 27-116 | -0.6 dB | -0.2 dB |
| 221 | 117-206 | +1.5 dB | +1.9 dB |

Measured after the pass: 128k parts -18.9 / -18.9 / -19.0, whole surah -18.9 LUFS at -2.9 dBTP. 64k parts -18.9 / -19.0 / -18.9, whole surah -18.9 LUFS at -1.7 dBTP. No part is peak-bound.

- **028 Al-Qasas, 028043** - truncated last ayah, re-cut 4 Dec from radio master part 236 (audioRef 11127358). The live file was 27.72 s with speech running to its edge and the transcript stopping at "يتذك"; 028044 opens at 28:44, so the tail of "لعلهم يتذكرون" was missing from the repo, not misplaced in the neighbour. Located in the master by matching the file's own internal 1.55 s pause (16.76-18.31 inside the file) to master silence 1641.23-1642.82, which puts the file start at 1624.47; the pause after 28:43 runs 1652.19-1653.90, so the new file ends at its midpoint, 1653.05. New file 28.58 s, 48 kHz, no gain change (-17.5 LUFS, -5.0 dBTP, identical to the old file). Transcript now 16 words against the ayah's 16.

## Sample rates, 128k repo (logged 2026-12-04)

Every file cut from the radio master is mp3 stereo 128 kbps at 48 kHz, the master's own rate, except three surahs encoded at 44.1 kHz:

- **079 An-Naziat**, **080 Abasa**, **081 At-Takwir**: 44.1 kHz, 128 kbps, stereo.

The masters for those three (part 250) are 48 kHz like the rest, so 44.1 kHz was a choice at encode time, not a property of the source. It is left as is deliberately. Re-encoding them to 48 kHz would add a second lossy generation for no audible gain, and 44.1 kHz 128 kbps is a standard, universally playable format. Do not "fix" the rate by re-encoding these files.

The 64k repo is uniformly mp3 stereo 64 kbps at 44.1 kHz, and it carries no m4a files. A description of this project elsewhere mentions m4a/AAC; that does not match these repositories and no m4a should be introduced to match it.

## 072 Al-Jinn: one gain across two masters (logged 2026-12-04)

072 spans two radio parts: ayat 1-19 are on part 248 and ayat 20-28 on part 249. The two regions were measured separately and combined by duration-weighted energy, and a single gain of +3.95 dB was applied to all 29 files. The surah measures -19.0 LUFS after the final encode.

Consequence for anyone applying a per-part level table: 072 was not normalised per part. Its 249-side files do not carry a part-249 figure, and giving either half its own part gain would break the surah's single-gain consistency and leave a step in the middle of the surah. Treat 072 as one unit.

## 007156 and 007157 re-cut a second time (2026-12-04)

The earlier join rebuild left this boundary about three seconds early, in continuous speech with no pause near it. Master part 221 recites ayah 156's last words "بآياتنا يؤمنون" at 1202.84-1206.80. The pause after them is 1207.23-1208.65, a broken run of four short silences (0.29, 0.27, 0.26, 0.21 s) with no gap over 0.3 s, so the merged-run rule gives a midpoint of 1207.94, and "الذين يتبعون الرسول" begins at 1209.26.

The join now sits at 1207.94. 007156 is 51.27 s and ends on "يؤمنون"; 007157 is 108.15 s and opens on "الذين يتبعون". Both were re-cut from the master and the part's gain re-applied, then re-measured: 007156 -20.7 LUFS at 128k and -21.1 at 64k, 007157 -22.1 and -22.6, true peaks -6.5 dBTP or better, unchanged from before the repair. Neighbours 007155 and 007158 untouched.

## Source repeats kept (2026-12-04)

The sheikh repeats a phrase inside some long ayat. These repeats are in the official radio master, not an artefact of the cut, so they stay and are logged here so a listener does not report them as faults. Each was confirmed by reading the master at the file's own span, not by trusting a transcript.

- **007157** (part 221): "الذين يجدونه مكتوبا عندهم في التوراة والإنجيل" at 1224.86-1229.44 and again 1233.56-1243.58.
- **008070** (part 222): "أن يعلم الله في قلوبكم خيرا يؤتكم خيرا مما أخذ منكم" at 1501.09-1513.43 and again 1513.43-1527.77, the second pass opening on "أن".
- **010024** (part 224): "مما يأكل الناس والأنعام" at 353.06-356.88 and again 359.32-364.18.
- **010088** (part 224): "ربنا إنك آتيت فرعون وملأه زينة وأموالا في الحياة الدنيا" at 1609.95-1623.83 and again 1634.69-1639.37; "ربنا اطمس على أموالهم وشدد على قلوبهم" at 1644.51-1650.49 and again 1651.93-1659.67.
- **010090** (part 224): "حتى إذا أدركه الغرق قال آمنت" at 1699.55-1702.11 and again 1704.17-1712.21.
- **009120** (part 223): "ولا ينالون" at 2157.65-2161.65 and again from 2163.69.
- **074031** (part 249): "ليستيقن الذين أوتوا الكتاب" at 603.55-608.69 and again 610.53-615.11; "ويزداد الذين آمنوا إيمانا" at 615.11-622.07 and again 622.07-630.13; "وليقول الذين في قلوبهم مرض" at 638.19-644.89 and again 646.61-652.89.
