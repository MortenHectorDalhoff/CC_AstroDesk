# Getting help with CC AstroDesk

Check the [release notes](https://github.com/MortenHectorDalhoff/CC_AstroDesk/releases) for known issues and [search existing reports](https://github.com/MortenHectorDalhoff/CC_AstroDesk/issues) before opening a new one.

## Common problems

- **No frames after scanning** — Check the project's capture folder. Open a FITS file there in Windows Explorer using the same account. For a network share, verify that Windows can reach the share and read its files.
- **Missing forecast** — Check the active site, the selected night, your internet connection and the weather settings. Dates outside the forecast window may have no data.
- **Unexpected file moves** — Pause further organization, preserve the files and record what happened. Avoid retrying moves until you know which copies exist.
- **An error or crash** — Note the action immediately before the error and the version shown in **Settings → About**.

## Report a problem

[Open a bug report](https://github.com/MortenHectorDalhoff/CC_AstroDesk/issues/new?template=bug-report.yml) with the smallest set of steps that reproduces the problem. For an improvement, [request a feature](https://github.com/MortenHectorDalhoff/CC_AstroDesk/issues/new?template=feature-request.yml).

**GitHub issues are public.** Remove API keys, names, private paths, precise site coordinates and identifying image metadata. Never attach a library backup. Follow the [security policy](SECURITY.md) for sensitive reports.

## Collect diagnostics

1. Open **Settings → Diagnostics** and select **Export diagnostics**.
2. Save the ZIP locally and inspect its contents before sharing anything.
3. Share only relevant, redacted details. For private material, arrange a transfer with support first.

The diagnostics ZIP contains system information and recent events. A library ZIP contains your projects, sites and file paths. Neither replaces a backup of your original FITS files.

## Private enquiries

Contact [CC Astro Tools](https://ccastrotools.com/support).
