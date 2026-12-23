# PRODUCTION — Vente de satellites d'alerte antimissile à l'Arabie saoudite (12 Mds $)

## Titre (20 mots, sans deux-points)
Les États-Unis viennent de vendre à l'Arabie saoudite un bouclier spatial de douze milliards de dollars contre les missiles balistiques

## Livrables
- `video/SATELLITES_ARABIE_9x16.mp4` — MP4 vertical 2160×3840, 30 fps, 50,35 s, audio AAC 160k, ~30 Mo
- `audio/voixoff.mp3` — TTS `fr-FR-HenriNeural`, rate +6 %, 50,35 s
- `script.txt` — 129 mots, clôture exacte « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — 20 mots, aucun deux-points
- `images/` — 7 visuels sources (4 web Wikimedia Commons + 3 IA style Enki Bilal)

## Scènes (Ken Burns alterné zoom in/out, badge overlay après zoompan)
| # | Début | Source | Fichier | Description | Zoom | Badge |
|---|-------|--------|---------|-------------|------|-------|
| 1 | 0:00 | IA | `ia1_satellite_orbite.jpg` | Satellite d'alerte en orbite au-dessus de la Terre (hook + titre) | In | — |
| 2 | 0:08 | Web (Commons) | `web1.jpg` | *STS-120 launch* (lancement, shuttle) | Out | Oui |
| 3 | 0:15,5 | IA | `ia2_station_sol.jpg` | Station de contrôle au sol, antennes et chiffrement | In | — |
| 4 | 0:23 | Web (Commons) | `web3.jpg` | *SES-10 Launch — world's first reflight of an orbital class rocket* | Out | Oui |
| 5 | 0:30,5 | Web (Commons) | `web4.jpg` | *Capitol at Dusk 2* (Congrès, période d'examen de 30 jours) | In | Oui |
| 6 | 0:38 | Web (Commons) | `web2.jpg` | *Juno spacecraft model* (satellite / orbite) | Out | Oui |
| 7 | 0:45,5 | IA | `ia3_missile_alerte.jpg` | Missile balistique et radars d'alerte au Moyen-Orient | In | — |

## Notes
- Image originale du client inaccessible (URL defensewarroom.com, légende SBIRS GEO-6) → remplacée conformément aux règles par Wikimedia Commons / IA.
- API Wikimedia Commons fortement bridée en début de session : « SBIRS », « AEHF satellite », « satellite », « rocket launch night » et « communications satellite » ont renvoyé 0 résultat malgré retries et pauses (60 s). Les requêtes « spacecraft » et « Capitol » sont passées → répartition 4 web + 3 IA, repli documenté.
- Frames : 240+225×5+250 = 1615 (53,83 s) ≥ audio 50,35 s, marge ~104 frames sur la scène 7 → `-shortest` ne coupe jamais la phrase finale.

## QC numérique
- ffprobe : 2160×3840, 30 fps, h264 High, AAC 24 kHz mono, durée 50,35 s = durée audio exacte.
- Frames par scène (comptage `-f null -`) : 240/225/225/225/225/225/250 (total 1615, addition vérifiée).
- Titre : 243 436 pixels blancs dans les 700 premières lignes à t=3 s → OK.
- Badge « Source : Wikimedia Commons » : ~70 000 px sombres + ~6 800 px blancs dans la zone (1270–2094, 3650–3746) à t=12 s, 26 s, 36 s et 50 s → OK ; absent des scènes IA (vérifié à t=5 s et t=18 s : 0 px blancs).
- `volumedetect` sur la queue (47,5 s → fin) : max −4,5 dB → phrase finale non coupée.
