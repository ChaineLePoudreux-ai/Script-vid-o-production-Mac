# PRODUCTION — Amazon Prime, l'Iliade

## Titre viral (20 mots, sans deux-points)
Il rendait la résiliation de Amazon Prime impossible à force de clics et vient de payer deux virgule cinq milliards

## Livrables
- `video/AMAZON_PRIME_9x16.mp4` — 2160×3840 (9:16), 30 fps, 52,08 s, audio AAC 160k, voix off fr-FR-HenriNeural
- `script.txt` — 130 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — 20 mots exactement, aucun « : »
- `audio/voixoff.mp3` — TTS homme mature français
- `images/` — 3 web (Wikimedia Commons, badge « Source : Wikimedia Commons ») + 4 IA (style Enki Bilal)

## Découpage scènes (horodaté)
| # | Temps | Visuel | Type | Zoom |
|---|-------|--------|------|------|
| 1 | 0,0–8,0 | web1_amazon_hq.jpg (siège Amazon en construction) + titre overlay | web | in |
| 2 | 8,0–15,3 | ia1_boutons.jpg (labyrinthe de boutons colorés sur smartphone) | IA | out |
| 3 | 15,3–22,7 | ia2_labyrinthe.jpg (tour-labyrinthe corporate) | IA | in |
| 4 | 22,7–30,0 | web2_ftc.jpg (bâtiment de la FTC, Washington) | web | out |
| 5 | 30,0–37,3 | ia3_tribunal.jpg (citoyen face à la corporation) | IA | in |
| 6 | 37,3–44,7 | web3_france.jpg (métro Assemblée nationale, loi 3 clics) | web | out |
| 7 | 44,7–53,0 | ia4_ciseaux.jpg (carte d'abonnement coupée aux ciseaux) | IA | in |

## Notes
- Aucune source citée dans le script/audio ; badges Wikimedia Commons sur les scènes 1, 4 et 6 uniquement.
- Titre appliqué en overlay ffmpeg après zoompan (fade in 0,4 s, fade out 6,6 s).
- Dernière scène +30 frames de marge pour protéger la queue audio face à `-shortest`.
- Images web : `File:Amazon Headquarters construction from Bhy Kracke Park (18227035656).jpg`, `File:Federal Trade Commission Building (53839143157).jpg`, `File:Assemblée Nationale métro 2022 04.jpg`.
