# Production vidéo 9:16 — OVNI SOHO : l'objet qui traverse le système solaire

## Titre viral (20 mots, sans « : »)
Un objet mystérieux traverse le système solaire et revient trois jours plus tard voici l'étrange explication officielle de la NASA

## Livrables
- `video/ovni-soho_9x16.mp4` — 2160×3840, 30 fps, H.264 + AAC, durée 74,98 s (durée exacte de la voix off), ~49 Mo
- `audio/voixoff.mp3` — voix off fr-FR-HenriNeural (homme mature), débit +6 %
- `script.txt` — 200 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — titre viral 20 mots exactement, aucun « : »
- `images/` — 4 visuels web (Wikimedia Commons) + 4 visuels IA (style Enki Bilal)

## Découpage des scènes (8 scènes, ~75 s)
| # | Timing | Visuel | Type | Source |
|---|--------|--------|------|--------|
| 1 | 0:00–0:09,4 | Impression d'artiste de la sonde SOHO + titre incrusté | Web | File:SOHO ESA350759.jpg (Wikimedia Commons) |
| 2 | 0:09,4–0:18,7 | Orbe lumineux traversant un champ étoilé (premier passage) | IA | Style Enki Bilal (composé localement) |
| 3 | 0:18,7–0:28,1 | Le Soleil par l'instrument AIA de SDO (NASA) | Web | File:The Sun by the Atmospheric Imaging Assembly of NASA's Solar Dynamics Observatory - 20100819.jpg (Wikimedia Commons) |
| 4 | 0:28,1–0:37,5 | Géophysicien devant ses écrans solaires (Stefan Burns) | IA | Style Enki Bilal (composé localement) |
| 5 | 0:37,5–0:46,9 | Impact de débris spatial sur un hublot de navette (micrométéorite) | Web | File:Space debris impact on Space Shuttle window.jpg (Wikimedia Commons) |
| 6 | 0:46,9–0:56,2 | Éclats scintillants autour du satellite (débris) | IA | Style Enki Bilal (composé localement) |
| 7 | 0:56,2–1:05,6 | La planète Mercure en couleur (NASA) | Web | File:Mercury in color - Prockter07-edit1.jpg (Wikimedia Commons) |
| 8 | 1:05,6–1:14,98 | Éclipse artificielle LASCO, orbe s'éloignant de la couronne | IA | Style Enki Bilal (composé localement) |

## Notes
- Badge « Source : Wikimedia Commons » incrusté en bas à droite sur les scènes web (1, 3, 5, 7), en overlay ffmpeg après zoompan.
- Ken Burns alterné (zoom avant/arrière) par scène, 30 fps, encodage par scène puis concat `-c copy`.
- L'outil de génération d'images IA n'était pas disponible dans cette session : les 4 visuels « IA » ont été composés localement (PIL) dans la palette Bilal (bleu-gris, ocre, ambre, grain de papier).
- Aucune source citée dans le script ou l'audio.
- QC numérique : badge présent (~8,4 k px sombres / ~1,4 k px blancs), titre présent (~8 k px blancs en tête), 281 frames/scène (311 dernière), 2160×3840, audio AAC complet (74,98 s).
