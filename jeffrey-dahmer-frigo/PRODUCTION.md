# PRODUCTION — Jeffrey Dahmer, le frigo

## Titre viral (20 mots, sans deux-points)
Il collectionnait les crânes de ses victimes dans son frigo et la police a hurlé en ouvrant son appartement maudit

## Livrables
- `video/DAHMER_9x16.mp4` — 2160×3840 (9:16), 30 fps, 56,33 s, audio AAC 160k, voix off fr-FR-HenriNeural
- `script.txt` — 129 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — 20 mots exactement, aucun « : »
- `audio/voixoff.mp3` — TTS homme mature français
- `images/` — 3 web (Wikimedia Commons, badge « Source : Wikimedia Commons ») + 4 IA (style Enki Bilal)

## Découpage scènes (horodaté)
| # | Temps | Visuel | Type | Zoom |
|---|-------|--------|------|------|
| 1 | 0,0–8,0 | web1_frigo.jpg (réfrigérateur ouvert la nuit) + titre overlay | web | in |
| 2 | 8,0–16,2 | ia1_dahmer_immeuble.jpg (homme banal devant immeuble brique) | IA | out |
| 3 | 16,2–24,4 | ia2_couloir.jpg (couloir 1980, porte entrouverte) | IA | in |
| 4 | 24,4–32,6 | web2_police.jpg (Ford Crown Victoria, police de Milwaukee) | web | out |
| 5 | 32,6–40,8 | ia3_appartement.jpg (intérieur sordide, barils, torche) | IA | in |
| 6 | 40,8–49,0 | web3_prison.jpg (Alcatraz, cellule de prison) | web | out |
| 7 | 49,0–57,3 | ia4_frigo_nuit.jpg (frigo ouvert, lumière froide) | IA | in |

## Notes
- Aucune source citée dans le script/audio ; badges Wikimedia Commons sur les scènes 1, 4 et 6 uniquement.
- Titre appliqué en overlay ffmpeg après zoompan (fade in 0,4 s, fade out 6,6 s).
- Dernière scène +30 frames de marge pour protéger la queue audio face à `-shortest`.
- Images web : `File:Open refrigerator with food at night.jpg`, `File:Milwaukee Police Ford Crown Victoria.jpg`, `File:San Francisco (CA, USA), Alcatraz, Main Prison -- 2022 -- 3149.jpg`.
