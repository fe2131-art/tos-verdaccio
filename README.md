# verdaccio for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for verdaccio 6.11.4-1,
packaged unmodified from the official upstream Docker image.
Official site: https://verdaccio.org/
Help / documentation: https://verdaccio.org/
Source repository: https://github.com/fe2131-art/tos-verdaccio
Publisher: fe2131-art

## Package contents

The submitted package (`verdaccio-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `verdaccio-fe2131art.lang`, `verdaccio-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-verdaccio#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-verdaccio (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package is an npm proxy registry. By default, requests for uncached packages are forwarded to the configured uplink (default https://registry.npmjs.org/) and the results are cached; the client IP is sent via X-Forwarded-For. `npm audit` requests are also forwarded there by default, sending dependency names and versions. Remove the `proxy` entries and set `middlewares.audit.enabled: false` to stop external calls. No telemetry or update checks are sent. The web UI loads avatars from Gravatar (gravatar.com) in the visitor's browser unless disabled.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package is an npm proxy registry. By default, requests for uncached packages are forwarded to the configured uplink (default https://registry.npmjs.org/) and the results are cached; the client IP is sent via X-Forwarded-For. `npm audit` requests are also forwarded there by default, sending dependency names and versions. Remove the `proxy` entries and set `middlewares.audit.enabled: false` to stop external calls. No telemetry or update checks are sent. The web UI loads avatars from Gravatar (gravatar.com) in the visitor's browser unless disabled.
