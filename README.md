<p align="right"><sub><a href="README.fr.md">Français</a></sub></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" alt="glime32" width="100%"></picture>

I write Minecraft plugins, Linux tools, and from-scratch versions of programs I want to understand, like gzip, a SAT solver or a compiler. Mostly Rust, C, Java and Python.

I take commissions for Paper plugins: [portfolio](https://glime32.github.io/portfolio/).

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

**Games and the web** &nbsp; [soiree](https://github.com/glime32/soiree), party games for a room full of phones ([play](https://glime32.github.io/soiree/)) · [coc-alarmes](https://github.com/glime32/coc-alarmes), upgrade timers turned into phone alarms · [mc-recup-inventaire](https://github.com/glime32/mc-recup-inventaire), a player's inventory back from a server backup

**More Paper plugins** &nbsp; [vigie](https://github.com/glime32/vigie), when new players leave your server, and why · [bolide](https://github.com/glime32/bolide), a meteorite with a core to mine and a crater that heals · [podium](https://github.com/glime32/podium), statues of the three best players of the week · [regain](https://github.com/glime32/regain), land players only flew over grows back

**Algorithms and simulations** &nbsp; [pendule-chaos](https://github.com/glime32/pendule-chaos), one double pendulum per pixel · [qr-a-la-main](https://github.com/glime32/qr-a-la-main), QR codes with Reed-Solomon by hand · [lutece](https://github.com/glime32/lutece), a language with French keywords, compiled to x86-64 · [pavages-dlx](https://github.com/glime32/pavages-dlx), Knuth's dancing links · [bombe-enigma](https://github.com/glime32/bombe-enigma), Turing's bombe · [spectrogramme-secret](https://github.com/glime32/spectrogramme-secret), pictures hidden in sound · [circuit-spice](https://github.com/glime32/circuit-spice) · [lambda-tromp](https://github.com/glime32/lambda-tromp) · [sql-de-la-vie](https://github.com/glime32/sql-de-la-vie) · [reaction-diffusion](https://github.com/glime32/reaction-diffusion)

**Linux desktop** &nbsp; [kde-econome](https://github.com/glime32/kde-econome), battery care for KDE Plasma · [palm-guard](https://github.com/glime32/palm-guard), palm rejection for touchscreens on Wayland · [kde-tablette-outils](https://github.com/glime32/kde-tablette-outils), tablet mode for a 2-in-1 · [executer-kde](https://github.com/glime32/executer-kde), a Run box on Meta+R · [minuteurs-kde](https://github.com/glime32/minuteurs-kde), named timers · [cloche-notifs](https://github.com/glime32/cloche-notifs), a notification history kept on disk · [casque-sony-kde](https://github.com/glime32/casque-sony-kde), pause and noise mode for Sony headphones · [webcam-kde](https://github.com/glime32/webcam-kde), a switch for the webcam · [luminosite-vive](https://github.com/glime32/luminosite-vive), faster brightness keys · [capot-son](https://github.com/glime32/capot-son), mutes the sound when the lid closes · [amberol-petit](https://github.com/glime32/amberol-petit), a smaller Amberol window · [dodo](https://github.com/glime32/dodo), shuts down when Claude Code is done · [claude-launcher-kde](https://github.com/glime32/claude-launcher-kde) · [claude-usage-plasma](https://github.com/glime32/claude-usage-plasma) · [dictee](https://github.com/glime32/dictee), dictated text pasted where you type · [tri-clips](https://github.com/glime32/tri-clips), game clips sorted one key at a time · [calculs](https://github.com/glime32/calculs), a queue for long jobs on a desktop PC · [journaux](https://github.com/glime32/journaux), a buggy moment compared with a normal one · [rnote-marge](https://github.com/glime32/rnote-marge), my version of Rnote, with a margin and a magnifier

**Browser** &nbsp; [nouvel-onglet-cours](https://github.com/glime32/nouvel-onglet-cours), a new-tab page with every Moodle course · [pdf-moodle-restore](https://github.com/glime32/pdf-moodle-restore) · [stylus-magique](https://github.com/glime32/stylus-magique), one dark theme for 278 sites · [fermer-pubs](https://github.com/glime32/fermer-pubs), closes the tabs left by blocked pop-ups · [soundcloud-titanium](https://github.com/glime32/soundcloud-titanium), real shuffle for SoundCloud on Android · [helium-maison](https://github.com/glime32/helium-maison), my changes to the Helium browser

<br>

<sub>[portfolio](https://glime32.github.io/portfolio/) · Discord glime32</sub>
