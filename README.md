# memtly for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for memtly 1.0.7.7-2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Memtly/Memtly.Community
Help / documentation: https://docs.memtly.com/docs/Setup/docker
Source repository: https://github.com/fe2131-art/tos-memtly
Publisher: fe2131-art

## Package contents

The submitted package (`memtly-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `memtly-fe2131art.lang`, `memtly-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-memtly#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-memtly (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package calls three vendor endpoints, and no other third-party API. (1) error-reports.memtly.com:443, upstream error reporting, disabled in this package (LOGGING_GRAYLOG_ENABLED=false); the upstream default sends Error-level logs there. (2) https://sponsors.memtly.com/api/all, fetched with a GET only when you open the sponsors page; it sends no personal data and returns the public sponsor list. (3) FFmpeg download: on first video use the app downloads an official FFmpeg build from the internet into the app data folder and keeps it there across restarts; the download sends no personal data. No telemetry and no update checks (none was found in the reviewed startup and configuration sources). Email, ntfy, Gotify and Umami analytics are off by default and connect nowhere unless you configure them. Your photos, videos, galleries and settings stay in the app data folder on this NAS (SQLite database); nothing else leaves the NAS. The admin password is generated randomly on first start and stored in the app data folder; there is no default password, and open registration is disabled. Keep port 19291 on a trusted LAN only. This package is not affiliated with or endorsed by the Memtly project.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package calls three vendor endpoints, and no other third-party API. (1) error-reports.memtly.com:443, upstream error reporting, disabled in this package (LOGGING_GRAYLOG_ENABLED=false); the upstream default sends Error-level logs there. (2) https://sponsors.memtly.com/api/all, fetched with a GET only when you open the sponsors page; it sends no personal data and returns the public sponsor list. (3) FFmpeg download: on first video use the app downloads an official FFmpeg build from the internet into the app data folder and keeps it there across restarts; the download sends no personal data. No telemetry and no update checks (none was found in the reviewed startup and configuration sources). Email, ntfy, Gotify and Umami analytics are off by default and connect nowhere unless you configure them. Your photos, videos, galleries and settings stay in the app data folder on this NAS (SQLite database); nothing else leaves the NAS. The admin password is generated randomly on first start and stored in the app data folder; there is no default password, and open registration is disabled. Keep port 19291 on a trusted LAN only. This package is not affiliated with or endorsed by the Memtly project.
