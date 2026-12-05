# PRODUCTION — Le verre plus contaminé en microplastique que le plastique

## Livrables
- **Vidéo finale** : `video/VERRE_MICROPLASTIQUE_9x16.mp4`
  - 2160×3840 (9:16), 30 fps, H.264 + AAC 160k, durée 49,56 s
- **Titre viral (20 mots, sans deux-points)** : `titre.txt`
  - « Boire en verre serait trois fois pire que le plastique selon ce laboratoire français de 2025 et personne ne l'avoue »
- **Script** : `script.txt` — 129 mots, français, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- **Voix off** : `audio/voixoff.mp3` — TTS fr-FR-HenriNeural, rate +6 %, 49,56 s

## Découpage scènes (horodaté)
| # | Heure | Image | Type | Source |
|---|-------|-------|------|--------|
| 1 | 0,0–8,0 s | Verre d'eau rétroéclairé, particules en suspension | IA (style Enki Bilal) | — |
| 2 | 8,0–14,5 s | Bouteille d'eau minérale en verre | Web | Wikimedia Commons |
| 3 | 14,5–21,0 s | Bouteille d'eau en plastique | Web | Wikimedia Commons |
| 4 | 21,0–27,5 s | Laboratoire, analyse des bouteilles | IA (style Enki Bilal) | — |
| 5 | 27,5–34,0 s | Capsules couronnées métalliques | Web | Wikimedia Commons |
| 6 | 34,0–40,5 s | Entrepôt de bouteilles capsulées | IA (style Enki Bilal) | — |
| 7 | 40,5–50,2 s | Microplastiques en gros plan | Web | Wikimedia Commons |

- Ken Burns alterné (zoom in/out), `fps=30` dans zoompan.
- Titre en overlay ffmpeg sur la scène 1 (fade in/out alpha).
- Badge « Source : Wikimedia Commons » en overlay ffmpeg sur les scènes 2, 3, 5, 7.
- Aucune source citée dans le script ni l'audio.

## Notes
- Encodage par scène (anti-OOM 4K), concat `-c copy`, mux audio avec `-shortest`.
- Scène 7 : marge ~0,6 s ; queue audio vérifiée (silence ≤ −91 dB après 49,0 s).
- QC numérique : titre présent (154 509 px blancs, marge haute propre), badge présent (71 184 px sombres / 6 541 px blancs en zone).
