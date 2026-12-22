# Production vidéo 9:16 — A400M Atlas : essais grand froid au Groenland

## Titre viral (20 mots, sans « : »)
L'A400M Atlas de l'armée de l'Air française se déploie au Groenland pour d'extrêmes essais grand froid face à l'Arctique militarisé

## Livrables
- `video/a400m-groenland_9x16.mp4` — 2160×3840, 30 fps, H.264 + AAC, durée 49,08 s (durée exacte de la voix off), ~29 Mo
- `audio/voixoff.mp3` — voix off fr-FR-HenriNeural (homme mature), débit +6 %
- `script.txt` — 130 mots, se termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- `titre.txt` — titre viral 20 mots exactement, aucun « : »
- `images/` — 4 visuels web (Wikimedia Commons) + 3 visuels IA (style Enki Bilal)

## Découpage des scènes (7 scènes, ~49 s)
| # | Timing | Visuel | Type | Source |
|---|--------|--------|------|--------|
| 1 | 0:00–0:07,0 | A400M Atlas français au sol (moteur TP400) + titre incrusté | Web | File:A400M (18868146989).jpg (Wikimedia Commons) |
| 2 | 0:07,0–0:14,1 | A400M en approche sur piste enneigée au crépuscule polaire | IA | Style Enki Bilal (composé localement) |
| 3 | 0:14,1–0:21,1 | Aéroport de Kangerlussuaq, Groenland | Web | File:Groenlandia Kangerlussuaq airport Buiobuione.jpg (Wikimedia Commons) |
| 4 | 0:21,1–0:28,2 | Mécaniciens sous l'aile par grand froid | IA | Style Enki Bilal (composé localement) |
| 5 | 0:28,2–0:35,2 | Opération de soutien logistique au Groenland | Web | File:Defense.gov photo essay 100728-D-1852B-432.jpg (Wikimedia Commons) |
| 6 | 0:35,2–0:42,2 | Chargement de fret de nuit sous aurores boréales | IA | Style Enki Bilal (composé localement) |
| 7 | 0:42,2–0:49,08 | A400M en survol à basse altitude | Web | File:A400M arrivée.jpg (Wikimedia Commons) |

## Notes
- Image client inaccessible (https://www.defense.gouv.fr/air/actualites/grand-froid-la400m-atlas-instruction-au-groenland renvoie 404) : remplacée par des visuels équivalents de Wikimedia Commons, comme prévu par le protocole.
- Badge « Source : Wikimedia Commons » incrusté en bas à droite sur les scènes web (1, 3, 5, 7), en overlay ffmpeg après zoompan.
- Ken Burns alterné (zoom avant/arrière) par scène, 30 fps, encodage par scène puis concat `-c copy`.
- L'outil de génération d'images IA n'était pas disponible dans cette session : les 3 visuels « IA » ont été composés localement (PIL) dans la palette Bilal (bleu-gris, ocre, ambre, grain de papier).
- Aucune source citée dans le script ou l'audio.
- QC numérique : badge présent (~8,4 k px sombres / ~1,4 k px blancs), titre présent (~9,8 k px blancs en tête), 211 frames/scène (241 dernière), 2160×3840, audio AAC complet (49,08 s), phrase finale audible jusqu'à la fin (volumedetect : max -3,9 dB sur les 4 dernières secondes).
