# PRODUCTION — Amazon Prime : la résiliation impossible (« Iliade »)

## Livrables
- **Vidéo finale** : `video/AMAZON_ILLIADE_RESILIATION_9x16.mp4`
  - 2160×3840 (9:16), 30 fps, H.264 + AAC 160k, durée 49,56 s
- **Titre viral (20 mots, sans deux-points)** : `titre.txt`
  - « Amazon Prime rendait la résiliation presque impossible et voici pourquoi le géant américain a dû payer 2,5 milliards de dollars »
- **Script** : `script.txt` — 130 mots, français, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- **Voix off** : `audio/voixoff.mp3` — TTS fr-FR-HenriNeural, rate +6 %, 49,56 s

## Découpage scènes (horodaté)
| # | Heure | Image | Type | Source |
|---|-------|-------|------|--------|
| 1 | 0,0–8,0 s | Labyrinthe de boutons sur écran géant | IA (style Enki Bilal) | — |
| 2 | 8,0–14,6 s | Amazon Spheres, siège de Seattle | Web | Wikimedia Commons |
| 3 | 14,6–21,2 s | Colis Amazon | Web | Wikimedia Commons |
| 4 | 21,2–27,8 s | Utilisateur piégé devant les menus | IA (style Enki Bilal) | — |
| 5 | 27,8–34,4 s | Siège de la FTC, Washington | Web | Wikimedia Commons |
| 6 | 34,4–41,0 s | Clic lumineux, résiliation réussie | IA (style Enki Bilal) | — |
| 7 | 41,0–50,5 s | Interface Prime Video | Web | Wikimedia Commons |

- Ken Burns alterné (zoom in/out), `fps=30` dans zoompan.
- Titre en overlay ffmpeg sur la scène 1 (fade in/out alpha).
- Badge « Source : Wikimedia Commons » en overlay ffmpeg sur les scènes 2, 3, 5, 7.
- Aucune source citée dans le script ni l'audio.

## Notes
- Dialogue du client converti en narration voix off unique ; contenu et ton respectés.
- Encodage par scène (anti-OOM 4K), concat `-c copy`, mux audio avec `-shortest`.
- Scène 7 : marge ~1 s ; queue audio vérifiée (silence ≤ −91 dB après 49,0 s).
- QC numérique : titre présent (142 157 px blancs, marge haute propre), badge présent (70 638 px sombres / 6 596 px blancs en zone).
