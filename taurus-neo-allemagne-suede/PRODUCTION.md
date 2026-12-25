# PRODUCTION — Taurus NEO (Allemagne–Suède, missile de croisière 700 km)

## Titre (20 mots, sans deux-points)
Ce missile de croisière européen de 700 kilomètres s'affranchit des composants américains et change la donne pour Berlin et Stockholm

## Livrables
- `video/TAURUS_NEO_9x16.mp4` — MP4 vertical 2160×3840, 30 fps, 48,82 s, audio AAC 160k, ~28,5 Mo
- `audio/voixoff.mp3` — TTS `fr-FR-HenriNeural`, rate +6 %, 48,82 s
- `script.txt` — 120 mots, clôture exacte « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — 20 mots, aucun deux-points
- `images/` — 7 visuels sources (4 web Wikimedia Commons + 3 IA style Enki Bilal)

## Scènes (Ken Burns alterné zoom in/out, badge overlay après zoompan)
| # | Début | Source | Fichier | Description | Zoom | Badge |
|---|-------|--------|---------|-------------|------|-------|
| 1 | 0:00 | IA | `ia1_missile_baltique.jpg` | Missile de croisière en vol au-dessus de la Baltique (hook + titre) | In | — |
| 2 | 0:08 | Web (Commons) | `web2.jpg` | *Taurus KEPD-350* (53900616627) — partenariat officialisé | Out | Oui |
| 3 | 0:15,2 | Web (Commons) | `web3.jpg` | *Taurus KEPD 350* — modernisation du KEPD-350 | In | Oui |
| 4 | 0:22,3 | IA | `ia2_avion_missile.jpg` | Avion de combat avec missile sous l'aile, portée étendue | Out | — |
| 5 | 0:29,5 | IA | `ia3_bunker_impact.jpg` | Cible fortifiée frappée à distance de sécurité | In | — |
| 6 | 0:36,7 | Web (Commons) | `web1.jpg` | *Taurus ILA2006* — souveraineté, sans composants américains | Out | Oui |
| 7 | 0:43,8 | Web (Commons) | `web4.jpg` | *Taurus KEPD 350 (recortada)* — dissuasion, CTA | In | Oui |

## Notes
- Image originale du client inaccessible (URL welkit.com, légende KEPD-350 Taurus) → remplacée conformément aux règles par Wikimedia Commons / IA.
- API Wikimedia Commons : la requête « Taurus KEPD 350 » a fourni 4 images ; « Eurofighter Typhoon », « Gripen E » et les variantes multi-mots ont renvoyé 0 résultat (bridage, retries sans succès) → répartition 4 web + 3 IA, repli documenté.
- Frames : 240+215×5+250 = 1565 (52,17 s) ≥ audio 48,82 s, marge ~100 frames sur la scène 7 → `-shortest` ne coupe jamais la phrase finale.

## QC numérique
- ffprobe : 2160×3840, 30 fps, h264 High, AAC 24 kHz mono, durée 48,82 s = durée audio exacte.
- Frames par scène (comptage `-f null -`) : 240/215/215/215/215/215/250 (total 1565, addition vérifiée).
- Titre : 232 673 pixels blancs dans les 700 premières lignes à t=3 s → OK.
- Badge « Source : Wikimedia Commons » : ~70 000 px sombres + ~6 800 px blancs dans la zone (1270–2094, 3650–3746) à t=12, 18, 40, 46 et 48 s → OK ; absent des scènes IA (vérifié à t=24 et 32 s : 0 px blancs).
- `volumedetect` sur la queue (46 s → fin) : max −4,5 dB → phrase finale non coupée.
