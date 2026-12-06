# Spotify-Playlists kostenlos unter Windows herunterladen (mit Cover & Lyrics)

Diese Anleitung zeigt Schritt für Schritt, wie du Spotify-Playlists unter Windows mit **spotDL** als MP3-Dateien inklusive eingebettetem Albumcover herunterlädst.

---

## Teil 1: Einmalige Einrichtung auf dem PC

1. **PowerShell öffnen:** Drücke die **Windows-Taste**, tippe `PowerShell` ein und öffne **Windows PowerShell**.
2. **Python installieren** (Nachfragen mit `y` und Enter bestätigen):
   ```powershell
   winget install Python.Python.3.12
   ```
3. **Deno installieren** (für YouTube-Signaturen):
   ```powershell
   winget install DenoLand.Deno
   ```
4. **PowerShell neu starten:** Schließe das PowerShell-Fenster über das **X** und öffne es neu.
5. **spotDL und FFmpeg installieren:**
   ```powershell
   python -m pip install spotdl
   python -m spotdl --download-ffmpeg
   ```
6. **PowerShell schließen.**

---

## Teil 2: Spotify-Playlist herunterladen

1. **Playlist-Link kopieren:** Stelle deine Playlist in Spotify auf **öffentlich** und klicke auf **Teilen → Link zur Playlist kopieren**.
2. **Zielordner öffnen:** Öffne im Windows-Explorer deinen gewünschten Musik-Ordner.
3. **PowerShell direkt im Ordner öffnen:** Klicke oben in die **Adressleiste** des Ordners, tippe `powershell` ein und drücke **Enter**.
4. **Download starten:**
   ```powershell
   python -m spotdl download "DEIN_SPOTIFY_PLAYLIST_LINK" --threads 8
   ```
   *(Optional: Hänge `--generate-lrc` an, wenn du zusätzlich `.lrc`-Songtextdateien für externe MP3-Player benötigst.)*
5. **Fertigstellen:** Warte, bis unten wieder der blinkende Eingabepfeil erscheint, und schließe PowerShell über das **X**.

---

## Teil 3: Aktualisieren & Übertragen

* **Neue Songs nachladen:** Führe denselben Download-Befehl einfach erneut im selben Ordner aus. Bereits heruntergeladene Lieder werden automatisch übersprungen.
* **Auf einen MP3-Player kopieren:** Markiere alle Dateien (`Strg` + `A`), kopiere sie (`Strg` + `C`) und füge sie auf dem Player ein (`Strg` + `V`).

> **Hinweis:** Bitte beachte beim Herunterladen von Musik die jeweiligen Nutzungsbedingungen der Plattformen sowie das Urheberrecht (nur für den privaten Gebrauch).
> ---

## Anleitung als Word-Datei herunterladen

👉 **[Spotify_Playlist_Download_Anleitung.docx](./Spotify_Playlist_Download_Anleitung.docx)**

