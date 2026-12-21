# Production vidéo 9:16 — Pourquoi l'armée française est si différente des autres

## Titre viral (20 mots, sans « : »)
Pourquoi l'armée française surprend tous ses alliés avec sa Légion étrangère et son Jaguar blindé à roues de 90 km/h

## Livrables
- `video/armee-francaise_9x16.mp4` — 2160×3840, 30 fps, H.264 + AAC, durée 63,82 s (durée exacte de la voix off), ~45 Mo
- `audio/voixoff.mp3` — voix off fr-FR-HenriNeural (homme mature), débit +6 %
- `script.txt` — 171 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — titre viral 20 mots exactement, aucun « : »
- `images/` — 4 visuels web (Wikimedia Commons) + 3 visuels IA (style Enki Bilal)

## Découpage des scènes (7 scènes, ~64 s)
| # | Timing | Visuel | Type | Source |
|---|--------|--------|------|--------|
| 1 | 0:00–0:09,1 | Légionnaires de la Légion étrangère (exercice Bold Alligator) + titre incrusté | Web | File:Bold Alligator 141105-N-IG780-027.jpg (Wikimedia Commons) |
| 2 | 0:09,1–0:18,3 | Colonne de légionnaires au crépuscule, drapeau flottant | IA | Style Enki Bilal (composé localement) |
| 3 | 0:18,3–0:27,4 | EBRC Jaguar (blindé à roues, Norvège 2026) | Web | File:EBRC JAGUAR1.jpg (Wikimedia Commons) |
| 4 | 0:27,4–0:36,6 | Blindé à roues traversant un terrain aride | IA | Style Enki Bilal (composé localement) |
| 5 | 0:36,6–0:45,7 | Missile Akeron MP | Web | File:Akeron MP.jpg (Wikimedia Commons) |
| 6 | 0:45,7–0:54,9 | Fumées Galix et éclats autour du blindé | IA | Style Enki Bilal (composé localement) |
| 7 | 0:54,9–1:03,82 | Défilé du 14 juillet sur les Champs-Élysées | Web | File:Bastille Day Parade 170714-D-PB383-013 (35087597534).jpg (Wikimedia Commons) |

## Notes
- Badge « Source : Wikimedia Commons » incrusté en bas à droite sur les scènes web (1, 3, 5, 7), en overlay ffmpeg après zoompan.
- Ken Burns alterné (zoom avant/arrière) par scène, 30 fps, encodage par scène puis concat `-c copy`.
- L'outil de génération d'images IA n'était pas disponible dans cette session : les 3 visuels « IA » ont été composés localement (PIL) dans la palette Bilal (bleu-gris, ocre, ambre, grain de papier).
- Aucune source citée dans le script ou l'audio.
- QC numérique : badge présent (~8,4 k px sombres / ~1,4 k px blancs), titre présent (~9,5 k px blancs en tête), 274 frames/scène (304 dernière), 2160×3840, audio AAC complet (63,82 s), phrase finale audible jusqu'à la fin (volumedetect : max -4,2 dB sur les 3 dernières secondes).
