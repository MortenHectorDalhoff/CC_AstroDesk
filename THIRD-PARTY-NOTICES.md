# CC AstroDesk third-party notices

**Windows x64 · 0.1.5 public beta**

Down to Earth Media distributes CC AstroDesk under the [AstroDesk licence](LICENSE.md). The licences below govern the respective third-party components. The [companion licence file](THIRD-PARTY-LICENSES.txt) reproduces the software copyright notices, licence texts and upstream notices for this version. Keep it with the installer.

## Included software

| Component | Version | Licence and credit |
| --- | --- | --- |
| [.NET runtime](https://github.com/dotnet/runtime) and [Windows Desktop](https://github.com/dotnet/windowsdesktop), including WPF and Windows Forms | 10.0.16 | MIT, .NET Foundation and contributors. Additional notices in the companion file. |
| [Astronomy Engine](https://github.com/cosinekitty/astronomy) | 2.1.19 | MIT, Don Cross |
| [GeoTimeZone](https://github.com/mattjohnsonpint/GeoTimeZone) | 7.0.0 | MIT, Matt Johnson-Pint and Simon Bartlett. Boundary data has separate terms below. |
| [Microsoft.Data.Sqlite and Microsoft.Data.Sqlite.Core](https://github.com/dotnet/efcore) | 10.0.16 | MIT, .NET Foundation and contributors |
| [SQLitePCLRaw](https://github.com/ericsink/SQLitePCL.raw) core, bundle_e_sqlite3, provider.e_sqlite3 and lib.e_sqlite3 packages | 2.1.14 | Apache License 2.0, Copyright 2014–2024 SourceGear, LLC |
| [SQLite](https://sqlite.org/copyright.html) database engine | Included in the native package above | Public domain |
| [Microsoft Edge WebView2 SDK](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4402.50) assemblies and loader | 1.0.4402.50 | Microsoft Corporation, BSD three-clause terms and accompanying notices |

The installer is built with [Inno Setup](https://jrsoftware.org/isinfo.php) by Jordan Russell and Martijn Laan. Setup includes Microsoft's [Evergreen WebView2 Bootstrapper](https://developer.microsoft.com/microsoft-edge/webview2/). If selected, it downloads and installs the WebView2 Runtime under Microsoft's terms. The SDK and the separately installed runtime have different terms.

## Data used offline

- **Target search.** [OpenNGC](https://github.com/mattiaverga/OpenNGC), Mattia Verga and contributors, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). AstroDesk embeds the NGC and addendum tables, normalises identifiers for search and displays selected fields. Adaptations of the catalogue data are available under the same licence.
- **Time zones.** GeoTimeZone uses data from Evan Siroky's [Time Zone Boundary Builder](https://github.com/evansiroky/timezone-boundary-builder), derived from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The boundary data is licensed under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **Sky brightness.** The bundled 2025 offline lookup dataset provides estimated zenith brightness bands. AstroDesk derives a separate approximate Bortle class. These estimates are independent of online DarkSkySites readings.

## Online data and optional integrations

- **Weather.** Forecast data from [MET Norway](https://api.met.no/doc/TermsOfService) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). AstroDesk selects overnight hours, displays local times and derives observing-condition indicators.
- **Street maps.** [OpenFreeMap](https://openfreemap.org/) and [OpenMapTiles](https://openmaptiles.org/), using data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Site previews use OpenStreetMap tiles. The interactive map loads [MapLibre GL JS 5.15.0](https://github.com/maplibre/maplibre-gl-js/tree/v5.15.0) via [jsDelivr](https://www.jsdelivr.com/).
- **Elevation.** [Open Topo Data](https://www.opentopodata.org/) supplies [SRTM](https://www.opentopodata.org/datasets/srtm/) and [ASTER GDEM](https://www.opentopodata.org/datasets/aster30m/) elevation estimates. ASTER GDEM is a product of METI and NASA.
- **Online sky brightness.** Light Pollution Data by [DarkSkySites.com](https://www.darkskysites.com/).
- **Online object lookup.** [CDS Sesame](https://cds.unistra.fr/), Centre de Données astronomiques de Strasbourg, France.
- **Local imaging software.** The optional connection to [N.I.N.A.](https://nighttime-imaging.eu/) uses the [Advanced API plugin](https://github.com/christian-photo/ninaAPI). Both are installed separately.
- **Releases.** GitHub hosts public releases and supplies version information and release notes.

Read the [privacy notice](PRIVACY.md) for what each feature sends and how to manage it. Third-party names identify their respective products and services. No endorsement is implied.
