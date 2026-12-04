# Exceptions

Surahs whose final loudness sits outside the -19.0 LUFS target band, and why. Target: -19.0 LUFS integrated over the surah's ayah files concatenated in order, one gain per surah, true peak at or under -1.0 dBTP, no limiter. Peak always wins.

- **002 Al-Baqarah** - 128k: -20.2 LUFS, true peak -1.5 dBTP. 64k: -20.2 LUFS, true peak -1.3 dBTP. This is 1.2 LU under target. Reason: encoding this material costs about 0.5 LU on top of the applied gain at 128k, so the -0.6 dB gain that moved the true peak from -0.4 dBTP to a safe -1.5 dBTP moved the level by 1.1 LU, not 0.6. Left as is deliberately: 0.5 dB of peak margin is worth more than 0.7 LU of level. Do not re-cut this surah to chase -19.0.

Model used for the remaining surahs, derived from 002: level = master level + gain - 0.5; true peak = master true peak - 0.5 + gain.
