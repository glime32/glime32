<p align="right"><sub><a href="README.md">English</a></sub></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" alt="glime32" width="100%"></picture>

J'écris des plugins Minecraft, des outils Linux, et des versions faites de zéro des programmes que je veux comprendre : gzip, un solveur SAT, un compilateur. Surtout en Rust, C, Java et Python.

Je fais des plugins Paper sur commande : [portfolio](https://glime32.github.io/portfolio/).

<br>

**[Astrolabe](https://github.com/glime32/astrolabe)** &nbsp;<sub>Java · plugin Paper</sub>

<a href="https://github.com/glime32/astrolabe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/astrolabe-dark.gif"><img src="assets/astrolabe-light.gif" alt="Le menu /warp d'Astrolabe qui tourne en jeu : panneau d'infos, cadran, liste des mondes" width="100%"></picture></a>

Un menu /warp pour serveurs Minecraft, dessiné comme un cadran qui tourne. C'est un simple coffre : son titre est une rangée de caractères sur mesure placés au pixel près, et le serveur fabrique lui-même son pack de textures, donc les joueurs n'installent rien.

<br>

**[bot-coc](https://github.com/glime32/bot-coc)** &nbsp;<sub>Python · OpenCV · Android</sub>

<a href="https://github.com/glime32/bot-coc"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/bot-coc-dark.png"><img src="assets/bot-coc-light.png" alt="Une image d'attaque annotée par le bot : bord de la carte, ligne de pose, places des sorts, barre des cartes" width="100%"></picture></a>

Joue des attaques de Clash of Clans sur un vrai téléphone, sans aucune coordonnée écrite en dur. Il reconnaît les boutons dans le flux vidéo de scrcpy, lit le butin avec des images de chiffres qu'il a découpées lui-même, et refait seul l'image d'un bouton quand une mise à jour du jeu le change. Ci-dessus, une image d'attaque telle que le bot l'annote : le bord de la carte qu'il a trouvé, la ligne en pointillé où vont les troupes, les places des sorts et la barre des cartes. Une version en Java tourne sur le téléphone tout seul.

<br>

**[cdcl-sat](https://github.com/glime32/cdcl-sat)** &nbsp;<sub>Rust · sans dépendance</sub>

<a href="https://github.com/glime32/cdcl-sat"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cdcl-sat-dark.svg"><img src="assets/cdcl-sat-light.svg" alt="Part de formules 3-SAT satisfiables et conflits médians, selon le nombre de clauses par variable" width="100%"></picture></a>

Un solveur SAT à apprentissage de clauses : littéraux surveillés, 1-UIP, VSIDS, LBD, redémarrages de Luby. Ci-dessus, sa propre sortie sur du 3-SAT aléatoire à 150 variables : les formules satisfiables (le trait) disparaissent vers 4,26 clauses par variable, là où il lui faut le plus de conflits (les points).

<br>

**[bytebeat-jit](https://github.com/glime32/bytebeat-jit)** &nbsp;<sub>C · x86-64</sub>

<a href="https://github.com/glime32/bytebeat-jit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/bytebeat-jit-dark.png"><img src="assets/bytebeat-jit-light.png" alt="Huit secondes d'une formule bytebeat, un point par échantillon" width="100%"></picture></a>

De la musique avec une seule ligne de calcul, compilée en code machine x86-64 pendant l'exécution : 490 millions d'échantillons par seconde, contre 19 millions en parcourant l'arbre. Ci-dessus, huit secondes de `t*5&(t>>7)|t*3&(t*4>>10)`, un point par échantillon.

<br>

**[degonfle](https://github.com/glime32/degonfle)** &nbsp;<sub>Rust · sans dépendance</sub>

<a href="https://github.com/glime32/degonfle"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/degonfle-dark.svg"><img src="assets/degonfle-light.svg" alt="Tailles de sortie de gzip et degonfle aux niveaux 1, 6 et 9" width="100%"></picture></a>

gzip réécrit d'après les RFC 1951 et 1952 : LZ77 sur chaînes de hachage, longueurs de Huffman par package-merge. gzip lit ses fichiers et il lit ceux de gzip. Sur 7,7 Mo de texte, il fait plus petit à chaque niveau.

<br>

**[battrack](https://github.com/glime32/battrack)** &nbsp;<sub>Rust · Linux</sub>

<a href="https://github.com/glime32/battrack"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/battrack-dark.svg"><img src="assets/battrack-light.svg" alt="Processus classés par temps CPU sur batterie, échelle logarithmique" width="100%"></picture></a>

Montre ce qui vide la batterie d'un portable Linux, appli par appli et onglet par onglet, sans root. Le démon se réveille une fois par minute et prend environ 4 ms de processeur à chaque fois. Ci-dessus : chaque processus qui a tourné sur batterie sur mon portable, du plus gourmand au moins gourmand.

<br>

**Jeux et web** &nbsp; [soiree](https://github.com/glime32/soiree), jeux d'ambiance pour une salle pleine de téléphones ([jouer](https://glime32.github.io/soiree/)) · [coc-alarmes](https://github.com/glime32/coc-alarmes), fins d'améliorations changées en alarmes · [mc-recup-inventaire](https://github.com/glime32/mc-recup-inventaire), l'inventaire d'un joueur repris dans une sauvegarde de serveur

**D'autres plugins Paper** &nbsp; [vigie](https://github.com/glime32/vigie), quand les nouveaux joueurs quittent un serveur, et pourquoi · [bolide](https://github.com/glime32/bolide), une météorite avec un noyau à miner et un cratère qui se rebouche · [podium](https://github.com/glime32/podium), les statues des trois meilleurs joueurs de la semaine · [regain](https://github.com/glime32/regain), les coins survolés d'un monde qui repoussent

**Algorithmes et simulations** &nbsp; [pendule-chaos](https://github.com/glime32/pendule-chaos), un double pendule par pixel · [qr-a-la-main](https://github.com/glime32/qr-a-la-main), des QR codes avec Reed-Solomon fait main · [lutece](https://github.com/glime32/lutece), un langage aux mots-clés français, compilé en x86-64 · [pavages-dlx](https://github.com/glime32/pavages-dlx), les liens dansants de Knuth · [bombe-enigma](https://github.com/glime32/bombe-enigma), la bombe de Turing · [spectrogramme-secret](https://github.com/glime32/spectrogramme-secret), des images cachées dans le son · [circuit-spice](https://github.com/glime32/circuit-spice) · [lambda-tromp](https://github.com/glime32/lambda-tromp) · [sql-de-la-vie](https://github.com/glime32/sql-de-la-vie) · [reaction-diffusion](https://github.com/glime32/reaction-diffusion)

**Bureau Linux** &nbsp; [kde-econome](https://github.com/glime32/kde-econome), la batterie ménagée sous KDE Plasma · [palm-guard](https://github.com/glime32/palm-guard), rejet de paume pour écran tactile sous Wayland · [kde-tablette-outils](https://github.com/glime32/kde-tablette-outils), mode tablette pour un 2-en-1 · [executer-kde](https://github.com/glime32/executer-kde), une barre Exécuter sur Meta+R · [minuteurs-kde](https://github.com/glime32/minuteurs-kde), des minuteurs avec un titre · [cloche-notifs](https://github.com/glime32/cloche-notifs), l'historique des notifications gardé sur le disque · [casque-sony-kde](https://github.com/glime32/casque-sony-kde), pause et mode du bruit d'un casque Sony · [webcam-kde](https://github.com/glime32/webcam-kde), un interrupteur pour la webcam · [luminosite-vive](https://github.com/glime32/luminosite-vive), des touches de luminosité plus rapides · [capot-son](https://github.com/glime32/capot-son), coupe le son quand le capot se ferme · [amberol-petit](https://github.com/glime32/amberol-petit), Amberol en plus petit · [dodo](https://github.com/glime32/dodo), éteint le PC quand Claude Code a fini · [claude-launcher-kde](https://github.com/glime32/claude-launcher-kde) · [claude-usage-plasma](https://github.com/glime32/claude-usage-plasma) · [dictee](https://github.com/glime32/dictee), le texte dicté collé où l'on écrit · [tri-clips](https://github.com/glime32/tri-clips), des clips de jeu triés à une touche · [calculs](https://github.com/glime32/calculs), une file pour les longs calculs d'un PC fixe · [journaux](https://github.com/glime32/journaux), un moment de bug comparé à un moment normal · [rnote-marge](https://github.com/glime32/rnote-marge), ma version de Rnote, avec une marge et une loupe

**Navigateur** &nbsp; [nouvel-onglet-cours](https://github.com/glime32/nouvel-onglet-cours), un nouvel onglet avec chaque cours Moodle · [pdf-moodle-restore](https://github.com/glime32/pdf-moodle-restore) · [stylus-magique](https://github.com/glime32/stylus-magique), un seul thème sombre pour 278 sites · [fermer-pubs](https://github.com/glime32/fermer-pubs), ferme les onglets laissés par les pop-up bloqués · [soundcloud-titanium](https://github.com/glime32/soundcloud-titanium), un vrai aléatoire pour SoundCloud sur Android · [helium-maison](https://github.com/glime32/helium-maison), mes changements pour le navigateur Helium

<br>

<sub>[portfolio](https://glime32.github.io/portfolio/) · Discord glime32</sub>
