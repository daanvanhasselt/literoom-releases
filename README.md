# Literoom for Mac

A lightweight, non-destructive RAW editor for macOS 14 and later on Apple silicon and Intel. Review a shoot, rate your picks, adjust light and color, compare versions and apply lens corrections across a selection. The interface follows your Mac’s language, with English as the default and Dutch for Dutch systems.

## Downloads and updates

The first public build is pending. Future installers will appear under [Releases](https://github.com/daanvanhasselt/literoom-releases/releases). This repository hosts the signed [Sparkle feed](appcast.xml). It contains no application source code.

Literoom checks for signed updates and downloads them automatically by default. Change these options under **Literoom → Settings**. You can also choose **Check for Updates…** in the application menu.

## Videolessen in het Nederlands

| Les | Duur | Onderwerpen | Transcript |
| --- | ---: | --- | --- |
| [Literoom in één minuut](docs/overzicht.mp4) | 0:58 | Van RAW importeren tot exporteren | [Tekst](docs/overzicht.txt) |
| [Kies je beste foto’s](docs/les-01.mp4) | 0:25 | Markeren, sterren geven en filteren | [Tekst](docs/les-01.txt) |
| [Bewerk en vergelijk](docs/les-02.mp4) | 0:30 | Licht, kleur en voor en na vergelijken | [Tekst](docs/les-02.txt) |
| [Pas alleen lenscorrectie toe](docs/les-03.mp4) | 0:33 | Instellingen selectief overnemen en exporteren | [Tekst](docs/les-03.txt) |

Per les vind je [de video, ondertitels en tekst](docs/) bij elkaar.

## Quick start

- Open photos or folders with **⌘O**. Subfolders are included. Use **G** for the grid and **E** to edit.
- Use **P** to pick, **X** to reject, **U** to clear and **0–5** to rate.
- Use **B** for the original, **C** for the split view and **V** for side-by-side comparison.
- Select multiple photos and press **E** to adjust the same slider on all of them. Use **⌘Z** to undo the batch.
- Copy settings with **⌘C**. Select the destination photos and press **⌘V** to choose individual adjustments. Use **⇧⌘S** to sync within a selection.
- Press **⇧⌘E** to export or **⌥⌘K** to edit shortcuts.

## Privacy

Your originals stay on disk. Literoom keeps ratings, adjustments and file paths in your local Application Support folder. It only needs access to the photos and export locations you select. Update checks contact GitHub. RAW decoding and automatic lens correction depend on macOS and the camera file.

## Nederlands

Literoom is een RAW-editor voor macOS 14 en hoger. Op Nederlandstalige Macs is de interface Nederlands. Met **⌘O** open je een map, met **G** bekijk je het raster en met **E** bewerk je de foto. Vergelijk met **B**, **C** of **V**. Met **⌘C** kopieer je instellingen en met **⌘V** kies je wat je wilt toepassen. Gebruik **⇧⌘S** om binnen je selectie te synchroniseren, **⇧⌘E** om te exporteren en **⌥⌘K** om sneltoetsen aan te passen. Je originelen blijven intact. Automatische updates beheer je via **Literoom → Instellingen**.
