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
