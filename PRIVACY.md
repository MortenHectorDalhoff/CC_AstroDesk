# CC AstroDesk privacy notice

**Draft for review before public release.** This notice covers the Windows application and support enquiries. Down to Earth Media (Denmark, CVR 40989498) publishes CC AstroDesk. Contact [CC Astro Tools](https://ccastrotools.com/support).

## On your computer

AstroDesk stores its library and settings under `%LOCALAPPDATA%\CC Astro Tools\AstroDesk`. These can include project names, equipment, target and site coordinates, site images, file paths, FITS metadata, review decisions and analysis results. The app also caches previews, map and weather data. Protect access to your Windows account and backups.

Frame analysis runs locally. If you choose a network folder, Windows accesses the selected files over your network. An optional DarkSkySites key is protected locally using Windows data protection for the current user.

## Online features

Online requests expose your IP address and technical request information to the service provider. A map tile or a forecast request can reveal an observing location, including your home. Some requests run automatically when a view loads or refreshes.

| Feature | Recipient and information sent |
| --- | --- |
| Weather | MET Norway receives coordinates rounded to four decimal places for forecasts, including site cards. |
| Interactive map | OpenFreeMap receives requests for the viewed map area. jsDelivr supplies MapLibre assets. The embedded browser uses Microsoft WebView2. |
| Site card maps | OpenStreetMap tile servers receive tile requests for the site area. |
| Elevation | Open Topo Data receives coordinates to six decimal places. |
| Light pollution | DarkSkySites receives coordinates and your API key for online lookups. Testing the key also contacts the service. Offline estimates use the bundled atlas. |
| Target lookup | CDS Sesame receives the online search text. The local OpenNGC catalogue can be searched offline. |
| Update checks | GitHub receives requests for the latest public release at startup when enabled, or when you check manually. Version comparison happens locally. |

Choosing offline light pollution affects only light-pollution estimates. Other online features can still contact their providers. External sites and services apply their own privacy policies.

## Logs, exports and support

Local logs rotate daily or at 10 MB. On startup the app removes logs older than 14 days. Use **Settings → Diagnostics** to clear logs or export a diagnostics ZIP. Exporting saves a local file. You decide whether to share it.

Library backups can contain precise coordinates and private file paths. They exclude original FITS files and credentials. Protect and delete exported copies separately. Uninstalling does not remove copies you saved elsewhere.

Public GitHub issues are visible to anyone. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). For private enquiries, share only information needed to resolve the problem. Contact [CC Astro Tools](https://ccastrotools.com/support) about access, correction or deletion of correspondence.

**Before publication** — Confirm the publisher's support-data retention periods, legal bases, recipients, international transfers, applicable rights and complaint procedure. Review website processing separately.
