# PRODUCTION — Richard Ramirez « Night Stalker »

## Livrables
- **Vidéo finale** : `video/RICHARD_RAMIREZ_NIGHT_STALKER_9x16.mp4`
  - 2160×3840 (9:16), 30 fps, H.264 + AAC 160k, durée 50,95 s
- **Titre viral (20 mots, sans deux-points)** : `titre.txt`
  - « La Nuit où le Night Stalker entrait par les fenêtres de Los Angeles et terrorisait une ville pendant un été »
- **Script** : `script.txt` — 126 mots, français, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- **Voix off** : `audio/voixoff.mp3` — TTS fr-FR-HenriNeural, rate +6 %, 50,95 s

## Découpage scènes (horodaté)
| # | Heure | Image | Type | Source |
|---|-------|-------|------|--------|
| 1 | 0,0–8,0 s | Fenêtre ouverte la nuit | IA (style Enki Bilal) | — |
| 2 | 8,0–15,2 s | Downtown Los Angeles la nuit | Web | Wikimedia Commons |
| 3 | 15,2–22,4 s | Richard Ramirez (mugshot) | Web | Wikimedia Commons |
| 4 | 22,4–29,6 s | Symbole occulte sur un mur | IA (style Enki Bilal) | — |
| 5 | 29,6–36,9 s | Foule dans la rue, arrestation citoyenne | IA (style Enki Bilal) | — |
| 6 | 36,9–44,2 s | Ramirez escorté par les shérifs (tribunal) | Web | Wikimedia Commons |
| 7 | 44,2–52,2 s | San Quentin State Prison | Web | Wikimedia Commons |

- Ken Burns alterné (zoom in/out), `fps=30` dans zoompan.
- Titre en overlay ffmpeg sur la scène 1 (fade in/out alpha).
- Badge « Source : Wikimedia Commons » en overlay ffmpeg sur les scènes 2, 3, 6, 7.
- Aucune source citée dans le script ni l'audio.

## Notes
- Encodage par scène (anti-OOM 4K), concat `-c copy`, mux audio avec `-shortest`.
- Scène 7 : marge de ~1,2 s ; queue audio vérifiée (silence ≤ −91 dB après 50,4 s).
- QC numérique : titre présent (157 386 px blancs, marge haute propre), badge présent (71 398 px sombres / 6 544 px blancs en zone).
