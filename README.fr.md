<p align="right"><sub><a href="README.md">English</a></sub></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" alt="glime32" width="100%"></picture>

<p><a href="https://glime32.github.io/portfolio/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/porte-portfolio-fr-dark.svg"><img src="assets/porte-portfolio-fr-light.svg" alt="Portfolio" width="420"></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/porte-discord-dark.svg"><img src="assets/porte-discord-light.svg" alt="Discord: glime32" width="420"></picture></p>

J'écris des plugins Minecraft, des outils Linux, et des versions faites de zéro des programmes que je veux comprendre : gzip, un solveur SAT, un compilateur. Surtout en Rust, C, Java et Python.

Je fais des plugins Paper sur commande : les prix et le formulaire de devis sont sur mon [portfolio](https://glime32.github.io/portfolio/), ou écris à `glime32` sur Discord.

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

### Jeux et web

<p><a href="https://github.com/glime32/soiree"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-soiree-fr-dark.svg"><img src="assets/p-soiree-fr-light.svg" alt="soiree: jeux de soirée sur téléphones" width="276"></picture></a>
<a href="https://github.com/glime32/blindtest"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-blindtest-fr-dark.svg"><img src="assets/p-blindtest-fr-light.svg" alt="blindtest: quiz musical, télé et téléphones" width="276"></picture></a>
<a href="https://github.com/glime32/jukebox"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-jukebox-fr-dark.svg"><img src="assets/p-jukebox-fr-light.svg" alt="jukebox: chacun ajoute ses morceaux" width="276"></picture></a>
<a href="https://github.com/glime32/coc-alarmes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-coc-alarmes-fr-dark.svg"><img src="assets/p-coc-alarmes-fr-light.svg" alt="coc-alarmes: des alarmes pour Clash of Clans" width="276"></picture></a>
<a href="https://github.com/glime32/mc-recup-inventaire"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-mc-recup-inventaire-fr-dark.svg"><img src="assets/p-mc-recup-inventaire-fr-light.svg" alt="mc-recup-inventaire: l'inventaire d'une sauvegarde" width="276"></picture></a>
<a href="https://glime32.github.io/soiree/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/jouer-fr-dark.svg"><img src="assets/jouer-fr-light.svg" alt="jouer à soiree: s'ouvre dans le navigateur" width="276"></picture></a></p>

### D'autres plugins Paper

<p><a href="https://github.com/glime32/vigie"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-vigie-fr-dark.svg"><img src="assets/p-vigie-fr-light.svg" alt="vigie: quand les nouveaux partent" width="276"></picture></a>
<a href="https://github.com/glime32/bolide"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-bolide-fr-dark.svg"><img src="assets/p-bolide-fr-light.svg" alt="bolide: une météorite et son cratère" width="276"></picture></a>
<a href="https://github.com/glime32/podium"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-podium-fr-dark.svg"><img src="assets/p-podium-fr-light.svg" alt="podium: les trois meilleurs, en statues" width="276"></picture></a>
<a href="https://github.com/glime32/regain"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-regain-fr-dark.svg"><img src="assets/p-regain-fr-light.svg" alt="regain: les terres non bâties repoussent" width="276"></picture></a></p>

### Algorithmes et simulations

<p><a href="https://github.com/glime32/pendule-chaos"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-pendule-chaos-fr-dark.svg"><img src="assets/p-pendule-chaos-fr-light.svg" alt="pendule-chaos: un double pendule par pixel" width="276"></picture></a>
<a href="https://github.com/glime32/qr-a-la-main"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-qr-a-la-main-fr-dark.svg"><img src="assets/p-qr-a-la-main-fr-light.svg" alt="qr-a-la-main: des QR codes faits main" width="276"></picture></a>
<a href="https://github.com/glime32/lutece"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-lutece-fr-dark.svg"><img src="assets/p-lutece-fr-light.svg" alt="lutece: un langage aux mots français" width="276"></picture></a>
<a href="https://github.com/glime32/pavages-dlx"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-pavages-dlx-fr-dark.svg"><img src="assets/p-pavages-dlx-fr-light.svg" alt="pavages-dlx: pavages par liens dansants" width="276"></picture></a>
<a href="https://github.com/glime32/bombe-enigma"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-bombe-enigma-fr-dark.svg"><img src="assets/p-bombe-enigma-fr-light.svg" alt="bombe-enigma: la bombe de Turing contre Enigma" width="276"></picture></a>
<a href="https://github.com/glime32/spectrogramme-secret"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-spectrogramme-secret-fr-dark.svg"><img src="assets/p-spectrogramme-secret-fr-light.svg" alt="spectrogramme-secret: des images cachées dans le son" width="276"></picture></a>
<a href="https://github.com/glime32/circuit-spice"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-circuit-spice-fr-dark.svg"><img src="assets/p-circuit-spice-fr-light.svg" alt="circuit-spice: un simulateur de circuits" width="276"></picture></a>
<a href="https://github.com/glime32/lambda-tromp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-lambda-tromp-fr-dark.svg"><img src="assets/p-lambda-tromp-fr-light.svg" alt="lambda-tromp: le lambda-calcul en diagrammes" width="276"></picture></a>
<a href="https://github.com/glime32/sql-de-la-vie"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-sql-de-la-vie-fr-dark.svg"><img src="assets/p-sql-de-la-vie-fr-light.svg" alt="sql-de-la-vie: le jeu de la vie, tout en SQL" width="276"></picture></a>
<a href="https://github.com/glime32/reaction-diffusion"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-reaction-diffusion-fr-dark.svg"><img src="assets/p-reaction-diffusion-fr-light.svg" alt="reaction-diffusion: Gray-Scott dans le terminal" width="276"></picture></a></p>

### PC portable sous Linux

<p><a href="https://github.com/glime32/kde-econome"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-kde-econome-fr-dark.svg"><img src="assets/p-kde-econome-fr-light.svg" alt="kde-econome: batterie ménagée sous Plasma" width="276"></picture></a>
<a href="https://github.com/glime32/palm-guard"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-palm-guard-fr-dark.svg"><img src="assets/p-palm-guard-fr-light.svg" alt="palm-guard: la paume ignorée par l'écran" width="276"></picture></a>
<a href="https://github.com/glime32/kde-tablette-outils"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-kde-tablette-outils-fr-dark.svg"><img src="assets/p-kde-tablette-outils-fr-light.svg" alt="kde-tablette-outils: mode tablette pour un 2-en-1" width="276"></picture></a>
<a href="https://github.com/glime32/luminosite-vive"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-luminosite-vive-fr-dark.svg"><img src="assets/p-luminosite-vive-fr-light.svg" alt="luminosite-vive: touches de luminosité sans lag" width="276"></picture></a>
<a href="https://github.com/glime32/capot-son"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-capot-son-fr-dark.svg"><img src="assets/p-capot-son-fr-light.svg" alt="capot-son: capot fermé, son coupé" width="276"></picture></a>
<a href="https://github.com/glime32/webcam-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-webcam-kde-fr-dark.svg"><img src="assets/p-webcam-kde-fr-light.svg" alt="webcam-kde: un interrupteur pour la webcam" width="276"></picture></a>
<a href="https://github.com/glime32/casque-sony-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-casque-sony-kde-fr-dark.svg"><img src="assets/p-casque-sony-kde-fr-light.svg" alt="casque-sony-kde: réglages pour casques Sony" width="276"></picture></a></p>

### Bureau Linux

<p><a href="https://github.com/glime32/executer-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-executer-kde-fr-dark.svg"><img src="assets/p-executer-kde-fr-light.svg" alt="executer-kde: une barre Exécuter sur Meta+R" width="276"></picture></a>
<a href="https://github.com/glime32/minuteurs-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-minuteurs-kde-fr-dark.svg"><img src="assets/p-minuteurs-kde-fr-light.svg" alt="minuteurs-kde: plusieurs minuteurs nommés" width="276"></picture></a>
<a href="https://github.com/glime32/cloche-notifs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-cloche-notifs-fr-dark.svg"><img src="assets/p-cloche-notifs-fr-light.svg" alt="cloche-notifs: les notifications passées" width="276"></picture></a>
<a href="https://github.com/glime32/dictee"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-dictee-fr-dark.svg"><img src="assets/p-dictee-fr-light.svg" alt="dictee: tu parles, le texte se colle" width="276"></picture></a>
<a href="https://github.com/glime32/rnote-marge"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-rnote-marge-fr-dark.svg"><img src="assets/p-rnote-marge-fr-light.svg" alt="rnote-marge: Rnote avec marge et loupe" width="276"></picture></a>
<a href="https://github.com/glime32/amberol-petit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-amberol-petit-fr-dark.svg"><img src="assets/p-amberol-petit-fr-light.svg" alt="amberol-petit: le lecteur Amberol en petit" width="276"></picture></a>
<a href="https://github.com/glime32/tri-clips"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-tri-clips-fr-dark.svg"><img src="assets/p-tri-clips-fr-light.svg" alt="tri-clips: clips de jeu triés à une touche" width="276"></picture></a></p>

### Claude Code et longs calculs

<p><a href="https://github.com/glime32/claude-launcher-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-claude-launcher-kde-fr-dark.svg"><img src="assets/p-claude-launcher-kde-fr-light.svg" alt="claude-launcher-kde: les conversations dans KDE" width="276"></picture></a>
<a href="https://github.com/glime32/claude-usage-plasma"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-claude-usage-plasma-fr-dark.svg"><img src="assets/p-claude-usage-plasma-fr-light.svg" alt="claude-usage-plasma: les limites dans la barre KDE" width="276"></picture></a>
<a href="https://github.com/glime32/dodo"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-dodo-fr-dark.svg"><img src="assets/p-dodo-fr-light.svg" alt="dodo: éteint le PC quand Claude finit" width="276"></picture></a>
<a href="https://github.com/glime32/calculs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-calculs-fr-dark.svg"><img src="assets/p-calculs-fr-light.svg" alt="calculs: une file de calculs à distance" width="276"></picture></a>
<a href="https://github.com/glime32/journaux"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-journaux-fr-dark.svg"><img src="assets/p-journaux-fr-light.svg" alt="journaux: un bug face à un moment normal" width="276"></picture></a></p>

### Navigateur

<p><a href="https://github.com/glime32/nouvel-onglet-cours"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-nouvel-onglet-cours-fr-dark.svg"><img src="assets/p-nouvel-onglet-cours-fr-light.svg" alt="nouvel-onglet-cours: les cours Moodle dans un onglet" width="276"></picture></a>
<a href="https://github.com/glime32/pdf-moodle-restore"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-pdf-moodle-restore-fr-dark.svg"><img src="assets/p-pdf-moodle-restore-fr-light.svg" alt="pdf-moodle-restore: les PDF Moodle rouverts seuls" width="276"></picture></a>
<a href="https://github.com/glime32/stylus-magique"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-stylus-magique-fr-dark.svg"><img src="assets/p-stylus-magique-fr-light.svg" alt="stylus-magique: un thème sombre pour 278 sites" width="276"></picture></a>
<a href="https://github.com/glime32/fermer-pubs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-fermer-pubs-fr-dark.svg"><img src="assets/p-fermer-pubs-fr-light.svg" alt="fermer-pubs: ferme les onglets des pubs" width="276"></picture></a>
<a href="https://github.com/glime32/soundcloud-titanium"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-soundcloud-titanium-fr-dark.svg"><img src="assets/p-soundcloud-titanium-fr-light.svg" alt="soundcloud-titanium: vrai aléatoire sur SoundCloud" width="276"></picture></a>
<a href="https://github.com/glime32/helium-maison"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-helium-maison-fr-dark.svg"><img src="assets/p-helium-maison-fr-light.svg" alt="helium-maison: mes changements pour Helium" width="276"></picture></a></p>
