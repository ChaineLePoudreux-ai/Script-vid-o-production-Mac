# PRODUCTION — Corée du Nord : sous-marin stratégique nucléaire 8 700 t

## Livrables
- **Vidéo finale** : `video/COREE_NORD_SSNU_8700T_9x16.mp4`
  - 2160×3840 (9:16), 30 fps, H.264 + AAC 160k, durée 40,13 s
- **Titre viral (20 mots, sans deux-points)** : `titre.txt`
  - « La Corée du Nord achève la coque de son premier sous-marin nucléaire stratégique de 8 700 tonnes et inquiète Séoul »
- **Script** : `script.txt` — 110 mots, français, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- **Voix off** : `audio/voixoff.mp3` — TTS fr-FR-HenriNeural, rate +6 %, 40,13 s

## Découpage scènes (horodaté)
| # | Heure | Image | Type | Source |
|---|-------|-------|------|--------|
| 1 | 0,0–8,0 s | Coque de sous-marin dans la nuit | IA (style Enki Bilal) | — |
| 2 | 8,0–13,0 s | Abris sous-marins souterrains nord-coréens | Web | Wikimedia Commons |
| 3 | 13,0–18,0 s | Delta III soviétique en surface (SSBN nucléaire) | Web | Wikimedia Commons |
| 4 | 18,0–23,0 s | Chantier naval nocturne, coque en construction | IA (style Enki Bilal) | — |
| 5 | 23,0–28,0 s | Lancement Trident II depuis un SSBN | Web | Wikimedia Commons |
| 6 | 28,0–33,0 s | Compartiment réacteur, blindage | IA (style Enki Bilal) | — |
| 7 | 33,0–41,3 s | Delta en plongée tirant un SS-N-18 (DIA) | Web | Wikimedia Commons |

- Ken Burns alterné (zoom in/out), `fps=30` dans zoompan.
- Titre en overlay ffmpeg sur la scène 1 (fade in/out alpha).
- Badge « Source : Wikimedia Commons » en overlay ffmpeg sur les scènes 2, 3, 5, 7.
- Aucune source citée dans le script ni l'audio.

## Notes
- URL d'image fournie par le client (USS Zumwalt, un destroyer — hors sujet) remplacée par des visuels Commons pertinents (SSBN nucléaires, abris nord-coréens, lancement SLBM).
- Encodage par scène (anti-OOM 4K), concat `-c copy`, mux audio avec `-shortest`.
- Scène 7 : marge ~1,2 s ; queue audio vérifiée (silence ≤ −91 dB après 39,6 s).
- QC numérique : titre présent (136 914 px blancs, marge haute propre), badge présent (71 075 px sombres / 6 514 px blancs en zone).
