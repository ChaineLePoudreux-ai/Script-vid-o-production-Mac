# PRODUCTION — L'arnaque des marchés de producteurs

## Livrables
- **Vidéo finale** : `video/ARNAQUE_MARCHE_PRODUCTEURS_9x16.mp4`
  - 2160×3840 (9:16), 30 fps, H.264 + AAC 160k, durée 48,12 s
- **Titre viral (20 mots, sans deux-points)** : `titre.txt`
  - « Ce panneau marché de producteur peut cacher une grosse arnaque et ces fruits locaux n'ont jamais vraiment vu un champ »
- **Script** : `script.txt` — 130 mots, français, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- **Voix off** : `audio/voixoff.mp3` — TTS fr-FR-HenriNeural, rate +6 %, 48,12 s

## Découpage scènes (horodaté)
| # | Heure | Image | Type | Source |
|---|-------|-------|------|--------|
| 1 | 0,0–8,0 s | Étale de marché à l'aube | IA (style Enki Bilal) | — |
| 2 | 8,0–14,4 s | Farmers Market de Los Angeles | Web | Wikimedia Commons |
| 3 | 14,4–20,8 s | Étale de Pike Place, ca. 1965 | Web | Wikimedia Commons |
| 4 | 20,8–27,2 s | Marché de gros à l'aube | IA (style Enki Bilal) | — |
| 5 | 27,2–33,6 s | Camion livrant des cagettes | Web | Wikimedia Commons |
| 6 | 33,6–40,0 s | Vrai paysan seul au champ | IA (style Enki Bilal) | — |
| 7 | 40,0–49,0 s | Marché de Campbell, Californie | Web | Wikimedia Commons |

- Ken Burns alterné (zoom in/out), `fps=30` dans zoompan.
- Titre en overlay ffmpeg sur la scène 1 (fade in/out alpha).
- Badge « Source : Wikimedia Commons » en overlay ffmpeg sur les scènes 2, 3, 5, 7.
- Aucune source citée dans le script ni l'audio.

## Notes
- Dialogue du client converti en narration voix off unique ; contenu et ton respectés.
- Encodage par scène (anti-OOM 4K), concat `-c copy`, mux audio avec `-shortest`.
- Scène 7 : marge ~0,9 s ; queue audio vérifiée (silence ≤ −91 dB après 47,5 s).
- QC numérique : titre présent (151 042 px blancs, marge haute propre), badge présent (71 187 px sombres / 6 452 px blancs en zone).
