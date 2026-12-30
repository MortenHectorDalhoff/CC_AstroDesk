# CC AstroDesk changelog

## 0.1.5 - Public beta

### First public beta

CC AstroDesk is a free Windows application for planning astrophotography sessions, reviewing FITS images and tracking integration time across nights. You can start with a target and an observing site, add exposures as you capture them, then export the frames you want to stack.

### Projects and integration goals

- Create a project before you have a capture folder. Add a folder later or build the project from files stored in several locations.
- Find a target by common name or catalogue number using the built-in OpenNGC catalogue. Search online with CDS Sesame or enter J2000 right ascension and declination manually.
- Leave both coordinates blank to fill them once from the most common valid pair in your first light frames. Blank rotation is filled independently. Later scans preserve all three values. Choose Get coordinates and rotation from files in project settings to review new values before saving.
- Record your camera, telescope and target rotation. When available, AstroDesk reads equipment and pointing information from FITS headers and uses the mechanical rotator angle if planned rotation is missing.
- See a representative light frame on each project card. AstroDesk favours accepted exposures and looks for luminance and hydrogen-alpha filters before other filters.
- Set exposure-time goals for each filter. Track accepted integration time per filter and across the project as you review frames over multiple nights.
- Collapse the goals panel to keep overall progress in view. Remove unused goals after correcting filter names.

### Observing sites and sky brightness

- Save multiple observing sites and switch between them without duplicating projects. The dashboard updates visibility estimates for the selected site.
- Pick a position on a street map, drag the pin or enter coordinates manually. Look up elevation online and determine the local time zone offline.
- Use a cached map or your own photo on each site card. See local time, elevation, weather and sky brightness at a glance. Collapse the cards to a compact site selector.
- Estimate zenith sky brightness offline using the bundled atlas, covering 65° south to 75° north. See the estimated SQM range and a separate, approximate Bortle class. You can also enter a Bortle class yourself.
- For online readings, add and test a personal DarkSkySites API key in Weather settings. Refresh readings for a site when the provider is enabled.

### Weather and observing windows

- Browse observing nights in the site's local time. Before sunrise, the dashboard keeps the current observing night in view.
- Check sunset, sunrise, astronomical darkness and Moon illumination alongside the overnight forecast from MET Norway.
- Compare hourly cloud cover, temperature and wind. Expand the forecast for cloud layers, humidity, dew point and gusts, or collapse Weather to one line of current conditions.
- Set a minimum target altitude and usable imaging time for each project. Choose civil, nautical or astronomical twilight and set limits for Moon separation and illumination.
- Compare target and Moon altitude on an interactive chart. Step between nights, jump to a calendar date or return to tonight.
- Hover over the chart to see altitude, Moon separation and which observing limits apply at that time. Compare the available imaging window with the weather forecast.

### Send a target to N.I.N.A.

- Use the N.I.N.A controls in the project information panel to send coordinates and planned rotation to the Framing Assistant. Open the assistant once in N.I.N.A. before using it.
- Preview the project name, coordinates and rotation before replacing the first Deep Sky Object Container's target in a stopped Advanced Sequence. Add a container in N.I.N.A. first if the sequence is empty.
- Both actions use the Advanced API plugin on the same PC at port 1888. Neither starts a sequence or moves the telescope.

### Bringing in FITS files

- Scan a capture folder on a local disk, mapped drive or network share. Import individual files in place from other folders, including UNC paths.
- Import lights, darks, bias frames, flats and dark flats from their respective tabs. Reuse calibration files across projects with independent review decisions.
- Browse all filters together or focus on one filter. Sort and resize columns, select ranges with Shift or select individual frames with Ctrl.
- Correct the frame type or filter for a selection. Choose an existing filter or create a new one to reconcile labels such as B and Blue.
- Open a file in Explorer, copy selected paths or remove entries from a project without deleting the source files.
- When changing a capture folder, choose whether to retain existing links and decisions or clear the frame list. Both choices leave the original files in place.

### Frame analysis and quality graph

- Measure star count, star width (FWHM) and eccentricity to compare sharpness and star shape across light frames.
- Analyse several exposures in parallel. Choose automatic or manual concurrency and select a compatible OpenCL device for GPU acceleration. CPU processing is available without a compatible GPU.
- Reuse cached measurements on later runs. Follow completed, cached and failed counts during analysis and set a minimum star count for reliable shape measurements.
- Explore measurements in the quality graph and open a frame directly from a plotted point to check the image behind an unusual reading.
- Drag a threshold or type a value, select above or below and optionally include equal values. Preview matching frames before applying a decision.
- Hold Ctrl and drag a box to select points manually. This pauses threshold selection until you clear the box selection.

### Image review and optical diagnostics

- Review monochrome, RGB and Bayer-pattern FITS images with automatic stretching and colour previews for supported colour data.
- Start at a selected frame and move through the filtered list. Press Enter to accept, Backspace to reject or Tab to skip. Each action advances to the next frame. In the viewer, Shift+Tab goes back.
- Scroll to zoom around the pointer and drag to pan in Normal view. Fit the image to return to the full frame.
- Compare the centre, edges and corners of a light frame at full resolution in a 3×3 grid. All nine crops use the same stretch.
- Use Sensor Tilt to compare median star widths across nine regions. Inspect differences in focus across the field before adjusting equipment.
- Use Aberration to compare enlarged star shapes and FWHM Map to see how star widths vary across the sensor. Toggle contours to make patterns easier to spot.
- Keep reviewing cached previews when a drive is disconnected. New analysis and full-resolution crops require access to the original files.

### Organising and exporting frames

- Organize Subframes moves eligible files within a local capture folder into Accepted and Rejected folders. Network files and external links stay in place.
- Review pending moves before confirming them. New frames and changed decisions queue additional moves while organisation is enabled.
- Turn organisation off to restore recorded moves to their original paths. AstroDesk removes empty decision folders and keeps folders that still contain files.
- Export Frames copies accepted exposures from the capture folder and external links into a new project folder. Preview the folder tree before copying.
- Group copies by frame type. Filter folders appear only where multiple filters are present. Optional exposure folders separate different exposure lengths.
- Add missing frames to an existing export or create a separate copy. AstroDesk checks file contents and gives different files with matching names distinct filenames.

### Settings, backups and support

- Set observation defaults for new projects. Adjust forecast detail, cloud colours, image stretch, preview resolution, preloading and review controls.
- Check local storage use and set preview cleanup limits. Clear analysis results without losing review decisions, or reset decisions separately.
- Export projects, sites, settings, file links, review decisions and analysis to a library ZIP. Import the ZIP to restore the library. Back up original FITS files separately and re-enter personal API keys after moving to another PC.
- Export diagnostic information for support and review it locally before sharing. Local logs rotate automatically.
- Choose an installation folder during setup. When uninstalling, choose whether to keep local application data. Original exposures and separate backup archives are preserved.
- Check for stable releases automatically at startup or manually in Settings. Read release notes in the update prompt, open the GitHub release, postpone the reminder or skip that version.
- See What's New on the first launch after an upgrade. Revisit the included release notes offline under Settings → About → Version history.
