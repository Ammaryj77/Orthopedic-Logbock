# Orthopedic Surgical Logbook

A surgical logbook that runs in the browser: log operations, attach X-rays, dictate the operation note, and save each case as a PDF.

**Open it:** https://ammaryj77.github.io/Orthopedic-Logbock/

## Where data is kept

Cases and X-rays are stored only in the browser on the device you use (IndexedDB). Nothing is sent to GitHub or any server. Each device and browser keeps its own logbook.

- **Back up** saves all cases and images to one `.json` file in your downloads.
- **Restore** loads a backup file, for example on a new device.

Clearing the browser's site data deletes the logbook, so back up regularly.

## Privacy

This repository holds only the app. Do not commit backup files, PDFs, CSV exports or images: they contain patient information. The `.gitignore` blocks those file types.

## Dictation

The Dictate button uses the browser's speech recognition (Chrome and Edge send audio to their speech service). For on-device dictation use the system dictation: Fn twice on Mac, Windows + H on Windows, or the microphone key on a phone keyboard.
