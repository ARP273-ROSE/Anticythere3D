# Anticythere3D — journal

## 1.4.3 — 2026-12-28

- Mises à jour bloquées sur certains Windows : un vieux certificat périmé du magasin de Windows faisait échouer la recherche, et l'application se disait « à jour ». Les certificats périmés sont écartés, des racines de secours sont livrées avec l'application (la vérification reste toujours active), et un échec s'affiche « Impossible de vérifier », avec un bouton vers la page de téléchargement. Si ton ancienne version ne propose rien, installe celle-ci une fois à la main.
- Rapports d'incident plus justes : un vrai plantage n'est plus passé sous silence, la mise en veille de l'ordinateur n'est plus prise pour un gel, et les rapports restés en attente sont envoyés au lieu d'être effacés.
- Updates blocked on some Windows PCs: an old expired certificate in the Windows store made the check fail, and the application reported it was “up to date”. Expired certificates are now set aside, backup roots ship with the application (verification always stays on), and a failure says “Could not check”, with a button to the download page. If your old version offers nothing, install this one once by hand.
- More accurate incident reports: a real crash is no longer left out, the computer going to sleep is no longer taken for a freeze, and reports left waiting are sent instead of being erased.

## 1.4.2 — 2026-11-24

- Sécurité : Python embarqué 3.14.10 (la 3.12.10 ne recevait plus de correctifs de sécurité sous Windows) ; l'interpréteur téléchargé à la construction est vérifié par son empreinte SHA-256. Rapports d'incident : plus de faux avertissement « vigie sans battement » au démarrage.
- Security: bundled Python 3.14.10 (3.12.10 no longer received security fixes on Windows); the interpreter downloaded at build time is checked against its SHA-256. Incident reports: no more false “watchdog without heartbeat” warning at start-up.

## 1.4.1 — 2026-11-18

- **Mises à jour signées** : chaque version publie un manifeste (numéro de version et empreinte SHA-256 de chaque archive) signé par une clé Ed25519 qui n'est pas sur GitHub. L'application n'installe plus une mise à jour que si son archive figure dans un manifeste signé par cette clé : un accès GitHub volé ne peut plus pousser de code sur les postes installés. Vérification en Python pur (`signature_maj.py`).
- Mise à jour : l'adresse atteinte après les redirections est vérifiée elle aussi.
- Kit commun reposé à son niveau courant.

## 1.4.0 — 2026-10-14 — standard du kit commun

Remise au niveau du gabarit `_kit_windows` (posé par
`poser_le_kit.py --multiplateforme --confidentialite`, aucune copie modifiée à
la main : `tests/test_kit.py` compare octet par octet).

### Kit commun
- `updater.py` : contrôle d'intégrité par la taille annoncée et `SHA256SUMS`,
  sans plafond de taille ; cascade TLS commune (`reporting.ouvrir_url`).
- `build_unix.py` du gabarit : plus aucune valeur en dur (icônes, noms et
  descriptions FR/EN de l'entrée de menu, catégories, `.icns`) — tout vient de
  `kit.json` ; lanceur qui suit les liens symboliques ; Python « stripped ».
- Workflow `release.yml` du gabarit : essais `tests_ci` sous Xvfb avant toute
  publication, journal technique obligatoire (`## X.Y.Z` ici), `SHA256SUMS`,
  copies à nom stable des `.dmg` et `.tar.gz` (liens `latest/download`).
- Archive de mise à jour : `docs/` n'est plus copié en entier (12 Mo de
  captures et de fichiers Sage) — règle `copies` : manuels, logo, icônes.
  Rapports, réglages, traces et journal d'erreur dans `fichiers_proteges`.
- 🔴 La trace d'un crash natif était perdue : `faulthandler` ouvrait
  `_crash_natif.log` en écriture (donc le vidait) AVANT que
  `relever_crash_natif` ne le lise. Ordre inversé ; test sur l'arbre syntaxique.

### Interface
- Menu Aide du kit (`kit_aide.py`, commun à MountMonitor, CinéThèque,
  BiblioThèque) : manuel PDF (F1), mises à jour, signalement, case d'accord.
  Le code maison équivalent de `mainwindow.py` et `run.py` est retiré (≈ 270
  lignes), avec ses clés de traduction.
