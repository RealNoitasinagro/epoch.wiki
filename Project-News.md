### [2026-11-18] About time zone timeliness, time zone abbreviations, and how to (not) lock yourself out

Epoch's latest version [1.7.0](https://github.com/RealNoitasinagro/epoch/releases/tag/v1.7.0) still
has **IANA db `2026e`**, although `2026f` is already available. This should hopefully not cause a
lot of headaches (for Cuba, see note from Nov 1st). In general, I prefer to use the official
[timezone](https://pub.dev/packages/timezone) package for Epoch of course, but if necessary, I
would consider including an updated fork.

**Time zone abbreviations:** They are
often [problematic](https://www.iana.org/time-zones/theory#abbreviations), ambiguous and/or
controversial (as you can see on the [tz mailing list](https://lists.iana.org/hyperkitty/list/tz@iana.org/)).
Consider "IST", for example: India Standard Time? Israel Standard Time? Irish Standard Time, or
Irish Summer Time? (Interestingly, in Ireland Summer Time is actually Standard Time.)
I don't have any plans for including explanations for them in the app. Instead, here are a
couple of places if you want to look up what they stand for (in no particlar order, you might
notice some inconsistencies between them):
- https://en.wikipedia.org/wiki/List_of_time_zone_abbreviations
- https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
- https://timeapi.io/documentation/iana-timezones
- https://www.timeanddate.com/time/zones/
- https://www.uhrzeit.org/blog/abkuerzungen-und-begriffe-rund-um-die-zeit#zeitzonen

**Caution with manual configuration**: I ran into an issue with a black screen when I loaded a
handwritten config on Linux with 1.7.0. It turned out I had written a string in a place where an
integer was expected (a color for the Focus screen), while a `startup_focus_value` was set. On
Linux, the solution was easy: load an
[empty JSON config](https://github.com/RealNoitasinagro/epoch/blob/main/example_configs/reset_to_defaults.json)
on the console to reset the faulty internal one. On Android, your only options would have been
to either delete the app's data from the corresponding Android screen (cache clearing would
probably not suffice), or a reinstallation. So be careful. The next app version will check for
invalid entries in the config.

---

### [2026-11-01] What to do if Epoch's IANA database is behind the latest?

Concrete example: Cuba has very recently decided to continue DST today, resulting in a new release
of the IANA database [`2026f`](https://www.iana.org/time-zones/releases/2026f). Apparently, this is
not a permanent thing, and for Nov 2027, it is planned to go back to standard time.
Epoch's current version [1.6.0](https://github.com/RealNoitasinagro/epoch/releases/tag/v1.6.0)
has [timezone](https://pub.dev/packages/timezone) 0.11.2 with IANA db `2026e` and will therefore
incorrectly make the switch from CDT (UTC-04:00) to CST (UTC-05:00).  \
Several possible workarounds:

- Find a different time zone that shows the now correct time for Cuba and set a custom label. (Not
  recommended.)
- Add `America/Havana` on your preferred tab and *pin it to DST*, at least until Epoch comes with a
  newer timezone package. (Recommended.)
- If you have the Flutter tool chain and cloned the Epoch repo:
  run [update_timezone_to_latest_iana_db.sh](https://github.com/RealNoitasinagro/epoch/blob/main/update_timezone_to_latest_iana_db.sh)
  and build Epoch yourself.

<details>
<summary>Click to expand to see screenshots</summary>

<p>
<a href="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-34-30.png"><img src="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-34-30.png" width="350" alt="2026e still has the wrong transition"></a>
<a href="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-50-09.png"><img src="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-50-09.png" width="350" alt="Set to Always summer time"></a>
</p>
<p>
<a href="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-54-54.png"><img src="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-54-54.png" width="350" alt="2026e"></a>
<a href="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-58-05.png"><img src="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-58-05.png" width="350" alt="2026f"></a>
</p>
<p>
<a href="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-58-13.png"><img src="https://raw.githubusercontent.com/wiki/RealNoitasinagro/epoch/images/2026-11-01_09-58-13.png" width="350" alt="next transition Nov 2027"></a>
</p>

</details>
