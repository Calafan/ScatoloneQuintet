# Pedine (Tokens)

Creare una o più pedine (token) creatura, o trasformare in creature ciò che c'è in campo: magie, incantesimi,
equipaggiamenti, planeswalker, saghe. Cosa entra e cosa no: [ontologia](https://github.com/Calafan/ScatoloneDownloader/blob/main/docs/ontology/Tokens.md). Le regole che
valgono per tutte le carte sono nel [README](README.md).

## Principi

- Una pedina 1/1 da sola vale 1. Una carta sale di un punto con un bonus vero, come l'istantaneo (Raise the Alarm).
  Su due 1/1 a 2 mana non bastano la rapidità (Rally at the Hornburg) né il volo, se entrano tappati e in due colori
  (Shadow Summoning). A tre pedine per 3 mana il voto dipende dal vincolo di colore (Hop to It, Distract the Guards).
- "Equip {2} è molto peggio di equip {1}": un equipaggiamento che crea un 1/1 e si sposta per {1} vale 3, con equip
  {2} vale 1 (Ancestral Blade, Citizen's Crowbar), salvo che dia il volo.

## Istantanei

| carte | voto | esempi |
|---|---|---|
| due pedine 1/1 a 2 mana: "è instant" | 2 | Raise the Alarm |
| tutte le terre di tutti diventano 2/2 fino a fine turno, a 3 mana: "il trucco istantaneo non segue 'simmetrico = 1'" | 4 | Natural Affinity |
| previene i danni da combattimento a te e crea pedine 2/1 volanti: "nebbia + attacco che vince praticamente" | 5 | Inkshield |
| una pedina 1/1 alla volta, ma torna in mano e ogni pedina aiuta a pagare la successiva | 3 | Sprout Swarm |
| nebbia a 3 mana che lascia un ragno 1/2 per ogni attaccante | 3 | Arachnogenesis |
| due pedine 1/1 volanti a 3 mana | 1 | Midnight Haunting |
| una pedina 1/1 volante a 1 mana, che esilia anche una carta da un cimitero | 1 | Beckon Apparition |
| un 2/2 a 1 mana, ma serve una creatura in un cimitero | 1 | Vile Rebirth |
| due 4/4 volanti a 7 mana, con una terra sul retro che può entrare stappata | 3 | Emeria's Call // Emeria, Shattered Skyclave |
| due pedine 1/1 a 3 mana, anche in istantaneo | 1 | Master's Call |
| copia di una tua creatura che deve già essere in campo | 1 | Cackling Counterpart, Fated Infatuation |
| un 5/5 con travolgere a 4 mana, anche in due colori | 4 | Advent of the Wurm |
| un 2/2 a 4 mana, che diventano tre se è morta una creatura | 3 | Predator's Howl |
| due 3/3 a 5 mana, anche con tre simboli verdi ({2}{G}{G}{G}) | 3 | Fated Intervention |
| tre pedine 1/1 a 4 o 5 mana, anche se le creature aiutano a pagare | 1 | Spore Swarm, Scatter the Seeds |

## Stregonerie

### 2 e 3 mana

| carte | voto | esempi |
|---|---|---|
| due pedine 1/1 a 2 mana, senza rapidità né volo | 1 | Ral's Reinforcements |
| due pedine 1/1 a 2 mana, con rapidità alle creature umane | 1 | Rally at the Hornburg |
| due pedine 1/1 volanti a 2 mana, entrano tappate (oro) | 1 | Shadow Summoning |
| tre pedine 1/1 a 3 mana con un solo simbolo colorato ({2}{W}) | 3 | Hop to It |
| tre pedine 1/1 a 3 mana con due simboli bianchi ({1}{W}{W}) | 1 | Distract the Guards |
| due pedine 1/1 a 3 mana, anche con un piccolo extra (sacrificio per vita, capitoli di saga) | 1 | Tinker's Tote, Founding of Omashu |
| due pedine 1/1 volanti a 3 mana, e altre due dal cimitero per 2, ma in due colori | 4 | Lingering Souls |
| tre pedine 1/1 e 6 vite a 3 mana, se un avversario sta meglio di te | 3 | Timely Reinforcements |
| tutte le tue terre diventano 2/2 indistruttibili con rapidità fino al tuo prossimo turno | 3 | Sylvan Awakening |
| un 3/3 a 2 mana in due colori, o a 3 mana con un secondo 3/3 più caro | 3 | Call of the Conclave, Adversary by Algorithm |
| due pedine 1/1 a 2 mana, che diventano cinque quando stai per perdere | 2 | Gather the Townsfolk |
| tre pedine 1/1 a 3 mana con due simboli rossi ({1}{R}{R}) | 1 | Hordeling Outburst |
| un 2/2 a 1 mana, ma serve una creatura in un cimitero, senza l'istantaneo | 1 | Shamble Back |
| tre pedine 1/1 volanti a 3 mana, ma in un altro colore ogni simbolo costa 2 ({2/W}{2/W}{2/W}) | 3 | Spectral Procession |

### 4 mana e più

| carte | voto | esempi |
|---|---|---|
| due 3/3 per 4 mana (uno subito e uno al mantenimento, oppure uno per avversario in 2v2) | 3 | Trumpeting Herd, Tyranid Invasion |
| quattro pedine 1/1 a 4 mana: "le 1/1 senza altro reggono il 3 solo a 3 mana" | 1 | Release the Dogs |
| 7 mana davanti e ciclo a {1}{G}: "il landcycling non salva una carta che costa di più sia davanti sia nel ciclo" | 1 | Herd Migration |
| tre pedine 1/1 a 4 mana, e giochi gratis una magia fino a 3 mana | 3 | Sram's Expertise |
| copia di qualsiasi creatura a 4 mana, anche avversaria, o cinque copie a 9 | 3 | Rite of Replication |
| due 2/2 volanti a 4 mana | 3 | Talrand's Invocation |
| tre corpi con 6 di forza in tutto a 5 mana | 3 | Bestial Menace, From Under the Floorboards |
| copia una creatura per te e una per il compagno, e gli avversari ne riprendono una in mano, a 5 mana | 3 | Zndrsplt's Judgment |
| cinque o sei pedine 1/1 a 5 mana, che con più mana diventano dieci o dodici | 3 | Increasing Devotion, Conqueror's Pledge |
| due 2/2 a 4 mana, e altri due dal cimitero: quattro corpi con una carta | 2 | Moan of the Unhallowed |
| due 2/2 a 4 o 5 mana, anche in un solo colore | 1 | Call the Cavalry, Allied Reinforcements, Gisa's Bidding, Recursive Recruitment, Knight Watch |
| tre o quattro pedine 1/1 a 5 mana | 1 | Take Up Arms, Goblin Rally |
| copia di qualsiasi creatura a 6 mana, che si rilancia scartando una terra | 3 | Spitting Image |
| tre 2/2 a 6 mana, oppure si scarta a 4 mana per una carta e un 2/2 | 3 | Stir the Sands |
| 8 mana, tredici 2/2 tappati, e altri tredici dal cimitero: vince quasi da sola | 3 | Army of the Damned |
| 10 vite e quasi sempre un 5/5 a 6 mana | 1 | Feudkiller's Verdict |
| quattro pedine a 6 o 7 mana con un extra: un danno quando muoiono, o 2/2 con rapidità | 1 | Devils' Playground, Revel of the Fallen God |
| copia a 6 mana, e le altre solo se una creatura colpisce | 1 | Stolen Identity |
| tre 1/1 volanti a 6 mana, meno se hai già creature | 1 | Triplicate Spirits |
| 8 mana, un 4/4 per ogni creatura degli avversari, e ognuno ne combatte una: da sola non crea presenza sul campo, e contro un 5/5 la pedina muore | 1 | Ezuri's Predation |
| un solo corpo grande a 6 o 7 mana, anche se volante | 1 | Empyrial Storm, Call the Skybreaker |

## Permanenti e artefatti

| carte | voto | esempi |
|---|---|---|
| approdo a 4 mana (un gatto 2/2 o un bonus a tutta la squadra): funziona solo dal turno 5 | 1 | Felidar Retreat |
| esilia un permanente non terra di un avversario e dà un 1/1: "esilio alla Banishing Light a 4 mana con un 1/1" | 3 | Lassoed by the Law |
| rende creature le terre di tutti, in permanenza: simmetrico | 1 | Living Plane, Nature's Revolt |
| attivazione cara a tre colori: la pedina costa {2} più tre colori | 1 | Mardu Monument, Sultai Monument |
| veicolo a 5 mana con equipaggio 2: "troppo lento" | 1 | Enchanted Carriage |
| energia: "bonus a caso = nessun bonus" | 1 | Automated Assembly Line, Phyrexian Ironworks |
| terra che entra tappata se non controlli la base giusta, con un'abilità attivata che crea una pedina | 3 | Great Arashin City, Castle Ardenvale |
| terra di un colore che entra tappata e per {1} più un colore diventa una creatura fino a fine turno: "il problema principale è che entrano tappate", "non fixano è secondario" | 1 | Treetop Village, Faerie Conclave, Forbidding Watchtower |
| terra con canalizza che crea due pedine 1/1: il canalizza vale meno di quelli che distruggono o rimbalzano ("due 1/1 a 4 mana non sono la stessa cosa") | 1 | Sokenzan, Crucible of Defiance |
| un volante 1/1 a ogni turno per 2 mana, senza fare altro, e costa una vita | 4 | Bitterblossom |
| artefatto a 1 mana che trasforma le pedine in volanti e poi in 4/4 | 4 | Retrofitter Foundry |
| un 1/1 con legame vitale a 1 mana, che poi diventa una terra che fa pedine | 3 | Legion's Landing // Adanto, the First Fort |
| un 2/2 coperto a ogni turno per 4 mana, anche nel turno avversario | 3 | Mastery of the Unseen |
| aura che rende creatura una tua terra, anche se la terra si salva o torna in mano: tutto il ciclo degli Zendikon | 1 | Living Terrain, Crackling Emergence, Wind Zendikon, Corrupted Zendikon, Crusher Zendikon, Guardian Zendikon, Vastwood Zendikon, Nissa's Zendikon |
| Genju: la terra diventa creatura pagando 2 mana ogni turno, e se muore la perdi | 1 | Genju of the Cedars, Genju of the Falls, Genju of the Spires, Genju of the Fens, Genju of the Fields |
| pedine 1/1 per 2 mana, finché ci sono creature nei cimiteri | 1 | Necrogenesis |
| terra incolore che per {1} diventa una creatura fino a fine turno: un 2/2 3, un 1/1 volante 1 | 3 / 1 | Mutavault 3, Mishra's Factory 3, Blinkmoth Nexus 1, Inkmoth Nexus 1 |
| terra incolore che crea una pedina 0/1 per 2 mana, quante volte vuoi | 2 | Kher Keep |
| terra nera, stappata con una base in campo, che per 4 mana crea a ogni turno un 1/1 quasi imbloccabile | 3 | Realm of Koh |
| terra nera, stappata con una leggendaria, che a X fa crescere un esercito di Orchi nei turni in cui è morta una creatura | 3 | Barad-dûr |
| terra incolore che si sacrifica, o chiede tanto mana, per le pedine | 1 | Gargoyle Castle, Foundry of the Consuls, Cradle of the Accursed, Urza's Factory |
| una pedina a ogni turno a 3 mana che blocca o diventa mana | 3 | Awakening Zone |
| un 1/1 con rapidità a ogni turno a 3 mana, ma deve sempre attaccare | 1 | Goblin Assault |
| due 2/2 con vigilanza in due turni a 3 mana | 3 | History of Benalia |
| a 3 mana, a ogni turno un segnalino +1/+1, oppure un 3/3 se hai una creatura con forza 4 o più | 3 | Sylvan Scavenging |
| maledizione a 3 mana: un 2/2 a chi attacca il giocatore scelto, anche al compagno | 3 | Curse of Disturbance, Curse of Shallow Graves |
| artefatto a 3 mana: un 6/6 con travolgere ogni tre magie degli avversari | 3 | Chimeric Egg |
| artefatto a 3 mana: un 3/3 ogni tre tue magie artefatto | 1 | Golem Foundry |
| un 2/2 coperto a 3 mana con volare e anti-malocchio o legame vitale | 1 | Cloudform, Lightform |
| rapidità alla squadra, e un 3/3 per 3 mana sacrificando una terra | 1 | Hammer of Purphoros |
| una pedina 1/1 per 3 o 4 mana ogni volta | 1 | Whirlermaker, Sarpadian Empires, Vol. VII |
| artefatto a 4 mana: a ogni turno una carta, due pedine 1/1 o 3 vite | 3 | Kimoyo Beads |
| saga a 4 mana: quattro 0/1 e poi un 6/6 volante che te le fa sacrificare | 1 | Rite of Belzenlok |
| aura che rende una Montagna un 7/7 con rapidità, a 4 mana con tre simboli rossi | 1 | Awaken the Ancient |
| approdo a 4 mana: una pedina 1/1, o +1/+1 alla squadra per un turno | 1 | Retreat to Emeria |
| 5 mana in due colori: a ogni turno una pedina in più del turno prima | 3 | Assemble the Legion |
| 5 mana: un 2/2 coperto a ogni turno, da subito | 3 | Primordial Mist |
| 8 mana: un 5/5 a ogni turno, da subito, e i volanti non ti attaccano | 3 | Sandwurm Convergence |
| 6 mana: un premio per ogni carta che giochi, un 3/3 per ogni creatura | 3 | Primeval Bounty |
| 5 mana: due 2/2 che diventano 3/3 | 3 | Liliana's Mastery |
| 5 mana: un corpo che dipende dal tavolo, ma si ripete: un 2/2 quando un avversario non lancia creature, un 5/5 volante se hai una sola creatura | 3 | Predatory Advantage, Demonic Rising |
| aura a 5 mana: +3/+3 e una pedina 1/1 a ogni mantenimento, anche degli altri | 3 | Verdant Embrace |
| 7 mana: un 2/2 a turno | 1 | Summoning Station |
| equipaggiamento a 2 mana che entra con un corpo: un 3/1 con equip {1}, o un 2/1 che fa 1 danno a ogni avversario per ogni tua magia non creatura | 3 | Barbed Batterfist, Black Mage's Rod |
| aura a 5 mana su una tua creatura, con una o due pedine 2/2 | 1 | Raised by Wolves, Wolfkin Bond, Knightly Valor |
| 5 o 6 mana, e poi altro mana per ogni pedina | 1 | Leafdrake Roost, Myr Matrix, Tatsumasa, the Dragon's Fang |

## Equipaggiamenti

| carte | voto | esempi |
|---|---|---|
| a 2 mana, crea un 1/1 equipaggiato con +1/+1, equip {1} | 3 | Ancestral Blade |
| a 2 mana, crea un 1/1 equipaggiato, equip {2}, senza volare | 1 | Citizen's Crowbar, Kyoshi Battle Fan |
| a 2 mana, crea un 1/1 volante equipaggiato, equip {2}: "come un 2/1 volante con un potere" | 3 | Barbed Spike |
| +1/+0, crea un 1/1 che attacca a ogni attacco, equip {1} | 3 | Captain's Claws |
| a 1 mana, +2/+0, e ogni colpo a un giocatore ne crea una copia, equip {2} | 3 | Bloodforged Battle-Axe |
| crea una pedina a ogni attacco, ma equip {3} o più caro | 1 | Inquisitorial Rosette, Infested Fleshcutter |
| a 3 mana, +2/+0 e un 2/2 che attacca a ogni attacco, equip {3} | 3 | Sigiled Sword of Valeron |
| a 4 mana, uno 0/0 che cresce con le creature in tutti i cimiteri, equip {2} | 3 | Bonehoard |
| crea una pedina forte o una copia, ma costa 4 mana ed equip {4} o più | 1 | Moonsilver Spear, Helm of the Host |
| a 5 mana, un 4/4 con vigilanza e legame vitale, equip {5}: se lo uccidono resta l'equipaggiamento | 4 | Batterskull |
| a 5 mana, un 4/4 volante con vigilanza, equip {3} | 1 | Midnight Angel Armor |
| a 5 mana, un 2/4, equip {4} | 1 | Strandwalker |

## Planeswalker

| carte | voto | esempi |
|---|---|---|
| a 4 mana, senza abilità +, fa due 2/2 e muore | 3 | Kasmina, Enigmatic Mentor |
| a 3 mana, fa crescere una creatura a ogni turno, e una volta le dà volare e doppio attacco | 3 | Ajani, Caller of the Pride |
| a 4 mana, una pedina a ogni turno, oppure attacca o fa attaccare forte | 4 | Elspeth, Knight-Errant, Gideon, Ally of Zendikar |
| a 4 mana, aiuta solo le creature che hai già | 1 | Ajani Goldmane |

## Magie con X

| carte | voto | esempi |
|---|---|---|
| X pedine 1/1 con un solo simbolo colorato, istantanea o con rapidità | 4 | Secure the Wastes, Tempt with Vengeance |
| X pedine 2/2 o con legame vitale, istantanea ma con tre simboli colorati | 3 | White Sun's Zenith, March of the Multitudes |
| due X nel costo: rende solo con tanto mana | 1 | Entreat the Angels, Gelatinous Genesis |
| una creatura sola, grande quanto paghi | 1 | Slime Molding, Wurmcalling, Wildcall |
| le stesse pedine vanno anche agli avversari | 1 | Sylvan Offering, Alliance of Arms |
