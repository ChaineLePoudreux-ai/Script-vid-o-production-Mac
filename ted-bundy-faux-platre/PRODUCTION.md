# PRODUCTION — Ted Bundy, le faux plâtre

## Titre viral (20 mots, sans deux-points)
Il séduisait les étudiantes avec un faux plâtre et la police l a laissé s évader deux fois de suite

## Livrables
- `video/BUNDY_9x16.mp4` — 2160×3840 (9:16), 30 fps, 52,49 s, audio AAC 160k, voix off fr-FR-HenriNeural
- `script.txt` — 130 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — 20 mots exactement, aucun « : »
- `audio/voixoff.mp3` — TTS homme mature français
- `images/` — 3 web (Wikimedia Commons, badge « Source : Wikimedia Commons ») + 4 IA (style Enki Bilal)

## Découpage scènes (horodaté)
| # | Temps | Visuel | Type | Zoom |
|---|-------|--------|------|------|
| 1 | 0,0–8,0 | web1_coccinelle.jpg (VW 1303, Coccinelle années 70) + titre overlay | web | in |
| 2 | 8,0–15,3 | ia1_campus.jpg (étudiant charismatique, bras plâtré, livres) | IA | out |
| 3 | 15,3–22,6 | ia2_coccinelle_nuit.jpg (Coccinelle beige, portière ouverte, nuit) | IA | in |
| 4 | 22,6–29,9 | web2_tribunal.jpg (salle d'audience fédérale) | web | out |
| 5 | 29,9–37,2 | ia3_cellule.jpg (cellule, trou au plafond, draps) | IA | in |
| 6 | 37,2–44,5 | web3_chaise.jpg (chaise électrique de Floride) | web | out |
| 7 | 44,5–52,9 | ia4_portrait.jpg (visage dans l'ombre, aveu) | IA | in |

## Notes
- Aucune source citée dans le script/audio ; badges Wikimedia Commons sur les scènes 1, 4 et 6 uniquement.
- Titre appliqué en overlay ffmpeg après zoompan (fade in 0,4 s, fade out 6,6 s).
- Dernière scène +30 frames de marge pour protéger la queue audio face à `-shortest`.
- Images web : `File:Dülmen, Kirchspiel, VW 1303 -- 2017 -- 2279.jpg`, `File:Doors Open Milwaukee 2023 31 (Federal Building--Historic Courtroom).jpg`, `File:Florida electric-chair.jpg`.
