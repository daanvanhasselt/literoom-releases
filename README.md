# Literoom for Mac

A lightweight, non-destructive RAW editor for macOS 14 and later on Apple silicon and Intel. Review a shoot, rate your picks, adjust light and color, compare versions and apply lens corrections across a selection. The interface follows your Mac’s language, with English as the default and Dutch for Dutch systems.

[Download Literoom for Mac](https://github.com/daanvanhasselt/literoom-releases/releases/latest) · [Release history](https://github.com/daanvanhasselt/literoom-releases/releases) · [Nederlandse videolessen](https://daanvanhasselt.github.io/literoom-releases/)

Press **I** or click **ⓘ** to see camera settings, capture time, dimensions and file size for the active photo. Leave Photo Info open while browsing in the grid, editor or full screen.

## Copy from a camera card

Choose **File → Copy from SD Card…** (⇧⌘I). Select your card and a destination in Finder, such as a synced Google Drive folder. Choose **All Photos** to include older missing photos or **Newer Photos Only** to use the latest capture date in the destination and its subfolders. Files without capture dates use their modification times.

Literoom needs read access to the card and write access to the destination. It checks files of the same size using SHA-256, skips identical copies even after renaming, and shows each filename, date, time and size before copying. A clock marks the modification time when the capture date is missing. Checking cloud files may download them. Your sync provider handles uploads.

Open a folder to see new copies and changes from Finder, including changes in subfolders. Your filters still apply. Choose **Show in Literoom** after copying to clear filters and select the first copy in the grid.

## Editing portraits

Choose **Add Mask → Eyes → All pairs** to adjust every pair on a group portrait. Click an iris to fine-tune its shape. Under **Effects**, use **Blur Vignette** to soften the edges of your crop while keeping the center sharp.

## Installation and updates

1. Download the ZIP from the [latest release](https://github.com/daanvanhasselt/literoom-releases/releases/latest).
2. Quit Literoom, unzip the archive and move Literoom to Applications.
3. Launch Literoom and press **⌘O** to open photos or a folder. You can also try the sample photos.

Literoom automatically checks for signed updates. You choose when to install an update. Turn automatic checks on or off under **Literoom → Settings → Updates**. You can also choose **Check for Updates…** in the application menu.

Under **Settings → General**, language and appearance follow macOS by default. You can override either preference independently.

Choose **Help → Video Tutorials** (⌘?) for the overview and ten Dutch lessons, with captions, full transcripts and search. They come with the app and work offline.

Open **Literoom → About Literoom → Changelog** to browse the full version history offline.

## Videolessen in het Nederlands

Kies **Help → Videolessen** (⌘?) in de app voor de lessen bij jouw versie. Ook zoeken, de ondertitels en het interactieve transcript werken zonder internet.

[Open de interactieve speler](https://daanvanhasselt.github.io/literoom-releases/). Bekijk het overzicht en de tien lessen voor **Literoom 1.8.1** in 13 minuten en 39 seconden. Doorzoek alle 93 hoofdstukken met **/** of klik in het transcript om direct naar een woord te springen. Met **Delen** kopieer je een link naar het huidige moment.

| Les | Duur | Onderwerpen | Transcript |
| --- | ---: | --- | --- |
| [Aan de slag met Literoom](https://daanvanhasselt.github.io/literoom-releases/#overzicht) | 1:46 | SD-kaart, mappen volgen, selectie, export, instellingen, versiegeschiedenis en diagnostiek | [Tekst](docs/overzicht.txt) |
| [Kies je beste foto’s](https://daanvanhasselt.github.io/literoom-releases/#les-01) | 2:03 | [Foto-informatie](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=112), RAW + JPEG koppelen, slimme selectie, scherpstelpunten en kopiëren vanaf een SD-kaart | [Tekst](docs/les-01.txt) |
| [Bewerk en vergelijk](https://daanvanhasselt.github.io/literoom-releases/#les-02) | 0:53 | Precisie, waarden invoeren, correcties tijdelijk uitschakelen en vergelijken | [Tekst](docs/les-02.txt) |
| [Pas alleen lenscorrectie toe](https://daanvanhasselt.github.io/literoom-releases/#les-03) | 0:47 | Lensprofielen, instellingen kopiëren en selectief toepassen | [Tekst](docs/les-03.txt) |
| [Zet de horizon recht](https://daanvanhasselt.github.io/literoom-releases/#les-04) | 1:08 | Gradenboog, raster, horizonlijn en [zoomen tijdens het rechtzetten](https://daanvanhasselt.github.io/literoom-releases/#les-04?t=56.68) | [Tekst](docs/les-04.txt) |
| [Stuur één kleur bij](https://daanvanhasselt.github.io/literoom-releases/#les-05) | 0:55 | Witbalans meten, pipetten, kleurenmixer en puntkleuren | [Tekst](docs/les-05.txt) |
| [Geef het landschap meer diepte](https://daanvanhasselt.github.io/literoom-releases/#les-06) | 1:17 | Tooncurve, golfvorm, RGB-parade, kleurgradatie en [vervaagvignet](https://daanvanhasselt.github.io/literoom-releases/#les-06?t=66.6) | [Tekst](docs/les-06.txt) |
| [Bewerk alleen de lucht](https://daanvanhasselt.github.io/literoom-releases/#les-07) | 0:54 | Schilderen, gummen, zachte randen en [wisselen van masker](https://daanvanhasselt.github.io/literoom-releases/#les-07?t=46.28) | [Tekst](docs/les-07.txt) |
| [Verfijn de iris](https://daanvanhasselt.github.io/literoom-releases/#les-08) | 1:13 | Irismaskers, [alle oogparen](https://daanvanhasselt.github.io/literoom-releases/#les-08?t=56.04) en [één iris afstellen](https://daanvanhasselt.github.io/literoom-releases/#les-08?t=63.6) | [Tekst](docs/les-08.txt) |
| [Verwijder vlekjes en ruis](https://daanvanhasselt.github.io/literoom-releases/#les-09) | 1:07 | Klonen, repareren en ruis verminderen op ISO 3200 | [Tekst](docs/les-09.txt) |
| [Stem je serie af en exporteer](https://daanvanhasselt.github.io/literoom-releases/#les-10) | 1:36 | Referentie kopiëren, filmstrip, licht en kleur afstemmen bij portretten, export, reservekopie, sneltoetsen, versiegeschiedenis en ondersteuning | [Tekst](docs/les-10.txt) |

Per les vind je [de video, ondertitels en tekst](docs/) bij elkaar. Alle leslinks en woordtijdcodes uit versie 1.7.0 blijven werken.

De lessen gebruiken de reisfoto’s uit de app, een [Sony RX100-voorbeeld van raw.pixls.us](https://raw.pixls.us/), een [NASA-nachtopname op ISO 3200 uit rawpy](https://github.com/letmaik/rawpy/blob/main/test/iss030e122639.NEF) en het [NASA-portret uit scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.astronaut).

## Quick start

- Open photos or folders with **⌘O**. Subfolders are included. Use **G** for the grid and **E** to edit. Press **⇧F** to browse full screen and **Esc** to return.
- Use **Format** to show one or more file types in a mixed folder. You can combine this with ratings and flags.
- Press **A** to match light and color. Choose a reference from the filmstrip or copy it with **⌘C** before selecting the target photos. With just one visible photo and no other reference copied, **A** applies a neutral automatic correction. Press **⌘Z** to undo the whole batch.
- Switch the pinned histogram to a waveform or RGB parade. Hold **⌘** while dragging for fine adjustments, including on curves and color wheels.
- Press **F** to show confirmed Canon EOS focus points in mint green. A dashed yellow box marks an estimated area of sharp detail when camera data is missing.
- Use **P** to pick, **X** to reject, **U** to clear and **0–5** to rate.
- Use **B** for the original, **C** for the split view and **V** for side-by-side comparison.
- Select multiple photos and press **E** to adjust the same slider on all of them. Use **⌘Z** to undo the batch.
- Copy settings with **⌘C**. Select the destination photos and press **⌘V** to choose individual adjustments. Use **⇧⌘S** to sync within a selection.
- Press **⇧⌘E** to export or **⌥⌘K** to edit shortcuts.

## Privacy

Your originals stay on disk. Literoom keeps ratings, adjustments and file paths in your local Application Support folder. It needs access to the photos, camera cards and destination folders you select. Local diagnostics use Apple’s unified log for version numbers and technical events without recording filenames, paths or photo content. Update checks contact GitHub. RAW decoding and automatic lens correction depend on macOS and the camera file.

Sharing in **Settings → Diagnostics** is off by default. After upgrading from 1.4.1 or earlier, turn sharing back on if you want to participate. If enabled, Coulisse receives crash stacks, app and macOS versions, a random session ID, technical events, workspace and feature usage, cache hits, CPU core range, photo opening and preview timings, and resource measurements. Automatic reports exclude photos, filenames, paths and adjustment values. You can send text feedback, review a report before sending or approve a temporary live support session. Turning sharing off clears unsent diagnostics.

## Nederlands

[Download Literoom voor Mac](https://github.com/daanvanhasselt/literoom-releases/releases/latest). Sluit Literoom, pak het zipbestand uit en sleep de app naar Programma’s.

Met **Archief → Kopieer van SD-kaart…** (⇧⌘I) kopieer je foto’s naar een lokale of gesynchroniseerde map. **Alle foto’s** zoekt ook oudere ontbrekende opnames. **Alleen nieuwere foto’s** vergelijkt de opnamedatum met de nieuwste foto in je doelmap en de onderliggende mappen. Identieke bestanden worden in beide gevallen overgeslagen. [Bekijk de uitleg in les 1](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=64.76).

Open een map om nieuwe foto’s en wijzigingen in Finder te volgen, ook in submappen. Je filters blijven actief. Met [Toon in Literoom](https://daanvanhasselt.github.io/literoom-releases/#les-01?t=95.28) wis je na het kopiëren de filters en ga je naar de eerste kopie in het raster.

Via **Literoom → Over Literoom → Wijzigingen** kun je offline door alle versies bladeren. [Bekijk de uitleg in les 10](https://daanvanhasselt.github.io/literoom-releases/#les-10?t=68.04).

Literoom is een RAW-editor voor macOS 14 en hoger. Via **Instellingen → Algemeen** kies je de taal en de weergave. Standaard volgt Literoom de taal van je Mac en gebruikt het Engels als terugvaloptie. Met **⌘O** open je een map, met **G** bekijk je het raster en met **E** bewerk je de foto. Druk op **⇧F** om schermvullend te bladeren en op **Esc** om terug te keren. Met **Formaat** combineer je meerdere bestandstypen met vlaggen en sterren. Koppel RAW en JPEG met dezelfde basisnaam in dezelfde map om alleen de RAW te zien. Druk op **A** om licht en kleur af te stemmen. Kies een referentie in de filmstrip of kopieer de referentie met **⌘C** voordat je de doelfoto’s selecteert. Bij één zichtbare foto zonder andere gekopieerde referentie geeft **A** een neutrale automatische correctie. Druk op **F** voor de scherpstelpunten. Een geel kader geeft een geschatte scherptezone aan.

Vergelijk met **B**, **C** of **V**. Schakel bovenaan de inspector tussen histogram, golfvorm en RGB-parade. Houd **⌘** ingedrukt tijdens het slepen om de tooncurve of kleurwielen nauwkeuriger in te stellen. Met **⌘C** kopieer je instellingen en met **⌘V** kies je wat je wilt toepassen. Gebruik **⇧⌘S** om binnen je selectie te synchroniseren, **⇧⌘E** om te exporteren en **⌥⌘K** om sneltoetsen aan te passen. Je originelen blijven intact. Automatische updatecontroles beheer je via **Literoom → Instellingen → Updates**.

**Instellingen → Diagnostiek** staat standaard uit. Wil je na de update vanaf 1.4.1 of eerder blijven delen? Zet dit dan opnieuw aan. Als je delen aanzet, ontvangt Coulisse crashgegevens, versiegegevens, een willekeurige sessiecode, technische gebeurtenissen, scherm- en functiegebruik, cachegebruik, CPU-klasse, laadtijden van foto’s en voorvertoningen en metingen van systeemgebruik. Foto’s, bestandsnamen, paden en ingestelde waarden blijven buiten de automatische rapportage. Je kunt zelf feedback schrijven, een rapport controleren vóór verzending of tijdelijke live ondersteuning toestaan. Uitschakelen wist onverstuurde meldingen. [Bekijk de uitleg over diagnostiek en ondersteuning](https://daanvanhasselt.github.io/literoom-releases/#les-10?t=73.8).
