### [2026-11-01] What to do if Epoch's IANA database is behind the latest?
Concrete example: Cuba has very recently decided to continue DST today, resulting in a new release of the IANA database [`2026f`](https://www.iana.org/time-zones/releases/2026f). Apparently, this is not a permanent thing, and for Nov 2027, it is planned to go back to standard time.
Epoch's current version [1.6.0](https://github.com/RealNoitasinagro/epoch/releases/tag/v1.6.0) has [timezone](https://pub.dev/packages/timezone) 0.11.2 with IANA db `2026e` and will therefore incorrectly make the switch from CDT (UTC-04:00) to CST (UTC-05:00).  \
Several possible workarounds:
- Find a different time zone that shows the now correct time for Cuba and set a custom label. (Not recommended.)
- Add `America/Havana` on your preferred tab and *pin it to DST*, at least until Epoch comes with a newer timezone package. (Recommended.)
- If you have the Flutter tool chain and cloned the Epoch repo: run [update_timezone_to_latest_iana_db.sh](https://github.com/RealNoitasinagro/epoch/blob/main/update_timezone_to_latest_iana_db.sh) and build Epoch yourself.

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