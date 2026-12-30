# CC AstroDesk privacy notice

**Windows x64 · 0.1.5 public beta · 30 December 2026**

CC AstroDesk stores your library on your computer and analyses FITS images locally. **Your observing location can still be disclosed by online features**, including weather forecasts and map previews. If you observe from home, read the location controls below before adding a site.

Down to Earth Media (Denmark, CVR 40989498) publishes CC AstroDesk and is the controller for personal information it handles in connection with this application and support. Contact [CC Astro Tools support](https://ccastrotools.com/support) or email [contact@down-to-earth-media.com](mailto:contact@down-to-earth-media.com) for private support and privacy requests. This notice covers the Windows application and its support channels. A visit to a website is separate from running the application.

## Your local library

AstroDesk keeps its database, settings, logs and caches under `%LOCALAPPDATA%\CC Astro Tools\AstroDesk` in your Windows profile. These can contain project and target names, equipment, celestial coordinates, observing locations, site photos, file paths, FITS metadata, review decisions, analysis results, image previews, maps and forecasts.

- Scanning and frame analysis read the files you select. AstroDesk does not automatically upload your FITS images, library or diagnostic logs to the publisher.
- If you select a network share or synced folder, Windows and your storage provider handle those files. Exports to those locations may be accessible to others.
- A personal DarkSkySites key is protected using Windows data protection for the current Windows user. It is stored separately from your library. Keep your Windows account and backups secure.
- **Settings → Storage & cache** provides storage and cleanup controls. Removing a project from the library leaves original images on disk. Uninstalling offers a choice to keep or remove local application data. Separately saved files, exports and backups need to be deleted separately.

## Online features and location controls

Requests go directly from your PC to the relevant service. Providers can receive your IP address, request time, browser or application information and the data described below. A map tile can reveal your approximate location even without a latitude and longitude in the request.

| Feature | What is sent and when | Your controls |
| --- | --- | --- |
| Weather | MET Norway receives latitude and longitude rounded to four decimal places for forecasts. Loading or refreshing the dashboard can request forecasts for each displayed site, including inactive sites. | Disable forecasts in **Settings → Weather**. |
| Interactive map | Microsoft WebView2 loads MapLibre scripts and styles from jsDelivr. OpenFreeMap receives map requests for the area you view as the map loads, moves or zooms. | Enter coordinates manually without using the map. Opening the map can initiate requests. |
| Site cards | OpenStreetMap tile servers receive requests for the area around a site when a map preview is needed. Tiles are cached locally. | A saved site photo replaces the map preview. |
| Elevation | Open Topo Data receives coordinates to six decimal places when site lookups are enabled. Editing a position can start a lookup before you save. | In **Manage Sites**, clear **Send coordinates…** before entering or moving the location. This does not disable weather or map requests. |
| Light pollution | Offline estimates use the built-in atlas. When configured, DarkSkySites receives your API key and coordinates to six decimal places for online lookups or a manual refresh. The key test uses a fixed coordinate in Copenhagen. | Select offline data in **Settings → Weather**. Other online features remain independent. |
| Target search | **Search online** sends the text you entered to CDS Sesame in Strasbourg. | Use the built-in OpenNGC search or enter coordinates manually. |
| Updates | GitHub receives the request for the latest public release at startup if enabled, or when you check manually. The app compares versions locally. | Clear **Settings → General → Check for updates on startup**. |
| Installation | If you choose to install the WebView2 Runtime, the Microsoft bootstrapper contacts Microsoft to download it. | The interactive map needs the runtime. Other project features can be used without opening the map. |

Provider information includes [MET Norway](https://api.met.no/doc/TermsOfService), [OpenStreetMap](https://osmfoundation.org/wiki/Privacy_Policy), [Microsoft](https://privacy.microsoft.com/privacystatement) and [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). See [third-party notices](THIRD-PARTY-NOTICES.md) for additional service links. External providers have their own processing and retention practices, which can include processing outside the European Economic Area (EEA).

## Optional local connection to N.I.N.A.

When you use the project controls, AstroDesk contacts the Advanced API plugin on this PC at `127.0.0.1:1888` over local HTTP. Framing sends the target's celestial coordinates and, if available, its planned rotation. The sequence action checks sequence state and, after confirmation, sends the project name, target coordinates, rotation and target index. These are sky coordinates, distinct from your observing site's location. Use this feature only with a trusted local plugin.

## Backups and diagnostic information

**Export library ZIP** copies the project database, including locations, site photos, file paths and settings. It excludes original FITS files and the separately stored API key. Keep it private and back up your original images separately.

**Settings → Diagnostics → Export diagnostics** creates a local ZIP containing recent logs and system information. This can include Windows and application versions, CPU and GPU information, memory, timestamps, activity counts, error codes and method names. Local logs rotate daily or at 10 MB. On startup, AstroDesk removes log files older than 14 days. You can also clear logs from Diagnostics. Exported ZIP files remain until you remove them.

Exporting does not send anything to support. Review the files first and share only relevant information. Remove identifying details, coordinates, keys and private paths from attachments and screenshots.

## Support and privacy requests

- **Private email.** We receive your email address, name if supplied, messages and attachments you choose to send. We use them to reply, investigate faults and resolve the case. Providing these details is voluntary. Without a reply address or enough context, we may be unable to help. We rely on our legitimate interests in providing support and maintaining reliable, secure software (GDPR Article 6(1)(f)). We process requests to exercise statutory rights as needed to meet our legal obligations (Article 6(1)(c)).
- **Access and retention.** The publisher handles your case using email services provided by Google. We delete private support correspondence and diagnostic files from our support records when the case closes. This does not delete copies you keep or posts you make publicly.
- **International transfers.** Email processing may take place outside the EEA. Google describes its applicable safeguards, including the EU–US Data Privacy Framework and standard contractual clauses, in its [international transfer information](https://policies.google.com/privacy/frameworks?hl=en). Contact us for details of the safeguards applicable to your case.
- **Public GitHub issues.** Your username, report and attachments may be visible to anyone and remain public after an issue closes. Closing a support case does not remove a GitHub post. Use email for sensitive material and follow the [security reporting instructions](SECURITY.md) for vulnerabilities. Never post a library backup.

## Your rights

Where applicable, you may request access, correction, erasure, restriction or portability of your personal data. You may object to processing based on legitimate interests. Contact us using the details above and identify the correspondence concerned. You can manage the local library directly on your PC.

You may also [complain to the Danish Data Protection Agency (Datatilsynet)](https://www.datatilsynet.dk/english/file-a-complaint) or contact the supervisory authority where you live or work in the EU or where you believe an infringement occurred.
