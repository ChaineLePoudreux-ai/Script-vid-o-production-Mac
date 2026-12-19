# PRODUCTION — F-47 sans dérive

## Titre viral (20 mots, sans deux-points)
Il supprime la dérive de son chasseur F-47 pour disparaître des radars ennemis et corrige la trajectoire à chaque seconde

## Livrables
- `video/F47_9x16.mp4` — 2160×3840 (9:16), 30 fps, 50,23 s, audio AAC 160k, voix off fr-FR-HenriNeural
- `script.txt` — 130 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — 20 mots exactement, aucun « : »
- `audio/voixoff.mp3` — TTS homme mature français
- `images/` — 2 web (Wikimedia Commons, badge « Source : Wikimedia Commons ») + 5 IA (style Enki Bilal)

## Découpage scènes (horodaté)
| # | Temps | Visuel | Type | Zoom |
|---|-------|--------|------|------|
| 1 | 0,0–8,0 | ia1_f47_silhouette.jpg (chasseur sans dérive, crépuscule) + titre overlay | IA | in |
| 2 | 8,0–14,9 | web1_f117.jpg (F-117 Nighthawk) | web | out |
| 3 | 14,9–21,8 | ia2_nez_radar.jpg (nez pointu, ondes radar détournées) | IA | in |
| 4 | 21,8–28,7 | ia3_soute.jpg (entrées d'air cachées, soute ventrale) | IA | out |
| 5 | 28,7–35,6 | web2_b2.jpg (B-2 Spirit, aile volante) | web | in |
| 6 | 35,6–42,5 | ia4_maneuvre.jpg (volets fendus, poussée asymétrique) | IA | out |
| 7 | 42,5–50,4 | ia5_drones.jpg (F-47 entouré de drones ailiers) | IA | in |

## Notes
- Aucune source citée dans le script/audio ; badges Wikimedia Commons sur les scènes 2 et 5 uniquement.
- API de recherche Commons bridée en cours de production (plusieurs requêtes renvoyées vides) : repli sur 2 web + 5 IA au lieu de 3–4 web.
- Titre appliqué en overlay ffmpeg après zoompan (fade in 0,4 s, fade out 6,6 s).
- Dernière scène +30 frames de marge pour protéger la queue audio face à `-shortest`.
- Images web : `File:F-117 Nighthawk Front.jpg`, `File:B-2 Spirit original.jpg`.
