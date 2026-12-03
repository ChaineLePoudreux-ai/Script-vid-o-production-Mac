# INSTRUCTIONS DE PRODUCTION VIDÉO — ChaineLePoudreux-ai

> Document de référence à charger dans toute **nouvelle session**.
> Il décrit la demande type (« Runable »), l'environnement sandbox, le pipeline complet,
> la structure de dossiers, la livraison par URL de téléchargement direct et les pièges connus.
> Dernière mise à jour : après la production USV Ormuz (PR #17).

---

## 1. CONTEXTE ET CLIENT

- **Client** : chaîne française d'actualité vidéo **ChaineLePoudreux-ai**.
- **Compte GitHub** : `ChaineLePoudreux-ai`
- **Dépôt de production** : `ChaineLePoudreux-ai/Script-vid-o-production-Mac` (public)
  - URL : `https://github.com/ChaineLePoudreux-ai/Script-vid-o-production-Mac`
  - **Branche par défaut** : `vibe/bamex-video-80a42d` (⚠️ pas `main`)
- **Clone local sandbox** : `/workspace/github__ChaineLePoudreux-ai__Script-vid-o-production-Mac`
- **Répertoire de travail** : `/workspace/production/` (réutilisé, nettoyé à chaque nouvelle vidéo)

### Productions déjà livrées (références)
| Sujet | Dossier | Branche | PR |
|---|---|---|---|
| Laser ukrainien Blysk | `laser-blysk-geran/` | `vibe/blysk-laser-video-ce11cb` | #7 |
| Rafale cadence Dassault | `rafale-cadence-merignac/` | `vibe/rafale-video-ce11cb` | #11 |
| Dissuasion océanique SNLE/M51 | `snle-dissuasion-m51/` | `vibe/snle-video-ce11cb` | #13 |
| Poulet rôti concours 1948 | `poulet-concours-1948/` | `vibe/poulet-video-ce11cb` | #14 |
| IMC 26 « en surpoids » | `imc-surpoids-1990/` | `vibe/imc-video-ce11cb` | #16 |
| USV iranien mines Ormuz | `usv-ormuz-mines/` | `vibe/usv-ormuz-video-ce11cb` | #17 |

---

## 2. CAHIER DES CHARGES « RUNABLE » (demande type du client)

Pour chaque nouveau sujet, le client fournit un texte (collé ou fichier uploadé dans
`/mnt/vibefs/uploads/<id>/…`). Livrables attendus :

1. **Script reformulé** — réécriture **intégrale en français parfait**, **200 mots MAX**,
   contenu et ton respectés.
2. **Voix off** — voix **homme mature humaine française** (TTS).
3. **Visuels** — images web (**PRIORITÉ**, Wikimedia Commons) **OU** images IA
   (**style Enki Bilal**). Pour chaque image web : badge de source
   **« Source : Wikimedia Commons » en bas à droite de l'image**.
4. **Vidéo finale** — **un seul MP4 au format 9:16** (2160×3840, 30 fps).
5. **Titre viral** — **exactement 20 mots**, **SANS aucun « : »** dans le titre.
6. **INTERDICTION STRICTE de citer les sources** dans le script ou l'audio
   (les badges de crédit sur les images web sont la seule exception, voulue par le client).
7. **NE JAMAIS demander d'autorisation ni de validation du plan de production** —
   le client pré-valide tout à l'avance. Lancer la production immédiatement.
8. **L'audio doit se terminer par la phrase exacte** :
   « Abonnez-vous, c'est gratuit et ça informe gros ! »
   (l'écrire telle quelle à la fin du script pour que le TTS la prononce).
9. **LIVRAISON (règle actuelle, message 262a0865)** :
   > « prochaine production video je ne veux plus url dossier mais url de telechargement
   > direct de la vidéo ! OK ? »
   → Le **lien principal** à donner est une **URL de téléchargement direct du MP4**
   (`raw.githubusercontent.com`, voir §7). La PR draft devient une référence secondaire.

---

## 3. ENVIRONNEMENT SANDBOX (à réinstaller après chaque reset)

- Pas de root/sudo ; **`curl` est bloqué** (utiliser Python `urllib.request`) ; réseau OK.
- ~6 Go RAM, 5 cœurs → **l'encodage ffmpeg 4K en une seule passe fait un OOM kill**.
- Réinstallation :
  ```bash
  pip install edge-tts imageio-ffmpeg matplotlib
  FF=/home/appuser/.local/lib/python3.12/site-packages/imageio_ffmpeg/binaries/ffmpeg-linux-x86_64-v9.0.2
  FONT=$(python3 -c "import matplotlib; print(matplotlib.get_data_path())")/fonts/ttf/DejaVuSans.ttf
  FONTB=$(python3 -c "import matplotlib; print(matplotlib.get_data_path())")/fonts/ttf/DejaVuSans-Bold.ttf
  ```
- Clone du dépôt :
  ```bash
  gh repo clone ChaineLePoudreux-ai/Script-vid-o-production-Mac \
    /workspace/github__ChaineLePoudreux-ai__Script-vid-o-production-Mac -- --depth 1
  ```

---

## 4. PIPELINE — ÉTAPE PAR ÉTAPE

### 4.1 Lecture du sujet
- Fichiers uploadés : noms **NFD-normalisés** avec caractères spéciaux → lire par glob :
  `cat /mnt/vibefs/uploads/<id>/*<prefixe>*.txt` (jamais le chemin littéral).
- S'il y a une URL d'image client : souvent morte (404) → remplacer via recherche Commons (§4.3) et le documenter.

### 4.2 Script + titre
- Réécrire ≤ 200 mots, français parfait, ton respecté, **aucune mention de source**,
  terminer par : `Abonnez-vous, c'est gratuit et ça informe gros !` → `script.txt`.
- Titre viral : **20 mots exactement, aucun « : »** → `titre.txt` (compter les mots !).

### 4.3 Voix off (TTS)
```python
import asyncio, edge_tts
asyncio.run(edge_tts.Communicate(
    open('script.txt').read(), 'fr-FR-HenriNeural', rate='+6%'
).save('voixoff.mp3'))
```
- Mesurer la durée avec ffprobe ; la durée audio pilote le montage.

### 4.4 Images web — Wikimedia Commons (PRIORITÉ)
- Recherche API :
  `https://commons.wikimedia.org/w/api.php?action=query&list=search&srsearch=<q>&srnamespace=6&format=json`
- Récupération URL : `prop=imageinfo&iiprop=url|size&iiurlwidth=1600` → prendre `thumburl`.
- **User-Agent obligatoire** : `video-research/1.0 (contact sandbox)` —
  un UA de navigateur déclenche un bloc 429 « suspecté automatisé ».
- **Anti-429** : `time.sleep(20–25)` entre chaque appel, jusqu'à 5 retries avec `sleep(60)`.
- Largeurs de vignette autorisées uniquement (800/960/1280/1600 via API…), pas de largeur ad-hoc.
- Compter ~3–4 web + 3 IA (Bilal) par vidéo (7 scènes).

### 4.5 Images IA — style Enki Bilal
- Outil : `image_generation_generate_image` (Black Forest API), prompt seul, réponse = URL blob Azure à télécharger en urllib.
- Prompt anglais, terminer par : `cinematic vertical 9:16 composition, no text`.
- Descripteurs Bilal : `Enki Bilal style illustration, moody dystopian comic art, blue-grey palette with amber highlights, painterly textured brushwork`.
- Si rejet modération → reformuler (éviter combos violents), réessayer.

### 4.6 Construction des frames — `build6.py` (canonique)
- `SS=2`, `W,H = 2160, 3840`.
- `cover()` : recadrage centré LANCZOS ; `grade()` : Color 1.08, Contrast 1.10.
- `title_overlay()` : DejaVuSans-Bold 58*SS px, wrap à W−140*SS, bande dégradée alpha→215
  sur 90*SS lignes puis plate, texte blanc contour noir 2*SS px, 1ʳᵉ ligne y=60*SS,
  interligne 58*SS*1.25 → `frames/title.png` (RGBA).
- `badge_tile()` : PNG 2160×3840 transparent, rect arrondi (0,0,0,170) rayon 20,
  de (1262,3644) à (2100,3752), DejaVuSans 52 px, texte blanc 235
  **« Source : Wikimedia Commons »** → `frames/badge.png` (RGBA).
- Scènes propres (sans badge) : `frames/s1.png…s7.png` (une image source par scène).
- ⚠️ Badge et titre sont appliqués **en overlay ffmpeg APRÈS zoompan** (§4.7) :
  s'ils sont gravés dans l'image, le zoom Ken Burns les fait sortir du cadre.

### 4.7 Montage ffmpeg — encodage PAR SCÈNE (anti-OOM)
- `frames_scène = durée_scène × 30`, réparties sur 7 scènes ; scène 1 = titre + badge.
- Ken Burns alterné :
  - `ZF_IN="z='min(1+0.00057*on,1.16)'"` / `ZF_OUT="z='max(1.16-0.00073*on,1.0)'"`,
    communs : `:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=N:fps=30:s=2160x3840`.
  - ⚠️ **`fps=30` DOIT être DANS les options zoompan** (sinon sortie 25 fps → scènes
    allongées + troncature silencieuse par `-shortest`).
- Scène web (avec badge) :
  ```
  $FF -y -i frames/sN.png -i frames/badge.png -filter_complex \
    "[0:v]zoompan=$ZF,format=yuv420p,setsar=1[bg];[bg][1:v]overlay=0:0,format=yuv420p" \
    -c:v libx264 -preset veryfast -crf 20 -threads 2 sceneN.mp4
  ```
- Scène 1 (titre, `-loop 1 -t 8` obligatoire sur l'input titre pour que les fades alpha marchent) :
  ```
  [2:v]format=rgba,fade=t=in:st=0.4:d=0.5:alpha=1,fade=t=out:st=6.6:d=0.8:alpha=1[ttl];
  [bg][1:v]overlay=0:0[bgb];[bgb][ttl]overlay=0:0:eof_action=repeat,format=yuv420p
  ```
- Scène IA : zoompan seul.
- Concat puis mux audio :
  ```
  $FF -y -f concat -safe 0 -i cat.txt -c copy cat.mp4
  $FF -y -i cat.mp4 -i voixoff.mp3 -shortest -c:v copy -c:a aac -b:a 160k \
      -movflags +faststart <NOM>_9x16.mp4
  ```
- ⚠️ **`-shortest`** : donner à la **dernière scène +20..40 frames** de marge pour que ce
  soit la vidéo qui coupe, jamais la queue audio (vérifier la phrase finale avec
  `volumedetect` : silence moyen ≤ −90 dB après la fin de parole).

### 4.8 QC (source de vérité = mesures numériques, PAS `analyze_image`)
- ffprobe : durée ≈ audio, 2160×3840, 30 fps, audio aac.
- Compter les frames de chaque scène (`-f null -` + regex `frame=\s*(\d+)`).
- Badge (pleine résolution, zone x 1270–2094 / y 3650–3746) : ~7–8 k px sombres
  (<100,<100,<100) + ~700–800 px blancs (>200) = badge présent.
- Titre : pixels blancs présents dans les 500 premières lignes ; marge propre au-dessus.
- `analyze_image` se trompe souvent sur la présence de texte → ne s'en servir que pour
  lire le texte une fois la présence prouvée numériquement.

---

## 5. STRUCTURE DE DOSSIERS DANS LE DÉPÔT

```
<slug>/                          # ex. usv-ormuz-mines
├── PRODUCTION.md                # titre viral, livrables, découpage scènes horodaté (web/IA), notes
├── script.txt                   # script final (≤ 200 mots, phrase d'abonnement)
├── titre.txt                    # titre viral 20 mots sans ":"
├── audio/
│   └── voixoff.mp3
├── images/                      # 3–4 web *.jpg + 3 IA *.jpg
└── video/
    └── <NOM>_9x16.mp4           # livrable final
```

---

## 6. GIT / BRANCHES / PR

```bash
cd /workspace/github__ChaineLePoudreux-ai__Script-vid-o-production-Mac
git fetch origin '+refs/heads/*:refs/remotes/origin/*' --depth 1
git checkout -b vibe/<slug-court>-ce11cb origin/vibe/bamex-video-80a42d
# créer le dossier <slug>/ et copier les artefacts depuis /workspace/production/
git add -A
git commit -m "Production video 9x16 - <sujet sans accents>"
git push -u origin vibe/<slug-court>-ce11cb
```

PR draft (toujours title/body via fichiers + heredoc quoted, jamais inline) :
```bash
cat > /tmp/pr-title.txt <<'__PR_TITLE_ce11cb__'
<title>
__PR_TITLE_ce11cb__
cat > /tmp/pr-body.md <<'__PR_BODY_ce11cb__'
## Summary
- ...
## Verification
- ...
__PR_BODY_ce11cb__
gh pr create --repo ChaineLePoudreux-ai/Script-vid-o-production-Mac --draft \
  --head vibe/<slug-court>-ce11cb --title "$(cat /tmp/pr-title.txt)" --body-file /tmp/pr-body.md
```
- Les PR restent en **draft** (le client ne les merge pas via l'assistant) ; ne pas surveiller la CI sauf demande explicite.

---

## 7. LIVRAISON — URL DE TÉLÉCHARGEMENT DIRECT (règle en vigueur)

1. Le MP4 poussé sur la branche est servi en binaire direct par :
   ```
   https://raw.githubusercontent.com/ChaineLePoudreux-ai/Script-vid-o-production-Mac/<branche>/<slug>/video/<NOM>_9x16.mp4
   ```
   (redirection équivalente : `https://github.com/.../raw/<branche>/<slug>/video/<NOM>_9x16.mp4`).
2. **Vérifier l'URL AVANT de la donner** (requête Range en Python urllib) :
   attendu `HTTP 206`, `Content-Type: application/octet-stream` :
   ```python
   import urllib.request
   req = urllib.request.Request(url, headers={"Range": "bytes=0-1023", "User-Agent": "video-research/1.0"})
   r = urllib.request.urlopen(req, timeout=30); print(r.status, r.headers.get("Content-Type"))
   ```
3. **Format du message de livraison** :
   1. 🔗 URL de téléchargement direct du MP4 (en tête) ;
   2. lien PR draft en référence secondaire (fichiers script/images/PRODUCTION.md) ;
   3. mini-récap (durée, résolution, nb mots, titre).
4. ⚠️ `media.githubusercontent.com/media/...` a renvoyé 404 en test → utiliser
   **`raw.githubusercontent.com`**, confirmé fonctionnel (HTTP 206).

---

## 8. CHECKLIST DES PIÈGES CONNUS

- [ ] Sandbox reset → réinstaller edge-tts / imageio-ffmpeg / matplotlib (§3).
- [ ] `curl` bloqué → Python urllib partout.
- [ ] Wikimedia : UA `video-research/1.0`, sleeps 20–25 s, retries 60 s ; largeurs de thumb standard.
- [ ] ffmpeg 4K une passe = OOM → toujours encodage par scène + concat `-c copy`.
- [ ] `fps=30` DANS zoompan (défaut 25 fps sinon).
- [ ] Badge/titre en overlay ffmpeg APRÈS zoompan (jamais gravés dans les frames).
- [ ] Input titre : `-loop 1 -t 8` (sinon fades alpha invisibles, PTS=0).
- [ ] Dernière scène : +20–40 frames de marge (protection queue audio vs `-shortest`).
- [ ] QC numérique (pixels), pas `analyze_image`.
- [ ] Titre : 20 mots exacts, aucun « : ». Script : ≤ 200 mots, phrase finale exacte.
- [ ] Aucune source citée dans script/audio ; badge « Source : Wikimedia Commons » sur scènes web.
- [ ] Livraison : URL `raw.githubusercontent.com` du MP4 en tête, vérifiée en HTTP 206.
