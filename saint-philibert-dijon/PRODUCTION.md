# PRODUCTION — La découverte archéologique sous l'église Saint-Philibert de Dijon

## Livrables
- **Vidéo finale** : `video/SAINT_PHILIBERT_DIJON_CAVEAU_9x16.mp4`
  - 2160×3840 (9:16), 30 fps, H.264 + AAC 160k, durée 45,89 s
- **Titre viral (20 mots, sans deux-points)** : `titre.txt`
  - « Sous l'église Saint-Philibert de Dijon des ouvriers découvrent un escalier secret menant à un caveau funéraire scellé depuis quatre siècles »
- **Script** : `script.txt` — 130 mots, français, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- **Voix off** : `audio/voixoff.mp3` — TTS fr-FR-HenriNeural, rate +6 %, 45,89 s

## Découpage scènes (horodaté)
| # | Heure | Image | Type | Source |
|---|-------|-------|------|--------|
| 1 | 0,0–8,0 s | Escalier secret sous la crypte | IA (style Enki Bilal) | — |
| 2 | 8,0–14,2 s | Église Saint-Philibert de Dijon (extérieur) | Web | Wikimedia Commons |
| 3 | 14,2–20,4 s | Chantier, sol fissuré ouvert | IA (style Enki Bilal) | — |
| 4 | 20,4–26,6 s | Intérieur de Saint-Philibert | Web | Wikimedia Commons |
| 5 | 26,6–32,8 s | Caveau aux cercueils et linceuls | IA (style Enki Bilal) | — |
| 6 | 32,8–39,0 s | Mur en arête de poisson (opus spicatum, Tournus) | Web | Wikimedia Commons |
| 7 | 39,0–47,1 s | Sarcophage mérovingien bourguignon | Web | Wikimedia Commons |

- Ken Burns alterné (zoom in/out), `fps=30` dans zoompan.
- Titre en overlay ffmpeg sur la scène 1 (fade in/out alpha).
- Badge « Source : Wikimedia Commons » en overlay ffmpeg sur les scènes 2, 4, 6, 7.
- Aucune source citée dans le script ni l'audio.

## Notes
- Encodage par scène (anti-OOM 4K), concat `-c copy`, mux audio avec `-shortest`.
- Scène 7 : marge ~1,2 s ; queue audio vérifiée (silence ≤ −91 dB après 45,3 s).
- QC numérique : titre présent (145 797 px blancs, marge haute propre), badge présent (70 971 px sombres / 6 567 px blancs en zone).
- Sandbox réinitialisé en cours de production : edge-tts / imageio-ffmpeg / matplotlib réinstallés (§3 des instructions).