- Style FIGÉ (`anticythere/style.py` + `interface_kit.appliquer_style`) :
  Fusion, palette complète dans les trois groupes, police Source Sans 3
  embarquée, feuille de style ; parchemin, bleu de nuit et bronze du logo.
  Les bandeaux « Face avant / Face arrière » du tableau suivaient la palette
  du système (texte illisible sur thème clair) : couleurs imposées.
- Boîte de fichiers Qt complète sous Linux (exports SVG/PDF/PNG/CSV, dossier
  STL), avec barre latérale.
- 🔴 « Recentrer » ne recentrait pas après un roulis ou la vue arrière : en
  mode quaternion, `setCameraPosition(elevation, azimuth)` de pyqtgraph garde le
  roulis courant. `look_at` pose la rotation entière ; test [G12].

### Logo, manuels
- Logo : `docs/logo.svg` devient la SOURCE UNIQUE ; `anticythere/logo.py` ne
  dessine plus rien, il rend le SVG (icône de fenêtre, PNG 16→1024, `.ico`,
  `.icns` assemblé sans iconutil, « À propos », page de garde des manuels).
- Manuels LaTeX au format maison, `docs/src/` : `manuel-fr.pdf` et un vrai
  `manuel-en.pdf` complet (17 p. chacun) au lieu du manuel français avec guide
  anglais en annexe ; captures réelles dans chaque langue (`docs/captures.py`,
  Xvfb, date fixe : éclipse du 12/08/2026, dossier personnel fictif).
- `run.py --check` vérifie aussi style, menu Aide, logo et manuels : la CI
  l'exécute avec l'interpréteur de chaque paquet construit.

## 2026-10-14 — arbre o, tenon-fente, manuel (v1.3.1)

### Arbre o à travers i1
- Cause : l'implantation (optimisation SageMath) n'interdisait les
  traversées que sur la portée PROPRE des arbres. Prolongé jusqu'au cadran
  callippique (étage 11 → dos), l'arbre o passait à 22,08 mm de i, alors
  que i1 (60 dents, étage 16) a un rayon de tête de 31 mm. Aucun ordre des
  étages ne peut l'éviter : o et i vont tous deux jusqu'au dos et portent
  chacun une roue de 31 mm.
