# Literoom for Mac

A lightweight, non-destructive RAW editor for macOS 14 and later on Apple silicon and Intel. Review a shoot, rate your picks, adjust light and color, compare versions and apply lens corrections across a selection. The interface follows your Mac’s language, with English as the default and Dutch for Dutch systems.

[Download Literoom for Mac](https://github.com/daanvanhasselt/literoom-releases/releases/latest) · [Release history](https://github.com/daanvanhasselt/literoom-releases/releases) · [Video tutorials](https://daanvanhasselt.github.io/literoom-releases/)

The grid loads visible photos first, then prepares thumbnails for all other photos that match your filters. The bar at the bottom shows progress. Scroll to a different row and it gets priority. If your photos are stored online, this can start downloads before you scroll. Leaving the grid stops preloading.

Smart Selection reuses measurements for unchanged photos. A progress bar shows work in progress, with an estimate when the total is unknown.

Press **I** or click **ⓘ** to see camera settings, capture time, dimensions and file size for the active photo. Leave Photo Info open while browsing in the grid, editor or full screen.

## Copy from a camera card

Click the SD card icon next to the folder button when Literoom detects a card with a **DCIM** folder. You can also choose **File → Copy from SD Card…** (⇧⌘I) at any time. Check the source and choose a destination in Finder, such as a synced Google Drive folder. Choose **All Photos** to include older missing photos or **Newer Photos Only** to use the latest capture date in the destination and its subfolders. Files without capture dates use their modification times.

Literoom needs read access to the card and write access to the destination. It checks files of the same size using SHA-256, skips identical copies even after renaming, and shows each filename, date, time and size before copying. A clock marks the modification time when the capture date is missing. Checking cloud files may download them. Your sync provider handles uploads.

Open a folder to see new copies and changes from Finder, including changes in subfolders. Your filters still apply. Choose **Show in Literoom** after copying to clear filters and select the first copy in the grid.

## Adjust a series

- **Auto Adjust (⇧A)** works without a reference. Select one or more photos and click the wand. Start with Neutral for a natural correction, or browse all ten styles with the arrow keys. Click **Before** to compare with the current edit. When you apply a style, Literoom calculates exposure, contrast, highlights, shadows, temperature, tint, vibrance and saturation for each shot. Crops, curves and masks stay in place.
- **Match Light & Color (A)** uses another photo as a reference. Click the palette and choose a reference from the filmstrip, or copy it with **⌘C** before selecting the target photos. Choose light, color or both. Literoom compares corresponding regions in similar compositions and gives the background less weight when framing changes. If only one photo is visible and no reference is copied, **A** applies a neutral correction.

Press **⌘Z** to undo the batch. When you match the same photo again, Literoom reuses its starting values for the controls you selected. Moving a slider sets a new starting value for that control.

## Editing portraits

Choose **Add Mask → Eyes → All pairs** to adjust every pair on a group portrait. Click an iris to fine-tune its shape. Choose **Eyelids** to fit the mask along the lash line. Under **Effects**, use **Blur Vignette** to soften the edges of your crop while keeping the center sharp. Expand **Vignette** or **Blur Vignette**, choose **Pick center** and click your subject. **Radius** controls the unaffected area and **Falloff** sets the width of the transition.

Double-click a tone curve point to return it to the neutral diagonal. Undo (⌘Z) and Redo (⇧⌘Z) select the photos affected by the edit.

## Installation and updates

1. Download the ZIP from the [latest release](https://github.com/daanvanhasselt/literoom-releases/releases/latest).
2. Quit Literoom, unzip the archive and move Literoom to Applications.
3. Launch Literoom and press **⌘O** to open photos or a folder. Choose **File → Sample Photos** to explore the included examples.

Literoom automatically checks for signed updates. You choose when to install an update. Turn automatic checks on or off under **Literoom → Settings → Updates**. You can also choose **Check for Updates…** in the application menu.

Under **Settings → General**, language and appearance follow macOS by default. You can override either preference independently.

Choose **Help → Video Tutorials** (⌘?) for the overview and ten English lessons, with captions, full transcripts and search. They come with the app and work offline.

Open **Literoom → About Literoom → Changelog** to browse the full version history offline.

## Video tutorials

[Open the player](https://daanvanhasselt.github.io/literoom-releases/) to watch the overview and ten lessons for **Literoom 1.15.0** in 15 minutes and 29 seconds. Press **/** to search all 106 chapters. Click a word in the transcript to hear it or choose **Share** to copy a link to the current moment.

| Tutorial | Duration | Topics | Transcript |
| --- | ---: | --- | --- |
| [Getting started with Literoom](https://daanvanhasselt.github.io/literoom-releases/#overzicht) | 2:11 | Import, selection, editing, export and settings | [Text](docs/overzicht.txt) |
| [Pick your best shots](https://daanvanhasselt.github.io/literoom-releases/#les-01) | 2:16 | [Grid preloading](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=23.84), flags, ratings, Smart Selection, [SD cards](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=69.68) and [Photo Info](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=119.64) | [Text](docs/les-01.txt) |
| [Edit and compare](https://daanvanhasselt.github.io/literoom-releases/#les-02) | 1:40 | Precision controls, before and after, undo and [Auto Adjust](https://daanvanhasselt.github.io/literoom-releases/#les-02?t=68.4) | [Text](docs/les-02.txt) |
| [Copy only the lens correction](https://daanvanhasselt.github.io/literoom-releases/#les-03) | 0:43 | Lens profiles and selective batch edits | [Text](docs/les-03.txt) |
| [Straighten the horizon](https://daanvanhasselt.github.io/literoom-releases/#les-04) | 1:03 | Crop ratios, rotation, horizon, grid and [zoom](https://daanvanhasselt.github.io/literoom-releases/#les-04?t=53.32) | [Text](docs/les-04.txt) |
| [Adjust a single color](https://daanvanhasselt.github.io/literoom-releases/#les-05) | 0:52 | White balance, eyedroppers, Color Mixer and Point Color | [Text](docs/les-05.txt) |
| [Give a landscape more depth](https://daanvanhasselt.github.io/literoom-releases/#les-06) | 1:25 | Tone Curve, waveform, RGB Parade, color grading and [vignette controls](https://daanvanhasselt.github.io/literoom-releases/#les-06?t=66.72) for [Blur Vignette](https://daanvanhasselt.github.io/literoom-releases/#les-06?t=59.32) | [Text](docs/les-06.txt) |
| [Edit just the sky](https://daanvanhasselt.github.io/literoom-releases/#les-07) | 0:56 | Brush, eraser, feathering and [switching masks](https://daanvanhasselt.github.io/literoom-releases/#les-07?t=46.88) | [Text](docs/les-07.txt) |
| [Refine the iris](https://daanvanhasselt.github.io/literoom-releases/#les-08) | 1:24 | Iris masks, [all pairs](https://daanvanhasselt.github.io/literoom-releases/#les-08?t=54.2) and eyelids | [Text](docs/les-08.txt) |
| [Remove spots and reduce noise](https://daanvanhasselt.github.io/literoom-releases/#les-09) | 1:05 | Clone, heal and reduce noise at ISO 3200 | [Text](docs/les-09.txt) |
| [Match and export a series](https://daanvanhasselt.github.io/literoom-releases/#les-10) | 1:54 | Matching light and color to a reference, export, backup, shortcuts, changelog and [copying a support code](https://daanvanhasselt.github.io/literoom-releases/#les-10?t=98.56) | [Text](docs/les-10.txt) |

[Browse the video, captions and text files](docs/). Earlier lesson links still work. Timecodes have changed with the new English narration.

The lessons use the sample travel photos, a [Sony RX100 image from raw.pixls.us](https://raw.pixls.us/), a [NASA night shot at ISO 3200 from rawpy](https://github.com/letmaik/rawpy/blob/main/test/iss030e122639.NEF) and the [NASA portrait from scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.astronaut).

## Quick start

- Open photos or folders with **⌘O**. Subfolders are included. Use **G** for the grid and **E** to edit. Press **⇧F** to browse full screen and **Esc** to return.
- Use **Format** to show one or more file types in a mixed folder. You can combine this with ratings and flags.
- Switch the pinned histogram to a waveform or RGB parade. Hold **⌘** while dragging for fine adjustments, including on curves and color wheels.
- Press **F** to show confirmed Canon EOS focus points in mint green. A dashed yellow box marks an estimated area of sharp detail when camera data is missing.
- Use **P** to pick, **X** to reject, **U** to clear and **0–5** to rate.
- Use **B** for the original, **C** for the split view and **V** for side-by-side comparison.
- Click a slider value and press **↑** or **↓** to adjust it. Hold **⌘** for finer steps or **Shift** for larger steps. Double-click to type a number.
- Select multiple photos and press **E** to adjust the same slider on all of them. Use **⌘Z** to undo the batch.
- Copy settings with **⌘C**. Select the destination photos and press **⌘V** to choose individual adjustments. Use **⇧⌘S** to sync within a selection.
- Press **⇧⌘E** to export or **⌥⌘K** to edit shortcuts.

## Privacy

Your originals stay on disk. Literoom keeps ratings, adjustments and file paths in your local Application Support folder. It needs access to the photos, camera cards and destination folders you select. Local diagnostics use Apple’s unified log for version numbers and technical events without recording filenames, paths or photo content. Update checks contact GitHub. RAW decoding and automatic lens correction depend on macOS and the camera file.

On first launch after installation or upgrade, both diagnostics and session replay are preselected. Sharing starts only after you save your choices. Choose **Don’t share** to disable both. Literoom remembers your choices. In **Settings → Diagnostics**, you can turn off **Share session replay** separately. Replay shares the layout of supported windows, open panels, control labels, the selected thumbnail’s position, pointer movements and clicks. Your photos, filenames and edits stay private. Turn it off at any time. Replays are kept for up to 30 days.

If you share diagnostics, Coulisse receives crash stacks, app and macOS versions, a random session ID, technical events, workspace and feature usage, cache hits, CPU core range, photo opening and preview timings, and resource measurements. Automatic reports exclude photos, filenames, paths and adjustment values. You can send text feedback, review a report before sending or approve a temporary live support session. Choose diagnostics only or share the controls, pointer and clicks too. No photos or filenames are shown. Stop sharing in the editor or Settings. Use **Copy code** or **⌘C** to copy a support or report code. Turning sharing off clears unsent diagnostics.

## Nederlands

[Download Literoom voor Mac](https://github.com/daanvanhasselt/literoom-releases/releases/latest). Sluit Literoom, pak het zipbestand uit en sleep de app naar Programma’s.

Zodra Literoom een kaart met een map **DCIM** herkent, verschijnt naast de mapknop een SD-kaartknop. Met die knop of via **Archief → Kopieer van SD-kaart…** (⇧⌘I) kopieer je foto’s naar een lokale of gesynchroniseerde map. **Alle foto’s** zoekt ook oudere ontbrekende opnames. **Alleen nieuwere foto’s** vergelijkt de opnamedatum met de nieuwste foto in je doelmap en de onderliggende mappen. Identieke bestanden worden in beide gevallen overgeslagen. [Bekijk de uitleg in les 1](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=69.68).

Open een map om nieuwe foto’s en wijzigingen in Finder te volgen, ook in submappen. Je filters blijven actief. Met [Toon in Literoom](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=104.88) wis je na het kopiëren de filters en ga je naar de eerste kopie in het raster.

Via **Literoom → Over Literoom → Wijzigingen** kun je offline door alle versies bladeren. [Bekijk de uitleg in les 10](https://daanvanhasselt.github.io/literoom-releases/#les-10?t=67.44).

Literoom is een RAW-editor voor macOS 14 en hoger. Via **Instellingen → Algemeen** kies je de taal en de weergave. Standaard volgt Literoom de taal van je Mac en gebruikt het Engels als terugvaloptie. Met **⌘O** open je een map, met **G** bekijk je het raster en met **E** bewerk je de foto. Druk op **⇧F** om schermvullend te bladeren en op **Esc** om terug te keren. Met **Formaat** combineer je meerdere bestandstypen met vlaggen en sterren. Koppel RAW en JPEG met dezelfde basisnaam in dezelfde map om alleen de RAW te zien. Druk op **F** voor de scherpstelpunten. Een geel kader geeft een geschatte scherptezone aan.

Druk op **⇧A** voor [Automatisch corrigeren](https://daanvanhasselt.github.io/literoom-releases/#les-02?t=68.4). Kies met de pijltjestoetsen een van de tien stijlen en klik op **Voor** om te vergelijken. Literoom berekent de correctie per foto en behoudt je uitsnede en maskers. Met **⌘Z** maak je de hele reeks ongedaan.

Druk op **A** voor **Licht en kleur afstemmen**. Kies een referentie in de filmstrip of kopieer de referentie met **⌘C** voordat je de doelfoto’s selecteert. Literoom houdt rekening met verschillen in kadrering en achtergrond. Bij één zichtbare foto zonder gekopieerde referentie geeft **A** een neutrale automatische correctie.

In grote mappen verschijnen de zichtbare miniaturen eerst. Slimme selectie hergebruikt de metingen van ongewijzigde foto’s. Waar nodig schat Literoom de voortgang. Met **⌘Z** en **⇧⌘Z** keer je terug naar de foto’s van de bewerking. Dubbelklik op een punt in de tooncurve om het terug te zetten op de neutrale diagonaal. Bij irismaskers kun je via **Oogleden** de randen langs de wimpers leggen.

Vergelijk met **B**, **C** of **V**. Schakel bovenaan de inspector tussen histogram, golfvorm en RGB-parade. Houd **⌘** ingedrukt tijdens het slepen om de tooncurve of kleurwielen nauwkeuriger in te stellen. Met **⌘C** kopieer je instellingen en met **⌘V** kies je wat je wilt toepassen. Gebruik **⇧⌘S** om binnen je selectie te synchroniseren, **⇧⌘E** om te exporteren en **⌥⌘K** om sneltoetsen aan te passen. Je originelen blijven intact. Automatische updatecontroles beheer je via **Literoom → Instellingen → Updates**.

Bij de eerste start na installatie of update staan diagnostiek en sessieweergave beide aangevinkt. Literoom begint pas met delen nadat je de keuzes opslaat. Kies **Niet delen** om beide uit te zetten. Literoom onthoudt je keuzes. Via **Instellingen → Diagnostiek** kun je **Deel sessieweergave** apart uitschakelen. Bij sessieweergave deel je de indeling van ondersteunde vensters, open panelen, namen van knoppen en schuifregelaars, de positie van de geselecteerde miniatuur, muisbewegingen en klikken. Je foto’s, bestandsnamen en bewerkingswaarden blijven privé. Je kunt het delen op elk moment stoppen. Opnames worden maximaal 30 dagen bewaard.

Als je diagnostiek deelt, ontvangt Coulisse crashgegevens, versiegegevens, een willekeurige sessiecode, technische gebeurtenissen, scherm- en functiegebruik, cachegebruik, CPU-klasse, laadtijden van foto’s en voorvertoningen en metingen van systeemgebruik. Foto’s, bestandsnamen, paden en ingestelde waarden blijven buiten de automatische rapportage. Je kunt zelf feedback schrijven, een rapport controleren vóór verzending of tijdelijke live ondersteuning toestaan. Kies voor alleen diagnostiek of deel ook de bediening, muis en klikken. Foto’s en bestandsnamen blijven afgeschermd. Stop het delen in de editor of via Instellingen. Kopieer de support- of rapportcode met **Kopieer code** of **⌘C**. Uitschakelen wist onverstuurde meldingen. [Bekijk de uitleg over diagnostiek en ondersteuning](https://daanvanhasselt.github.io/literoom-releases/#les-10?t=73.2).
