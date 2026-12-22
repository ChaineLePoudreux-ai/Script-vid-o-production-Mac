# PRODUCTION — PrSM Increment 4 (Lockheed Martin / HIMARS)

## Titre (20 mots, sans deux-points)
Ce nouveau missile américain à statoréacteur frappe à mille kilomètres depuis un lanceur déjà déployé et change la guerre moderne

## Livrables
- `video/PRSM_9x16.mp4` — MP4 vertical 2160×3840, 30 fps, 47,54 s, audio AAC 160k, ~30 Mo
- `audio/voixoff.mp3` — TTS `fr-FR-HenriNeural`, rate +6 %, 47,54 s
- `script.txt` — 125 mots, clôture exacte « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — 20 mots, aucun deux-points
- `images/` — 7 visuels sources (4 web Wikimedia Commons + 3 IA style Enki Bilal)

## Scènes (Ken Burns alterné zoom in/out, badge overlay après zoompan)
| # | Début | Source | Fichier | Description | Zoom | Badge |
|---|-------|--------|---------|-------------|------|-------|
| 1 | 0:00 | IA | `ia1_tir_himars.jpg` | Tir nocturne depuis un lance-roquettes mobile, hook + titre | In | — |
| 2 | 0:08 | Web (Commons) | `web4.jpg` | *Vandenberg supports successful U.S. Army Precision Strike Missile test flight* | Out | Oui |
| 3 | 0:15 | Web (Commons) | `web2.jpg` | *Precision Strike Missile AML maritime seeker, Palau (1)* | In | Oui |
| 4 | 0:22 | IA | `ia2_missile_vol.jpg` | Missile à statoréacteur en vol au crépuscule | Out | — |
| 5 | 0:29 | Web (Commons) | `web1.jpg` | *PrSM Modular Payload S&T Project* (schéma trajectoires) | In | Oui |
| 6 | 0:36 | IA | `ia3_impact_mer.jpg` | Impact sur cible maritime de nuit | Out | — |
| 7 | 0:43 | Web (Commons) | `web3.jpg` | *Precision Strike Missile AML maritime seeker, Palau (2)* | In | Oui |

## Notes
- Image originale du client inaccessible (URL commando-magazine) → remplacée conformément aux règles par Wikimedia Commons / IA.
- L'API Wikimedia Commons était bridée sur les requêtes « HIMARS », « M270 » et « MLRS launcher » (0 résultat malgré retries) ; la requête « PrSM Precision Strike Missile » a fourni 4 images → répartition 4 web + 3 IA, conformément au repli documenté.
- Frames : 240+210×5+250 = 1540 (51,33 s) ≥ audio 47,54 s, marge ~114 frames sur la scène 7 → `-shortest` ne coupe jamais la phrase finale.

## QC numérique
- ffprobe : 2160×3840, 30 fps, h264 High, AAC 24 kHz mono, durée 47,54 s = durée audio exacte.
- Frames par scène : 240/210/210/210/210/210/250 (total 1540, 42,9 s vidéo utile avant coupe audio — vérifiées par comptage `-f null -`).
- Titre : 211 525 pixels blancs dans les 700 premières lignes à t=3 s (fade-in terminé) → OK.
- Badge « Source : Wikimedia Commons » : ~70 000 pixels sombres + ~6 700 blancs dans la zone (1270–2094, 3650–3746) à t=10 s, 30 s et 47 s → OK ; absent des scènes IA (vérifié).
- `volumedetect` sur la queue (44,5 s → fin) : max −4,1 dB → phrase finale non coupée.
