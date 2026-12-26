<p align="right"><sub><a href="README.fr.md">Français</a></sub></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" alt="glime32" width="100%"></picture>

<p><a href="https://glime32.github.io/portfolio/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/porte-portfolio-dark.svg"><img src="assets/porte-portfolio-light.svg" alt="Portfolio" width="420"></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/porte-discord-dark.svg"><img src="assets/porte-discord-light.svg" alt="Discord: glime32" width="420"></picture></p>

I write Minecraft plugins, Linux tools, and from-scratch versions of programs I want to understand, like gzip, a SAT solver or a compiler. Mostly Rust, C, Java and Python.

I take commissions for Paper plugins: prices and a quote form are on my [portfolio](https://glime32.github.io/portfolio/), or write to `glime32` on Discord.

<br>

**[Astrolabe](https://github.com/glime32/astrolabe)** &nbsp;<sub>Java · Paper plugin</sub>

<a href="https://github.com/glime32/astrolabe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/astrolabe-dark.gif"><img src="assets/astrolabe-light.gif" alt="The Astrolabe /warp menu turning in game: info panel, dial, list of worlds" width="100%"></picture></a>

A /warp menu for Minecraft servers, drawn as a dial that turns. It is a plain chest screen: the title is a row of custom glyphs placed to the pixel, and the server builds its own resource pack, so players install nothing.

<br>

**[bot-coc](https://github.com/glime32/bot-coc)** &nbsp;<sub>Python · OpenCV · Android</sub>

<a href="https://github.com/glime32/bot-coc"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/bot-coc-dark.png"><img src="assets/bot-coc-light.png" alt="One frame of an attack as the bot marks it up: map edge, deploy line, spell spots, card bar" width="100%"></picture></a>

Plays Clash of Clans attacks on a real phone without a single hard-coded coordinate. It matches buttons on a live scrcpy stream, reads loot with digit images it cut out itself, and redraws a button's template by itself after a game update. Above, one attack frame as the bot marks it: the map edge it found, the dotted line where troops go, the spell spots and the card bar. A Java port runs on the phone alone.

<br>

**[cdcl-sat](https://github.com/glime32/cdcl-sat)** &nbsp;<sub>Rust · no dependencies</sub>

<a href="https://github.com/glime32/cdcl-sat"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cdcl-sat-dark.svg"><img src="assets/cdcl-sat-light.svg" alt="Share of satisfiable random 3-SAT formulas and median conflicts, by clauses per variable" width="100%"></picture></a>

A SAT solver with clause learning: watched literals, 1-UIP, VSIDS, LBD, Luby restarts. Above is its own run on random 3-SAT with 150 variables. Satisfiable formulas (the line) vanish near 4.26 clauses per variable, right where the solver needs the most conflicts (the dots).

<br>

**[bytebeat-jit](https://github.com/glime32/bytebeat-jit)** &nbsp;<sub>C · x86-64</sub>

<a href="https://github.com/glime32/bytebeat-jit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/bytebeat-jit-dark.png"><img src="assets/bytebeat-jit-light.png" alt="Eight seconds of a bytebeat formula, one dot per sample" width="100%"></picture></a>

Music from one line of arithmetic, compiled to x86-64 machine code at run time: 490 million samples per second, against 19 million for a tree walk. Above, eight seconds of `t*5&(t>>7)|t*3&(t*4>>10)`, one dot per sample.

<br>

**[degonfle](https://github.com/glime32/degonfle)** &nbsp;<sub>Rust · no dependencies</sub>

<a href="https://github.com/glime32/degonfle"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/degonfle-dark.svg"><img src="assets/degonfle-light.svg" alt="Output sizes of gzip and degonfle at levels 1, 6 and 9" width="100%"></picture></a>

gzip rewritten from RFC 1951 and 1952: LZ77 on hash chains, Huffman lengths by package-merge. gzip reads its files and it reads gzip's. On 7.7 MB of text it comes out smaller at every level.

<br>

**[battrack](https://github.com/glime32/battrack)** &nbsp;<sub>Rust · Linux</sub>

<a href="https://github.com/glime32/battrack"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/battrack-dark.svg"><img src="assets/battrack-light.svg" alt="Processes ranked by CPU time on battery, log scale" width="100%"></picture></a>

Shows what drains a Linux laptop, per app and per browser tab, without root. The daemon wakes once a minute and spends about 4 ms of CPU each time. Above: every process that used CPU on battery on my laptop, largest first.

<br>

### Games and the web

<p><a href="https://github.com/glime32/soiree"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-soiree-dark.svg"><img src="assets/p-soiree-light.svg" alt="soiree: party games, one phone each" width="276"></picture></a>
<a href="https://github.com/glime32/blindtest"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-blindtest-dark.svg"><img src="assets/p-blindtest-light.svg" alt="blindtest: music quiz with phones and a TV" width="276"></picture></a>
<a href="https://github.com/glime32/jukebox"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-jukebox-dark.svg"><img src="assets/p-jukebox-light.svg" alt="jukebox: everyone adds songs to the TV" width="276"></picture></a>
<a href="https://github.com/glime32/coc-alarmes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-coc-alarmes-dark.svg"><img src="assets/p-coc-alarmes-light.svg" alt="coc-alarmes: upgrade timers as phone alarms" width="276"></picture></a>
<a href="https://github.com/glime32/mc-recup-inventaire"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-mc-recup-inventaire-dark.svg"><img src="assets/p-mc-recup-inventaire-light.svg" alt="mc-recup-inventaire: a lost inventory, from a backup" width="276"></picture></a>
<a href="https://glime32.github.io/soiree/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/jouer-dark.svg"><img src="assets/jouer-light.svg" alt="play soiree: opens in your browser" width="276"></picture></a></p>

### More Paper plugins

<p><a href="https://github.com/glime32/vigie"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-vigie-dark.svg"><img src="assets/p-vigie-light.svg" alt="vigie: when new players leave, and why" width="276"></picture></a>
<a href="https://github.com/glime32/bolide"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-bolide-dark.svg"><img src="assets/p-bolide-light.svg" alt="bolide: a meteorite, a crater that heals" width="276"></picture></a>
<a href="https://github.com/glime32/podium"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-podium-dark.svg"><img src="assets/p-podium-light.svg" alt="podium: statues of the week's top three" width="276"></picture></a>
<a href="https://github.com/glime32/regain"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-regain-dark.svg"><img src="assets/p-regain-light.svg" alt="regain: land nobody built on grows back" width="276"></picture></a></p>

### Algorithms and simulations

<p><a href="https://github.com/glime32/pendule-chaos"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-pendule-chaos-dark.svg"><img src="assets/p-pendule-chaos-light.svg" alt="pendule-chaos: one double pendulum per pixel" width="276"></picture></a>
<a href="https://github.com/glime32/qr-a-la-main"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-qr-a-la-main-dark.svg"><img src="assets/p-qr-a-la-main-light.svg" alt="qr-a-la-main: QR codes, Reed-Solomon by hand" width="276"></picture></a>
<a href="https://github.com/glime32/lutece"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-lutece-dark.svg"><img src="assets/p-lutece-light.svg" alt="lutece: a compiler with French keywords" width="276"></picture></a>
<a href="https://github.com/glime32/pavages-dlx"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-pavages-dlx-dark.svg"><img src="assets/p-pavages-dlx-light.svg" alt="pavages-dlx: tilings with dancing links" width="276"></picture></a>
<a href="https://github.com/glime32/bombe-enigma"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-bombe-enigma-dark.svg"><img src="assets/p-bombe-enigma-light.svg" alt="bombe-enigma: Turing's bombe against Enigma" width="276"></picture></a>
<a href="https://github.com/glime32/spectrogramme-secret"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-spectrogramme-secret-dark.svg"><img src="assets/p-spectrogramme-secret-light.svg" alt="spectrogramme-secret: pictures hidden in sound" width="276"></picture></a>
<a href="https://github.com/glime32/circuit-spice"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-circuit-spice-dark.svg"><img src="assets/p-circuit-spice-light.svg" alt="circuit-spice: a circuit simulator in Python" width="276"></picture></a>
<a href="https://github.com/glime32/lambda-tromp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-lambda-tromp-dark.svg"><img src="assets/p-lambda-tromp-light.svg" alt="lambda-tromp: lambda calculus as diagrams" width="276"></picture></a>
<a href="https://github.com/glime32/sql-de-la-vie"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-sql-de-la-vie-dark.svg"><img src="assets/p-sql-de-la-vie-light.svg" alt="sql-de-la-vie: the Game of Life, all in SQL" width="276"></picture></a>
<a href="https://github.com/glime32/reaction-diffusion"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-reaction-diffusion-dark.svg"><img src="assets/p-reaction-diffusion-light.svg" alt="reaction-diffusion: Gray-Scott in the terminal" width="276"></picture></a></p>

### Linux laptop

<p><a href="https://github.com/glime32/kde-econome"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-kde-econome-dark.svg"><img src="assets/p-kde-econome-light.svg" alt="kde-econome: battery care for KDE Plasma" width="276"></picture></a>
<a href="https://github.com/glime32/palm-guard"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-palm-guard-dark.svg"><img src="assets/p-palm-guard-light.svg" alt="palm-guard: palm rejection for touchscreens" width="276"></picture></a>
<a href="https://github.com/glime32/kde-tablette-outils"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-kde-tablette-outils-dark.svg"><img src="assets/p-kde-tablette-outils-light.svg" alt="kde-tablette-outils: tablet mode for a 2-in-1" width="276"></picture></a>
<a href="https://github.com/glime32/luminosite-vive"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-luminosite-vive-dark.svg"><img src="assets/p-luminosite-vive-light.svg" alt="luminosite-vive: brightness keys without the lag" width="276"></picture></a>
<a href="https://github.com/glime32/capot-son"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-capot-son-dark.svg"><img src="assets/p-capot-son-light.svg" alt="capot-son: closing the lid mutes the sound" width="276"></picture></a>
<a href="https://github.com/glime32/webcam-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-webcam-kde-dark.svg"><img src="assets/p-webcam-kde-light.svg" alt="webcam-kde: a switch for the webcam" width="276"></picture></a>
<a href="https://github.com/glime32/casque-sony-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-casque-sony-kde-dark.svg"><img src="assets/p-casque-sony-kde-light.svg" alt="casque-sony-kde: controls for Sony headphones" width="276"></picture></a></p>

### Linux desktop

<p><a href="https://github.com/glime32/executer-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-executer-kde-dark.svg"><img src="assets/p-executer-kde-light.svg" alt="executer-kde: a Run box on Meta+R" width="276"></picture></a>
<a href="https://github.com/glime32/minuteurs-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-minuteurs-kde-dark.svg"><img src="assets/p-minuteurs-kde-light.svg" alt="minuteurs-kde: several named timers at once" width="276"></picture></a>
<a href="https://github.com/glime32/cloche-notifs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-cloche-notifs-dark.svg"><img src="assets/p-cloche-notifs-light.svg" alt="cloche-notifs: notification history, on disk" width="276"></picture></a>
<a href="https://github.com/glime32/dictee"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-dictee-dark.svg"><img src="assets/p-dictee-light.svg" alt="dictee: speak, and the text is pasted" width="276"></picture></a>
<a href="https://github.com/glime32/rnote-marge"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-rnote-marge-dark.svg"><img src="assets/p-rnote-marge-light.svg" alt="rnote-marge: Rnote with margins and a loupe" width="276"></picture></a>
<a href="https://github.com/glime32/amberol-petit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-amberol-petit-dark.svg"><img src="assets/p-amberol-petit-light.svg" alt="amberol-petit: a smaller Amberol music player" width="276"></picture></a>
<a href="https://github.com/glime32/tri-clips"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-tri-clips-dark.svg"><img src="assets/p-tri-clips-light.svg" alt="tri-clips: sorts game clips, one key each" width="276"></picture></a></p>

### Claude Code and long jobs

<p><a href="https://github.com/glime32/claude-launcher-kde"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-claude-launcher-kde-dark.svg"><img src="assets/p-claude-launcher-kde-light.svg" alt="claude-launcher-kde: conversations in the launcher" width="276"></picture></a>
<a href="https://github.com/glime32/claude-usage-plasma"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-claude-usage-plasma-dark.svg"><img src="assets/p-claude-usage-plasma-light.svg" alt="claude-usage-plasma: usage limits in the Plasma panel" width="276"></picture></a>
<a href="https://github.com/glime32/dodo"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-dodo-dark.svg"><img src="assets/p-dodo-light.svg" alt="dodo: PC off when Claude Code is done" width="276"></picture></a>
<a href="https://github.com/glime32/calculs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-calculs-dark.svg"><img src="assets/p-calculs-light.svg" alt="calculs: a queue for jobs on another PC" width="276"></picture></a>
<a href="https://github.com/glime32/journaux"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-journaux-dark.svg"><img src="assets/p-journaux-light.svg" alt="journaux: a bug compared with a normal run" width="276"></picture></a></p>

### Browser

<p><a href="https://github.com/glime32/nouvel-onglet-cours"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-nouvel-onglet-cours-dark.svg"><img src="assets/p-nouvel-onglet-cours-light.svg" alt="nouvel-onglet-cours: every Moodle course in a new tab" width="276"></picture></a>
<a href="https://github.com/glime32/pdf-moodle-restore"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-pdf-moodle-restore-dark.svg"><img src="assets/p-pdf-moodle-restore-light.svg" alt="pdf-moodle-restore: Moodle PDFs back after a restart" width="276"></picture></a>
<a href="https://github.com/glime32/stylus-magique"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-stylus-magique-dark.svg"><img src="assets/p-stylus-magique-light.svg" alt="stylus-magique: one dark theme for 278 sites" width="276"></picture></a>
<a href="https://github.com/glime32/fermer-pubs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-fermer-pubs-dark.svg"><img src="assets/p-fermer-pubs-light.svg" alt="fermer-pubs: closes tabs left by pop-up ads" width="276"></picture></a>
<a href="https://github.com/glime32/soundcloud-titanium"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-soundcloud-titanium-dark.svg"><img src="assets/p-soundcloud-titanium-light.svg" alt="soundcloud-titanium: real shuffle for SoundCloud" width="276"></picture></a>
<a href="https://github.com/glime32/helium-maison"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/p-helium-maison-dark.svg"><img src="assets/p-helium-maison-light.svg" alt="helium-maison: my changes to the Helium browser" width="276"></picture></a></p>