- Correctif : o est une feuille du train (il n'engrène que p2). Il tourne
  sur son cercle d'entraxe autour de p (36 mm, exact à 0,03 µm) jusqu'à
  165°, du côté de la spirale métonique : (13,6707 ; 41,0575), à 50,4 mm de
  i. Fidèle à l'original sur ce point : le cadran callippique dans la moitié
  haute (métonique), celui de l'exeligmos dans la moitié basse (Saros). Ni
  arbre coaxial creux (o et i ne sont pas coaxiaux), ni arbre coudé.
- Le train callippique (n2/p1, o1/p2) passe derrière e3/e4 (étages 12-13) :
  sinon o traversait le porte-satellite e3 et e4, roues à bras qui TOURNENT.
  L'ancienne exception « une roue à bras laisse passer les arbres » est
  supprimée : plus aucun arbre ne traverse une roue, à bras ou non, sauf
  ceux qu'elle porte.
- Vérification exacte : `anticythere_arbre_o.sage` (sage/03_anticythere).

### Tenon-fente qui balayait b et l
- Trouvé par le test étendu : k1/k2 tournent avec e3 sur un cercle de
  50 mm autour de e et passaient à 18 mm de l'arbre b, 21,5 mm de l, aux
  étages 5-6 que ces arbres traversent. L'ancien test ne regardait que la
  position de départ du porte-satellite (et un arbre k/K immobile).
- Correctif : e6/k2 à l'étage 8, e5/k1 à l'étage 9, juste devant e3 (10),
  qui les porte ; l'arbre k est prolongé jusqu'à e3 (`MOUNTED_ON`), K tenu
  par une potence non dessinée. Les tubes coaxiaux de e s'emboîtent
  (e2-e5 : 4-9 ⊃ e1-e6 : 5-8 ; e3-e4 : 10-11). Toujours 16 étages.

### Test [14] étendu
- Arbres sur leur longueur DESSINÉE (`arbor_span`, prolongée jusqu'aux
  cadrans), 6 éclatements × 76 angles du porte-satellite, k/K en orbite,
  aucune exception pour les roues à bras ; recouvrements dans un même plan ;
  emboîtement des tubes de e. Sur l'ancienne géométrie il échoue :
  `[('b','k1'), ('b','k2'), ('l','k1'), ('l','k2'), ('o','e3'), ('o','e4'),
  ('o','i1')]`. [G10] vérifie que les arbres affichés ont cette position et
  cette longueur.

### Manuel
- `docs/Manuel.pdf` : 10 → 15 pages. Paquets Windows/macOS/Linux, mise à
  jour automatique, rapports d'incident, emplacement des données ; manivelle
  à la souris (main au survol, 48/223 d'année = 78,6 jours, vectoriel) ;
  molette, clic droit glissé, double-clic ; éclatement ; palette des sept
  trains avec codes et légende ; correctif de l'arbre o (figure) ; guide
  anglais réécrit. Captures refaites sous Xvfb.
- Manuel intégré (F1) : gestes de souris et renvoi au PDF.

## 2026-10-14 — manivelle à la souris, éclatement refait, palette, macOS et Linux (v1.3.0)

Retours d'usage : « on ne peut pas tourner la molette graphique » ;
« l'éclatement des étages ne marche pas : les engrenages se rentrent dedans et
changent de position » ; « les couleurs entre les différents types
d'engrenages ne sont pas assez distinctes ». Demandé aussi : tout bilingue,
et les mêmes paquets macOS / Linux que MountMonitor.

### Manivelle saisie à la souris
- 3D : lancer de rayon sous la souris contre la poignée et le bras (7 mm),
  complété d'une zone de 22 px autour de la poignée projetée ; l'angle est
  celui de la souris autour de l'axe de a1, mesuré dans le plan de la
  poignée (à l'écran si ce plan est vu par la tranche). Un tour de poignée =
  48/223 de tour de b1 = 78,6 jours, en sens contraire. La manivelle 3D
  tourne désormais avec a1 (elle était figée) et reste visible sans
  l'enveloppe. Hors de la poignée, glisser fait toujours tourner la vue.
- Vectoriel : la manivelle est dessinée sur a1 et se saisit de même ; le
  repère scène → écran est partagé entre le dessin et la souris.
- Le bouton rond suit la machine quelle que soit la commande utilisée.
- Molette : celle de pyqtgraph lisait d'abord l'axe HORIZONTAL et ne bornait
  rien ; zoom borné, clic droit glissé = déplacer (l'aide l'annonçait, la 3D
  ne le faisait pas), double-clic = recentrer.

### Éclatement
- Cause : `z += explode·(étage − 8,5)·6` alors que `level_z` DÉCROÎT avec
  l'étage. Les deux pentes s'annulaient vers 57 % (les 16 plans confondus),
  puis l'ordre s'inversait.
- Désormais le pas entre étages passe de 3,4 à 15,4 mm : le fond reste en
  place, la pile s'étire le long des arbres, la façade (cadrans, Cosmos,
  aiguilles, manivelle) avance avec l'étage 1, les flancs du coffret
  s'étirent, les arbres s'allongent. Aucune roue ne bouge dans son plan.
- Les bouts d'arbre dépassaient de 3 mm alors que deux étages ne sont séparés
  que de 0,8 mm : c dans d2, n dans m1. Ramenés à 0,6 mm (croissant avec
  l'éclatement, toujours sous le jeu).
- Grisé en rendu vectoriel : l'éclatement est dans l'axe de visée.
- Test [14] : positions dans le plan inchangées (33 roues × 6 valeurs × 4
  angles du porte-satellite), ordre conservé, monotonie, aucune collision de
  cylindres englobants entre étages, aucun arbre à travers une roue pleine.
  Test [G10] : mêmes contrôles sur les matrices réellement affichées.
- Reste connu, antérieur : l'arbre o, prolongé jusqu'au cadran callippique,
  traverse i1 (étage 16) ; le test ne vérifie que la portée propre des arbres.

### Palette
- Sept teintes choisies par optimisation (`anticythere/palette.py` :
  CIEDE2000, contraste WCAG, simulation Machado 2009) : orange (entrée), bleu
  (Lune), rouge sang (tenon-fente), bleu-vert (métonique), kaki
  (callippique), framboise (Saros), lilas (exeligmos).
- Mesures : ΔE00 ≥ 27,7 entre tous en vision normale ; ≥ 19,8 (deutan) et
  ≥ 19,3 (protan) entre trains voisins, ≥ 12,3 entre tous ; tritan ≥ 12,1 ;
  contraste ≥ 3,0:1 sur le parchemin. Test [15].
- Éclairage 3D maison : le shader « shaded » de pyqtgraph ne donnait que 20 %
  de lumière aux faces tournées vers l'observateur — toutes les roues vues de
  face sortaient presque noires, quelle que soit la palette.
- Légende des couleurs dans le panneau de commandes, dans le rendu
  vectoriel et ses exports, et dans le manuel intégré.

### Bilinguisme
- Démarrage dans la langue du système (Qt `uiLanguages`, sinon variables
  d'environnement, sinon langue d'affichage Windows) ; le choix du menu est
  retenu. Messages de démarrage (bootstrap), message de plantage, bilan STL,
  aide (raccourcis, mathématiques, manuel) passés par `tr()`. Traductions Qt
  chargées (qtbase_fr) : boutons standard et sélecteurs de fichiers en
  français. 218 clés.
- Test [10] étendu : analyse syntaxique de tous les modules à la recherche
  d'appels Qt d'affichage recevant une chaîne littérale (témoin inclus).
  Test [G11] : 231 textes visibles en anglais, aucun français, et
  l'inverse.

### macOS et Linux
- `build_unix.py` (repris de MountMonitor, correction du 13/10 incluse dès
  le départ) : CPython autonome (python-build-standalone) + `app/`, bundle
  `.app` avec icône sous macOS, dossier + `.desktop` + `installer.sh` sans
  sudo sous Linux. La construction vérifie que `updater.REPO` est renseigné
  et que `updater.is_packaged()` reconnaît le paquet.
- `updater.py` / `reporting.py` alignés sur MountMonitor : paquet reconnu
  par `python/bin/python3`, bit d'exécution restauré après extraction,
  mémoire macOS lue par sysctl, notes de version dans la langue de
  l'interface.
- `run.py` : données hors du dossier d'installation sur les trois systèmes
  (`%LOCALAPPDATA%`, `~/Library/Application Support`, `~/.local/share`).
- `libpython` débarrassé de ses symboles de débogage (219 Mo → paquet Linux
  de 178 Mo).
- Workflow `release.yml` (remplace `release-windows.yml`) : Windows, macOS
  arm64 et x86_64, Linux x86_64 et arm64, puis une seule Release FR/EN.
  `build.yml` lance aussi les tests d'interface sous Xvfb.
- Paquet Linux construit et installé pour de vrai dans `anticythere-dev`
  (`installer.sh` dans un HOME vierge) : démarre, interface en anglais avec
  `LANG=en_US`, données dans `~/.local/share/Anticythere3D`.

## 2026-10-09 — dépôt neutre

Retrait des mentions personnelles ; éditeur de l'installeur = ARP273-ROSE ;
garde-fou `tests/test_confidentialite.py` (fichiers, PDF, PNG, binaires) exécuté par la CI.

## 2026-09-27 — kit Windows : installeur, mise à jour et rapports d'incident (v1.2.0)

Demande : « le même système d'installation que MusicOthèque, même
système de mise à jour et même report auto d'erreur que MusicOthèque et
Perce-Neige ».

### Livré
- Les 5 fichiers du kit (`reporting.py`, `updater.py`, `build_package.py`,
  `installer.iss`, `.github/workflows/release-windows.yml`) reposés à jour
  depuis `_kit_windows` (ils dataient du 21/09 : lien permanent
  `Anticythere3D-Setup.exe`, contrôles statiques, nettoyage à l'installation).
- **Mise à jour** : l'ancien `anticythere/updater.py` (remplacement d'un
  exécutable PyInstaller) est supprimé ; `mainwindow.py` utilise l'updater du
  kit (archive ZIP déballée dans `app/`, puis redémarrage), vérification
  silencieuse 3 s après l'ouverture quand le programme est installé, page de
  téléchargement proposée depuis les sources.
- **Rapports** : accord demandé au premier lancement (`run.py`), case
  « Envoyer les rapports d'incident automatiquement » et « Signaler un
  problème… » dans le menu Aide, verrou `Anticythere3DEnCours` pour
  l'installeur. Plantage, crash natif et gel étaient déjà remontés.
- CI : `build.yml` ne fait plus que les tests ; la release Windows est
  construite par le gabarit du kit sur chaque tag `v*`. Plus d'exécutable
  PyInstaller (Linux : `python run.py`).
- 25 clés i18n ajoutées (FR/EN) ; test `[12]` réécrit pour l'updater du kit ;
  suite complète au vert + test de fumée hors écran (menu, accord, signal de
  mise à jour).
- Historique git réécrit le même jour : deux commits du 29/07 étaient signés
  d'une identité qui n'aurait pas dû apparaître.


## 2026-07-29 — création du simulateur

Demande : programme complet, GUI, vue 3D, enveloppe amovible,
mécanisme qui fonctionne, explications, report des cadrans, bilingue,
multiplateforme, README + aide + tooltips bilingues, tout vérifié sous SageMath.

### Livré
- Moteur cinématique en fractions exactes (`kinematics.py`) — rapports identiques
  à ceux calculés sous SageMath.
- Astronomie de référence (`astro.py`), **validée contre skyfield** :
  erreur < 0,015° sur le Soleil et < 0,04° sur la Lune entre 1900 et 2050.
- Implantation des 15 arbres par optimisation sous contraintes (SageMath+scipy) :
  17 entraxes exacts au micron, aucune collision, 277 × 257 mm.
- Géométrie 3D paramétrique : dents triangulaires (antiques) ou développante,
  roues à bras pour b1/e3/e4, spirales métonique et Saros.
- Interface PyQt6 + pyqtgraph/OpenGL, repli 2D automatique sans OpenGL.
- 115 clés i18n × 2 langues, aucune manquante ; tooltips partout.
- 10 séries de tests headless : **toutes passent**.

### Environnement de test
Conteneur Docker `anticythere-dev` (python:3.12-slim + PyQt6, pyqtgraph,
PyOpenGL, numpy, skyfield, xvfb). Tests et captures :
`docker exec -w /chemin/vers/Anticythere3D anticythere-dev \
  xvfb-run -a python tests/test_mechanism.py`

### Limites assumées (à améliorer si besoin)
- Les cadrans 3D sont schématiques : pas de graduations gravées, pas de
  glyphes d'éclipse dessinés (la prédiction, elle, est calculée).
- Les planètes sont calculées et affichées en valeurs, mais pas modélisées
  en 3D : le palier 2 retenu pour la fabrication ne les comporte pas.
- Les petites roues sont visuellement noyées sous b1 et e3 — c'est la réalité
  de la machine ; utiliser « Mettre en évidence » et « Éclatement ».
- Testé sous Linux (xvfb). Windows et macOS non testés faute de machine.

## 2026-07-29 (suite) — fond clair et rendu vectoriel

Demande : « ça peut pas être sur fond clair les engrenages et en
vectoriel pour éviter pixels ? »

- **Palette claire** : fond parchemin `#F5F0E6`, couleurs des sous-ensembles
  reprises en teintes soutenues (bronze, argent bleuté, brique, bleu, vert,
  prune, bleu-violet) pour rester lisibles sur clair. La 3D et le vectoriel
  partagent la même palette (`layout.COLORS`, `layout.BACKGROUND`).
- **Antialiasing 8×** (MSAA) sur la vue 3D : `QSurfaceFormat.setSamples(8)`
  dans `run.py`, **avant** la création de `QApplication` — sinon sans effet.
  Réglable par `--samples`.
- **Nouveau module `view2d.py`** : rendu vectoriel QPainter avec les dentures
  réelles, molette = zoom, glisser = déplacer, faces avant/arrière/toutes,
  et **export SVG et PDF A3**. Vérifié : le SVG ne contient aucune image
  bitmap (103 polygones + chemins), le PDF est produit par Qt en A3.
- Ce module remplace aussi l'ancien repli 2D rudimentaire quand OpenGL manque.
- **Bug corrigé** : les roues à bras (b1, e3, e4) étaient dessinées en
  remplissant leur évidement avec la couleur de fond — ce disque opaque
  effaçait toutes les roues situées dessous. Remplacé par une différence de
  `QPainterPath` (jante ajourée réelle), puis union des bras et du moyeu.
- Case à cocher « Noms des roues » ajoutée (le drapeau existait sans UI).

## 2026-07-29 (suite) — navigation libre, machine fermée, auto-installation

Demandes : « on doit pouvoir zoomer dézoomer et tourner le truc dans
tous les sens », « la machine fermée complète avec ses cadrans et manettes
fidèle et un bouton pour enlever l'enveloppe », « le programme doit être
capable d'installer tout seul tout ce dont il a besoin y compris la 3D ».

### Navigation
- Caméra 3D en **quaternion** (`GLViewWidget(rotationMethod="quaternion")`) :
  la rotation n'est plus bornée à ±90° d'élévation, on peut passer au-dessus
  du pôle et retourner complètement la machine. En mode 'euler' (défaut de
  pyqtgraph) c'était impossible.
- Méthodes communes aux deux vues : `zoom()`, `rotate()`, `roll()`,
  `reset_view()` — donc les mêmes boutons pilotent la 3D et le vectoriel.
- Groupe **Navigation** dans l'UI : zoom ±, croix de rotation, roulis,
  recentrer, rotation automatique.
- Raccourcis : flèches, Page ↑↓, +/−, R, Espace, Maj pour un pas plus grand.
- Vectoriel : molette = zoom, glisser = déplacer, clic droit = pivoter,
  Ctrl+molette = pivoter, double-clic = recentrer.

### Machine fermée
- Coffret de bois (4 flancs + fond), façade de bronze pleine, cadran gravé
  avec l'anneau du zodiaque (72 traits, 12 longs) et l'anneau calendaire de
  365 jours, spirales métonique et Saros gravées au dos, **manivelle** coudée
  sortant du flanc dans l'axe de a1, bille de phase lunaire.
- Boîtier recentré sur `CASE_CX = 24` : l'emprise réelle va de x = −112 (b1)
  à x = +160 (manivelle), le centre n'est donc pas l'arbre b.
- `LEVEL_PITCH` ramené de 4,5 à 3,4 mm : la machine était trop épaisse pour
  ressembler à l'original.
- **Bug corrigé** : les aiguilles flottaient hors du coffret — leur maillage
  était créé à une hauteur z, *puis* re-translaté à cette même hauteur par
  `set_pointers`, donc décalé deux fois. Maillages désormais créés à plat.

### Auto-installation
- `anticythere/bootstrap.py`, sans aucune dépendance : détecte les modules
  manquants, les installe avec pip (`--user` hors venv), rend visible le
  site-packages utilisateur puis **relance le programme une fois** si les
  paquets fraîchement installés ne sont pas encore importables.
- Vérifié depuis un conteneur `python:3.12-slim` **vierge** : les quatre
  paquets s'installent et `has_3d` passe à True dans la foulée.
- `qt_can_start()` : teste dans un **sous-processus isolé** que Qt démarre
  vraiment. Sous Linux, l'absence des bibliothèques xcb ne lève pas
  d'exception — elle tue le processus. Le test évite le crash et affiche la
  commande apt/dnf/pacman exacte. Un premier essai en `QT_QPA_PLATFORM=offscreen`
  passait à côté du problème : offscreen n'utilise pas xcb.

### Documentation et publication
- `docs/Manuel.tex` → `docs/Manuel.pdf` : 9 pages, bilingue FR/EN, illustré
  des captures réelles. Temporaires LaTeX supprimés.
- README refondu (auto-installation, navigation, rendu vectoriel).
- Dépôt publié : **https://github.com/ARP273-ROSE/Anticythere3D** (privé).

## 2026-07-29 (nuit) — STL, build automatique, cadrans gravés

### Export STL
Un fichier par roue, jeu d'impression et alésage appliqués, nomenclature CSV.
Les 33 maillages sont étanches. **Trois bugs de géométrie réels**, tous
attrapés par les tests :
1. le jeu d'impression *ajoutait* de la matière (orientation du contour non
   mesurée) ;
2. le profil en développante faisait *grossir* la dent vers le sommet, et les
   grandes roues avaient un contour auto-intersecté — le flanc partait du
   cercle de base au lieu du creux, et le recalage angulaire ne se faisait pas
   sur le cercle primitif ;
3. l'offset par bissectrice ne reculait la pointe de dent que de
   `c/2·cos(θ/2)` → compensation d'onglet ajoutée (recul mesuré : 0,152 mm
   pour 0,150 demandé).

### Build et mise à jour
`.github/workflows/build.yml` : tests, puis PyInstaller sur Windows et Linux,
puis publication de la Release sur tag `v*`. **Release v1.0.0 en ligne**,
`Anticythere3D-windows.exe` (54 Mo) et `Anticythere3D-linux` (91 Mo).
`updater.py` interroge l'API, choisit le binaire de la plateforme, télécharge
et remplace (script différé sous Windows, où un exe en cours ne peut pas
s'écraser lui-même).

### Cadrans gravés
`dialface.py` — un seul code de dessin sert de texture 3D **et** de rendu
vectoriel. Face avant : douze signes en grec, mois égyptiens, lettres-index du
parapegma, 360 divisions. Face arrière : spirale métonique (5 tours, 235
cases), spirale du Saros (4 tours, 223 cases), cadrans des Jeux, de Callippe
et de l'exeligmos. Palette éclaircie.
Piège résolu : pour la face arrière, ni rotation ni échelle négative ne
corrigent le miroir — un plan retourné reste retourné. Il faut miroiter
l'image elle-même.

## 2026-07-29 (audit complet)

Demande : audit complet (maths sous SageMath, perf, sécu,
anti-freeze, multiplateforme, bilinguisme), miroir du dos, et vérification
du système de mise à jour.

### Miroir du dos — RÉSOLU
Cause : GLImageItem transpose l'image en interne avant l'envoi à OpenGL
(vu dans son code source). Remplacé par `texquad.TexturedQuadItem`, un quad
à coordonnées UV explicites. Piège de pyqtgraph ≥ 0.13 : le pipeline fixe ne
reçoit plus les matrices, il faut pousser soi-même la MVP (sinon le quad
remplit l'écran). Formule de placement revalidée sous Sage pour le nouveau
pipeline : Y = cy + span·(1/2 − fy).

### Audit mathématique (docs/anticythere_audit.sage) — 9 sections
Rapports, chaînes d'animation, tenon-fente (formule du code = géométrie
exacte à 2·10⁻¹⁷ près), calage, limites d'éclipses, zodiaque/phases, jour
julien (cas de référence Meeus), cadrans, offset d'onglet STL.
**1 vrai bug trouvé** : à exactement 1 Saros, (1/3 % 1)·3 = 0,999… en
flottant → le cadran de l'exeligmos affichait « +0 h » au lieu de « +8 h »,
pile à la frontière la plus utilisée. Corrigé (epsilon d'1,7 s), testé.

### Performance / anti-freeze
refresh() : 0,5 ms par tick (budget 33 ms) — rien à faire.
Export STL (704 ms) déplacé dans un fil séparé. next_eclipses (46 ms)
conservé sous curseur d'attente.

### Sécurité
TLS vérifié (create_default_context), aucun eval/exec/shell=True.
Durcissement : le téléchargement de mise à jour refuse toute URL hors des
releases du dépôt et du CDN GitHub (`is_trusted_url`).

### Multiplateforme / bilinguisme
Chemins : trois `rsplit("/")` cassants sous Windows remplacés par os.path.
**Bug trouvé** : les cadrans gravés ne suivaient pas la bascule de langue
(dial_lang jamais mis à jour). Corrigé + régénération des textures.
6 widgets sans tooltip corrigés. Nouveau `tests/test_gui.py` (16 contrôles) :
tooltips exhaustifs dans les deux langues, bascule complète, mise en page,
navigation éclipse, exports SVG/PDF sans bitmap.

### Mise à jour vérifiée de bout en bout
Détection (0.9.0 → 1.0.0), refus d'URL étrangère, téléchargement réel du
binaire (91 Mo, progression), remplacement avec sauvegarde .old, relance.

---

## 2026-07-29 — Cadran arrière : encombrement et inscriptions

Deux défauts signalés en usage — « des cadrans grands et petits qui se
superposent, et sur les cadrans à spirale il n'y a aucune indication ».
Les deux étaient réels, et l'audit géométrique
(`anticythere_cadrans2.sage`) en a trouvé deux autres.

### 1. Cadrans qui se chevauchent — mesuré, pas estimé

| Paire | distance | somme des rayons | verdict |
|---|---|---|---|
| callippique / exeligmos | 22,08 mm | 25,00 mm | **chevauchement 2,92 mm** |
| Saros / Jeux | 58,58 mm | 59,25 mm | **chevauchement 0,67 mm** |

Le callippique et l'exeligmos sont portés par les arbres `o` et `i`, distants
de 22,08 mm seulement : leurs **centres sont gelés**, seul le rayon est
libre. Ramenés à 9,9 et 9,2 mm (3 mm de jeu). Le cadran des Jeux, lui, n'a
pas d'arbre : il est libre, et rejoint la zone réellement vide de la plaque,
côté grande roue (`GAMES_CENTER = (-70, 0)`).

Le titre du Saros a suivi : écrit au-dessus de sa spirale, il tombait dans la
métonique — il ne reste que 7,75 mm entre les deux. Il passe dessous.

### 2. La texture ne couvrait pas la plaque

`BACK_DIAL_SPAN` valait 300 mm pour un boîtier de **338 × 272,5 mm** : la
plaque était rognée de 19 mm à gauche et à droite. La constante se calcule
maintenant à partir du boîtier.

### 3. Le cadran arrière était en miroir dans la vue vectorielle

Trouvé en vérifiant le rendu 2D : les spirales partaient à 139 mm de leurs
aiguilles. `paint_back_dial` inverse les x — correct pour la texture 3D,
qu'on regarde par derrière, faux pour la vue vectorielle qui ne retourne pas
la scène. Le miroir devient un paramètre explicite (`mirrored`), et la vue 2D
passe `False`. La 3D est inchangée.

### 4. Les spirales n'avaient aucune inscription

Elles n'avaient que leurs traits de séparation. Elles portent maintenant :

* **Métonique** — le numéro d'année en chiffres grecs (Α…ΙΘ) en gras au début
  de chacune des 19 années, trait renforcé, et les **mois corinthiens**
  abrégés sur le tour extérieur, seul endroit où ils tiennent (une case fait
  6,7 mm). Les 7 années embolismiques sortent du critère (12k) mod 19 < 7, et
  la somme retombe sur 235 mois pile.
* **Saros** — les glyphes **Η** (Ἥλιος, Soleil) et **Σ** (Σελήνη, Lune) dans
  les cases d'éclipse. ⚠️ **Reconstitué, pas copié** : le motif est *calculé*
  par le module `astro` — syzygie proche d'un nœud, le critère même que la
  machine mécanise — sur les 223 mois d'un Saros. 48 cases solaires, 32
  lunaires ; un peu plus que les glyphes gravés, les limites retenues
  incluant des éclipses rasantes que le graveur n'a pas notées.

Deux pièges de rendu au passage : la taille de police doit venir de la
**largeur d'arc réelle** de la case (r·dθ), pas de la largeur du couloir —
sinon le texte déborde sur les cases voisines ; et la ligne gravée passe au
**milieu** du couloir, donc écrire au rayon exact de la spirale, c'est écrire
sur le trait.

`tests/test_gui.py` gagne une section [G6] qui verrouille les quatre points.
