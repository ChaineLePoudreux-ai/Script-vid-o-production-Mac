# Production — Les pets des femmes puent plus que ceux des hommes ? (#science)

## Livrables
- Script reformulé : 130 mots (max 130), français parfait, narration unique (monologue du texte client restructuré), termine par « Abonnez-vous, c'est gratuit et ça informe gros ! »
- Voix off : fr-FR-HenriNeural, rate +6 % — 46,39 s
- Titre viral : 20 mots, sans deux-points
- MP4 final : 9:16, 2160×3840, 30 fps, 46,39 s, ~29 Mo

## Visuels
- 4 images IA (Enki Bilal style) : laboratoire 1998 (s1, avec titre), renifleurs d'échantillons (s5), intestins stylisés (s6), bol de haricots (s7)
- 3 images Wikimedia Commons (badge « Source : Wikimedia Commons » en bas à droite) :
  - s2 : File:E coli at 10000x, original.jpg (bactéries intestinales)
  - s3 : File:Rotten egg - Flickr - Stiller Beobachter.jpg (œuf pourri / sulfure d'hydrogène)
  - s4 : File:Phaseolus vulgaris white beans, witte boon.jpg (haricots)

## Note (bascule IA)
L'API de recherche CirrusSearch de Wikimedia Commons a renvoyé `cirrussearch-too-busy-error` de façon persistante
(8 retries × 90 s) pour la requête « human digestive system diagram ». La scène s6 a donc été basculée en image
IA Enki Bilal conformément au plan de secours. Les 3 autres requêtes ont abouti après retries.

## QC
- ffprobe : 2160×3840, 30 fps, h264 + aac, durée 46,39 s (coupe -shortest sur l'audio)
- Titre : bandeau dégradé + texte blanc centré, lisible et complet (vérification visuelle), marge haute propre (0 px blanc lignes 0–100)
- Badge : tuile sombre + texte lisible (zoom vérifié visuellement)
- Fin d'audio : −76 dB (silence, pas de coupure de parole)
