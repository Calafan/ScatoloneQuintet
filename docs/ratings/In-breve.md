# I voti dello scatolone, in breve

Lo scatolone è il cubo di casa: si gioca 2 contro 2, e ognuno attacca il giocatore che ha di fronte. Questa è la
versione breve dei voti. La scala completa e le regole sono nel [README](README.md), i gradini con le carte d'esempio
nei file delle singole funzioni.

## La scala

| voto | significato |
|---|---|
| 0 | senza voto: non ancora guardata |
| 1 | fuori dallo scatolone |
| 2 | panchina: fuori, ma è la riserva per le funzioni che mancano |
| 3 | nel pool: buona, fa il suo lavoro |
| 4 | nel pool: forte, buona in quasi ogni mazzo |
| 5 | nel pool: la carta di riferimento della sua funzione (Counterspell, Swords to Plowshares) |

Il 2 è raro: "quelle vagamente interessanti a 2, le altre a 1". La massa delle carte va a 1 o a 3.

## Le regole che contano di più

- I voti sono della casa: non seguono i cubi pubblici né le liste di ban ufficiali, e niente voti per fama.
- Le ristampe funzionali hanno lo stesso voto, il più alto.
- Una carta oro vale un punto meno della carta monocolore equivalente; le ibride contano come monocolore.
- A parità di effetto la stregoneria vale un punto meno dell'istantaneo.
- Ogni prezzo in più (un mana, un vincolo, una condizione) toglie un punto; un bonus vero lo restituisce.
- A 4 mana una magia senza un bonus vero vale 1; con un bonus vero 3.
- Il costo medio punta a 3 per le non terre: "i costi devono abbassarsi".
- "La rapidità è un vantaggio vero perché funziona subito": su un effetto debole porta un punto.
- "Bonus a caso = nessun bonus": energia, dominio, tempesta e condizioni rare non contano.
- Simboli di mana colorato pesanti (GGG, BBB) abbassano il voto; ai costi alti pesano meno.
- Danni ai giocatori: "il mana in più non toglie un punto qui". Qui non vale la regola del costo.
- "Each opponent" vale più di "target opponent"; i danni da combattimento a te sono certi.
- I permanenti con un effetto uguale per tutti, che colpisce anche te e il socio, valgono 1 (Mana Flare, Howling
  Mine); le magie che lanci quando servono a te no (Curfew 4, Wrath of God 5), e nemmeno i reset che il tuo mazzo
  sfrutta (Stasis 4).

## Funzione per funzione

| funzione | in una riga |
|---|---|
| [Creature](Creature.md) | Deep-Cavern Bat 4; ai costi alti la creatura deve fare qualcosa quando entra, il corpo non basta |
| [Rimozione di creature](Removal.md) | Swords to Plowshares 5, Doom Blade 5; a 4 mana vale 1, o 3 con un bonus vero |
| [Spazzate](Wipe.md) | Wrath of God 5, Doomskar 4; il mana in più toglie un punto, il bonus vero lo restituisce |
| [Rimozione di permanenti](RemovePermanent.md) | Stroke of Midnight 4, Banishing Light 3; un O-ring da 3 mana vale 3, da 4 mana in su 1 |
| [Artefatti e incantesimi](Disenchant.md) | Disenchant 4; il metro è a 2 mana in istantaneo, la stregoneria vale un punto meno |
| [Rimbalzo](Bounce.md) | Unsummon 5, Geistwave 4, Boomerang Basics 1; il rimbalzo in stregoneria sta basso |
| [Neutralizzare creature](Pacify.md) | Pacifism 1, Petrify 3, Stasis 4; un'aura che ferma la creatura e basta vale 1, sale a 3 con un bonus vero |
| [Furto](Steal.md) | Threaten 3, Control Magic 4; le magie temporanee si misurano su Threaten, le aure su Control Magic |
| [Distruzione di terre](LandDestruction.md) | Strip Mine 5, Stone Rain 4; Stone Rain a 3 mana è il metro |
| [Danni ai giocatori](Burn.md) | Lightning Bolt 5, Incinerate 4; il mana in più non toglie un punto |
| [Scarto](Discard.md) | Hymn to Tourach 5, Mind Twist 5; "lo scarto a caso è forte" |
| [Macina](Mill.md) | Increasing Confusion 5, Teferi's Tutelage 4; "Macina che parte subito e scala = 4" |
| [Contromagie](Counter.md) | Counterspell 5, Mana Leak 4, Cancel 1; il metro è Cancel, ogni extra vero alza il voto |
| [Deviare e copiare magie](Redirect.md) | Fork 4; copiare solo le tue magie vale 1; l'unico 5 è Wild Ricochet |
| [Protezione](Protection.md) | Feign Death 4, Collective Resistance 4; "Gli scudi da 1 mana a 3" |
| [Pescate](CardAdvantage.md) | Library of Alexandria 5, Lórien Revealed 4, Tidings 3; cercare terre a poco prezzo vale più di una pescata |
| [Filtro](Filter.md) | Impulse 3, Flow State 4; "Lo stesso effetto vale 3 in istantaneo e 1 in stregoneria" |
| [Tutori](Tutor.md) | Vampiric Tutor 5, Imperial Seal 4; se sceglie l'avversario quale carta ti resta, vale 1 |
| [Recupero dal cimitero](Regrowth.md) | Regrowth 5, Auroral Procession 4; una carta qualsiasi in mano a 2 mana è il metro |
| [Rianimazione](Reanimate.md) | Reanimate 5, Animate Dead 5; una creatura sotto il tuo controllo a 1-2 mana è il riferimento |
| [Giocare senza pagare](Cheat.md) | Elvish Piper 3, Quicksilver Amulet 1; un cheat ripetibile vale se costa poco a ogni uso |
| [Accelerazione](Ramp.md) | Rampant Growth 5, Sol Ring 5, Mind Stone 4; una terra cercata nel grimorio vale più di una pescata |
| [Colori](ManaFixing.md) | Underground Sea 5, Alpine Meadow 4, Arctic Flats 1; i tipi base contano perché fetch e ramp li cercano |
| [Pedine](Tokens.md) | Inkshield 5, Raise the Alarm 2; una pedina 1/1 da sola vale 1, serve un bonus vero per salire |
| [Potenziamenti](Buff.md) | Giant Growth 3, Mammoth Growth 1; contano i pump grossi, a costo basso e istantanei |
| [Sacrificio](Sacrifice.md) | Altar of Dementia 4; niente sinergie di sacrificio, l'uscita si vota per ciò che dà da sola |
| [Guadagnare vita](LifeGain.md) | Crypt Incursion 3, Angel's Mercy 1; le sole vite non bastano, serve un altro effetto che conta |
