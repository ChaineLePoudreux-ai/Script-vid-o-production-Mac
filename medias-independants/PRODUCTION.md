# Production vidéo 9:16 — Les médias sont-ils indépendants et neutres ?

## Titre viral (20 mots, sans « : »)
Pourquoi cinq chaînes vous racontent toujours la même histoire le secret du pouvoir et de l'argent dans les médias aujourd'hui

## Livrables
- `video/medias-independants_9x16.mp4` — 2160×3840, 30 fps, H.264 + AAC, durée 79,75 s (durée exacte de la voix off), ~71 Mo
- `audio/voixoff.mp3` — voix off fr-FR-HenriNeural (homme mature), débit +6 %
- `script.txt` — 198 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — titre viral 20 mots exactement, aucun « : »
- `images/` — 4 visuels web (Wikimedia Commons) + 4 visuels IA (style Enki Bilal)

## Découpage des scènes (8 scènes, ~80 s)
| # | Timing | Visuel | Type | Source |
|---|--------|--------|------|--------|
| 1 | 0:00–0:10 | Une du Petit Parisien (presse début XXe) + titre incrusté | Web | File:Article du journal Le petit parisien du 21 novembre 1939, 1999.116.jpg (Wikimedia Commons) |
| 2 | 0:10–0:20 | Mire de télévision couleur (contrôle ORTF) | Web | File:A Colour Television Test.jpg (Wikimedia Commons) |
| 3 | 0:20–0:30 | Tour de diffusion sous ciel d'orage (libéralisation) | IA | Style Enki Bilal (généré localement) |
| 4 | 0:30–0:40 | Les Guignols 2015 (Canal+, rachat Bolloré) | Web | File:Logo Guignols2015.jpg (Wikimedia Commons) |
| 5 | 0:40–0:50 | Silhouettes de tours et fenêtres dorées (grandes fortunes) | IA | Style Enki Bilal (généré localement) |
| 6 | 0:50–1:00 | Bandeaux de titres, une main qui retire l'un d'eux (sélection) | IA | Style Enki Bilal (généré localement) |
| 7 | 1:00–1:10 | Téléviseurs alignés (cinq chaînes, même histoire) | Web | File:2008 in Azerbaijan KIF 6375 (2316294009).jpg (Wikimedia Commons) |
| 8 | 1:10–1:19,75 | Écran fissuré face à une silhouette (information vs vérité) | IA | Style Enki Bilal (généré localement) |

## Notes
- Badge « Source : Wikimedia Commons » incrusté en bas à droite sur les scènes web (1, 2, 4, 7), en overlay ffmpeg après zoompan.
- Ken Burns alterné (zoom avant/arrière) par scène, 30 fps, encodage par scène puis concat `-c copy`.
- L'outil de génération d'images IA n'était pas disponible dans cette session : les 4 visuels « IA » ont été composés localement (PIL) dans la palette Bilal (bleu-gris, ocre, ambre, grain de papier).
- Aucune source citée dans le script ou l'audio.
- QC numérique : badge présent (~8,4 k px sombres / ~1,4 k px blancs), titre présent (9,2 k px blancs en tête), 300 frames/scène (330 dernière), 2160×3840, audio AAC complet (79,75 s).
