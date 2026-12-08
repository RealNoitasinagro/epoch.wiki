# Value types

Epoch shows 33 kinds of values. This page lists how they differ: what they measure, and how they are displayed. The names in the first column are the `valueType` names used in [config files](https://github.com/RealNoitasinagro/epoch/blob/main/example_configs/CONFIG_MANUAL.md).

_Generated from the code of Epoch 1.8.0 on 2026-12-08. Do not edit by hand._

## What a value measures

| ValueType | Category | Zone-dependent | Time scale | Epoch / reference | Unit | Resolution |
|---|---|---|---|---|---|---|
| `date` | Civil | ✓ | Civil (UTC + zone offset) | – | calendar date | 1 day |
| `time` | Civil | ✓ | Civil (UTC + zone offset) | – | h:min:s | 1 s |
| `dateTime` | Civil | ✓ | Civil (UTC + zone offset) | – | date, h:min:s | 1 s |
| `daySecond` | Civil | ✓ | Civil (UTC + zone offset) | local midnight | s | 1 s |
| `dayMinute` | Civil | ✓ | Civil (UTC + zone offset) | local midnight | min:s | 1 s |
| `dayPercent` | Civil | ✓ | Civil (UTC + zone offset) | local midnight | % of the day | 0.001 % (0.864 s)[^1] |
| `sevenSegmentClock` | Civil | ✓ | Civil (UTC + zone offset) | – | h:min:s | 1 s |
| `analogClock12h` | Civil | ✓ | Civil (UTC + zone offset) | – | hands, 12-hour dial | 1 s |
| `analogClock24h` | Civil | ✓ | Civil (UTC + zone offset) | – | hands, 24-hour dial | 1 s |
| `fuzzyTime` | Civil | ✓ | Civil (UTC + zone offset) | – | words, 6 levels (day or night to minute) | 5 min (default), 1 min at best |
| `fuzzyClock` | Civil | ✓ | Civil (UTC + zone offset) | – | sector or hand, 5 levels | 5 min (default), 1 day part at the coarsest |
| `unixSeconds` | Technical | – | UTC (POSIX: leap seconds not counted) | 1970-01-01 00:00:00 UTC | s | 1 s |
| `tai` | Technical | – | TAI (continuous; TAI − UTC = 37 s since 2017) | 1970-01-01 00:00:00 UTC (Unix epoch) | s | 1 s |
| `gps` | Technical | – | GPS time (continuous; TAI − 19 s) | 1980-01-06 00:00:00 UTC | s | 1 s |
| `gmst` | Astronomical | – | Mean sidereal time (from UTC) | – | sidereal h:min:s | 1 s |
| `lmst` | Astronomical | – | Mean sidereal time (from UTC) | – | sidereal h:min:s | 1 s |
| `julianDate` | Astronomical | – | UTC | -4712-01-01 12:00:00 UT (Julian calendar) | days | 0.00001 d (0.864 s) |
| `reducedJulianDate` | Astronomical | – | UTC | 1858-11-16 12:00:00 UT | days | 0.00001 d (0.864 s) |
| `modifiedJulianDate` | Astronomical | – | UTC | 1858-11-17 00:00:00 UT | days | 0.00001 d (0.864 s) |
| `dublinJulianDate` | Astronomical | – | UTC | 1899-12-31 12:00:00 UT | days | 0.00001 d (0.864 s) |
| `cnesJulianDate` | Astronomical | – | UTC | 1950-01-01 00:00:00 UT | days | 0.00001 d (0.864 s) |
| `ccsdsJulianDate` | Astronomical | – | UTC | 1958-01-01 00:00:00 UT | days | 0.00001 d (0.864 s) |
| `modifiedJulianDate2000` | Astronomical | – | UTC | 2000-01-01 00:00:00 UT | days | 0.00001 d (0.864 s) |
| `decimalTime` | Curiosities | ✓ | Civil (UTC + zone offset) | local midnight | decimal h, min, s | 1 decimal s (0.864 s)[^1] |
| `swatchBeats` | Curiosities | – | BMT (UTC+1) | midnight BMT | .beats (1/1000 day) | 0.01 .beat (0.864 s) |
| `newEarthTime` | Curiosities | – | UTC | midnight UTC | ° (1/360 day) | 0.01° (2.4 s) |
| `binaryClockColumns` | Curiosities | ✓ | Civil (UTC + zone offset) | – | binary digits | 1 s |
| `binaryClockBcd` | Curiosities | ✓ | Civil (UTC + zone offset) | – | binary digits | 1 s |
| `binaryClockString` | Curiosities | ✓ | Civil (UTC + zone offset) | – | binary digits | 1 s |
| `octalTime` | Curiosities | ✓ | Civil (UTC + zone offset) | local midnight | s, base 8 | 1 s |
| `hexadecimalTime` | Curiosities | ✓ | Civil (UTC + zone offset) | local midnight | s, base 16 | 1 s |
| `romanNumeralsTime` | Curiosities | ✓ | Civil (UTC + zone offset) | – | h:min:s, Roman numerals | 1 s |
| `doomsdayClock` | Curiosities | – | UTC (table by year) | midnight | h:min:s | static (setting by year) |

## How a value is displayed

Examples: 2026-07-04T14:05:09.000Z (zone-dependent values in Europe/Berlin).

| ValueType | Graphical | Optional part | Details line | Remaining | Example |
|---|---|---|---|---|---|
| `date` | – | – | ISO week, day of the year | – | `Sat, 2026-07-04 / week 27 · day 185` |
| `time` | – | seconds (follows time format) | time zone, offset | ✓ | `16:05:09 / CEST (UTC+02:00)` |
| `dateTime` | – | seconds (follows time format) | time zone, offset | – | `Sat, 2026-07-04 16:05:09 / CEST (UTC+02:00)` |
| `daySecond` | – | – | time zone, offset | ✓ | `57,909 / CEST (UTC+02:00)` |
| `dayMinute` | – | seconds | time zone, offset | ✓ | `965:09 / CEST (UTC+02:00)` |
| `dayPercent` | – | decimals | time zone, offset | ✓ | `67.024 / CEST (UTC+02:00)` |
| `sevenSegmentClock` | ✓ | seconds | – | – | (graphic) |
| `analogClock12h` | ✓ | seconds | – | – | (graphic) |
| `analogClock24h` | ✓ | seconds | – | – | (graphic) |
| `fuzzyTime` | – | – | – | – | `five past four` |
| `fuzzyClock` | ✓ | – | – | – | (graphic) |
| `unixSeconds` | – | – | – | – | `1,783,173,909` |
| `tai` | – | – | – | – | `1,783,173,946` |
| `gps` | – | – | – | – | `1,467,209,127` |
| `gmst` | – | – | angle in degrees | – | `08:57:51 / 134.4625°` |
| `lmst` | – | – | angle in degrees | – | `09:30:26 / 142.6083°` |
| `julianDate` | – | – | – | – | `2,461,226.08691` |
| `reducedJulianDate` | – | – | – | – | `61,226.08691` |
| `modifiedJulianDate` | – | – | – | – | `61,225.58691` |
| `dublinJulianDate` | – | – | – | – | `46,206.08691` |
| `cnesJulianDate` | – | – | – | – | `27,943.58691` |
| `ccsdsJulianDate` | – | – | – | – | `25,021.58691` |
| `modifiedJulianDate2000` | – | – | – | – | `9,681.58691` |
| `decimalTime` | – | seconds | time zone, offset | ✓ | `6ʰ70ᵐ24ˢ / CEST (UTC+02:00)` |
| `swatchBeats` | – | decimals | – | ✓ | `@628.58` |
| `newEarthTime` | – | decimals | – | ✓ | `211.29°` |
| `binaryClockColumns` | ✓ | seconds | – | – | (graphic) |
| `binaryClockBcd` | ✓ | seconds | – | – | (graphic) |
| `binaryClockString` | – | seconds | – | – | `10000:000101:001001` |
| `octalTime` | – | – | – | – | `161065` |
| `hexadecimalTime` | – | – | – | – | `0_E2_35` |
| `romanNumeralsTime` | – | seconds | – | – | `XVI:V:IX` |
| `doomsdayClock` | – | – | – | ✓ | `23:58:35` |

## Notes

- **Zone-dependent**: ✓ = depends on the chosen time zone (marked with a globe in the app), – = the same everywhere.
- **Resolution**: smallest step of the default display; hidden seconds or decimals make it coarser.
- **Remaining**: ✓ = can show what is left of the day instead of what has elapsed (config suffix `|rem`).
- About **leap seconds**: Epoch takes UTC from the system clock and never shows a second :60. TAI and GPS time are continuous scales without leap seconds; Epoch derives them from UTC with a table of the 27 leap seconds inserted since 1972, also for moments chosen with Time Shift.
- [^1] Steps in seconds assume a day of 86,400 s. On days with a clock change (23 or 25 hours, Lord Howe: 23.5 or 24.5, Troll: 22 or 26), day percent and decimal time relate to the real length of the day, so their steps are slightly different. All other values keep their resolution.

## Further reading

- `sevenSegmentClock`: <https://en.wikipedia.org/wiki/Segment_display#Seven-segment_display>
- `analogClock24h`: <https://en.wikipedia.org/wiki/24-hour_analog_dial>
- `unixSeconds`: <https://en.wikipedia.org/wiki/Unix_time>
- `tai`: <https://en.wikipedia.org/wiki/International_Atomic_Time>
- `gps`: <https://en.wikipedia.org/wiki/GPS_time#Timekeeping>
- `gmst`: <https://en.wikipedia.org/wiki/Sidereal_time>
- `lmst`: <https://en.wikipedia.org/wiki/Sidereal_time>
- `julianDate`: <https://en.wikipedia.org/wiki/Julian_day>
- `reducedJulianDate`: <https://en.wikipedia.org/wiki/Julian_day#Variants>
- `modifiedJulianDate`: <https://en.wikipedia.org/wiki/Julian_day#Variants>
- `dublinJulianDate`: <https://en.wikipedia.org/wiki/Julian_day#Variants>
- `cnesJulianDate`: <https://en.wikipedia.org/wiki/Julian_day#Variants>
- `ccsdsJulianDate`: <https://en.wikipedia.org/wiki/Julian_day#Variants>
- `modifiedJulianDate2000`: <https://en.wikipedia.org/wiki/Julian_day#Variants>
- `decimalTime`: <https://en.wikipedia.org/wiki/Decimal_time>
- `swatchBeats`: <https://en.wikipedia.org/wiki/Swatch_Internet_Time>
- `newEarthTime`: <https://en.wikipedia.org/wiki/New_Earth_Time>
- `binaryClockColumns`: <https://en.wikipedia.org/wiki/Binary_clock>
- `binaryClockBcd`: <https://en.wikipedia.org/wiki/Binary_clock>
- `binaryClockString`: <https://en.wikipedia.org/wiki/Binary_clock>
- `romanNumeralsTime`: <https://en.wikipedia.org/wiki/Roman_numerals>
- `doomsdayClock`: <https://thebulletin.org/doomsday-clock/>
