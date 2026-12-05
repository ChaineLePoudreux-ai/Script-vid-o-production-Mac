# PRODUCTION — Le réveillon de la cabane dans les Ardennes (1944)

## Livrables
- **Vidéo finale** : `video/REVEILLON_CABANE_ARDENNES_1944_9x16.mp4`
  - 2160×3840 (9:16), 30 fps, H.264 + AAC 160k, durée 39,82 s
- **Titre viral (20 mots, sans deux-points)** : `titre.txt`
  - « La Nuit de Noël 1944 où des soldats ennemis déposèrent leurs armes dans une cabane au cœur des Ardennes belges »
- **Script** : `script.txt` — 105 mots, français, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- **Voix off** : `audio/voixoff.mp3` — TTS fr-FR-HenriNeural, rate +6 %, 39,82 s

## Découpage scènes (horodaté)
| # | Heure | Image | Type | Source |
|---|-------|-------|------|--------|
| 1 | 0,0–8,0 s | Cabane isolée sous la neige, la nuit | IA (style Enki Bilal) | — |
| 2 | 8,0–13,0 s | Patrouille américaine dans la neige | Web | Wikimedia Commons |
| 3 | 13,0–18,0 s | Contrôle près de Monschau, 1944 | Web | Wikimedia Commons |
| 4 | 18,0–23,0 s | Sapin de Noël au front près de Monschau, 23 déc. 1944 | Web | Wikimedia Commons |
| 5 | 23,0–28,0 s | Repas de Noël partagé à la bougie | IA (style Enki Bilal) | — |
| 6 | 28,0–33,0 s | Départ ennemis à l'aube | IA (style Enki Bilal) | — |
| 7 | 33,0–40,2 s | Position américaine à St. Vith (la guerre reprend) | Web | Wikimedia Commons |

- Ken Burns alterné (zoom in/out), `fps=30` dans zoompan.
- Titre en overlay ffmpeg sur la scène 1 (fade in/out alpha).
- Badge « Source : Wikimedia Commons » en overlay ffmpeg sur les scènes 2, 3, 4, 7.
- Aucune source citée dans le script ni l'audio.

## Notes
- Encodage par scène (anti-OOM 4K), concat `-c copy`, mux audio avec `-shortest`.
- Scène 7 : marge ~0,4 s ; queue audio vérifiée (silence ≤ −91 dB après 39,3 s).
- QC numérique : titre présent (158 857 px blancs, marge haute propre), badge présent (70 403 px sombres / 6 718 px blancs en zone).
