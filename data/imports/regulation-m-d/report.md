# Report aggiornamento Regolamento M-D (v1.3.0)

## Riepilogo
- Pokémon aggiunti: 31
- Pokémon confermati: 1
- Pokémon aggiornati (learnset v1.3.0): 38
- Mosse aggiornate/rese disponibili: 15
- Abilità aggiunte/aggiornate/confermate: 15
- Strumenti resi disponibili: 12

## Pokémon
- `add` — Grumpig
- `add` — Flygon
- `add` — Zangoose
- `add` — Seviper
- `add` — Kecleon
- `add` — Regirock
- `add` — Regice
- `add` — Registeel
- `add` — Latias
- `add` — Mega Latias
- `add` — Latios
- `add` — Mega Latios
- `add` — Porygon-Z
- `add` — Heatran
- `add` — Mega Heatran
- `add` — Regigigas
- `add` — Cryogonal
- `add` — Cobalion
- `add` — Terrakion
- `add` — Virizion
- `add` — Regieleki
- `add` — Regidrago
- `add` — Grafaiai
- `add` — Flamigo
- `add` — Dondozo
- `add` — Tatsugiri Curly
- `add` — Tatsugiri Droopy
- `add` — Tatsugiri Stretchy
- `add` — Mega Tatsugiri Curly
- `add` — Mega Tatsugiri Droopy
- `add` — Mega Tatsugiri Stretchy
- `verify` — Greninja
- `update` — Alakazam
- `update` — Mega Alakazam
- `update` — Starmie
- `update` — Mega Starmie
- `update` — Mr. Mime
- `update` — Mawile
- `update` — Mega Mawile
- `update` — Altaria
- `update` — Mega Altaria
- `update` — Castform
- `update` — Absol
- `update` — Mega Absol
- `update` — Mega Absol Z
- `update` — Roserade
- `update` — Weavile
- `update` — Rotom
- `update` — Liepard
- `update` — Musharna
- `update` — Audino
- `update` — Mega Audino
- `update` — Cofagrigus
- `update` — Slurpuff
- `update` — Drampa
- `update` — Mega Drampa
- `update` — Annihilape
- `update` — Vaporeon
- `update` — Jolteon
- `update` — Flareon
- `update` — Espeon
- `update` — Umbreon
- `update` — Leafeon
- `update` — Glaceon
- `update` — Emboar
- `update` — Mega Emboar
- `update` — Beedrill
- `update` — Mega Beedrill
- `update` — Hydreigon
- `update` — Emolga

## Mosse
- `update` — Conversion
- `update` — Conversion 2
- `update` — Crush Grip
- `update` — Doodle
- `update` — Dragon Energy
- `update` — Luster Purge
- `update` — Magma Storm
- `update` — Mist Ball
- `update` — Order Up
- `update` — Thunder Cage
- `update` — Frost Breath
- `update` — Metal Sound
- `update` — Rock Slide
- `update` — Screech
- `update` — Steel Wing

## Abilità
- `add` — Color Change
- `add` — Commander
- `add` — Costar
- `add` — Download
- `add` — Dragon's Maw
- `add` — Slow Start
- `add` — Special Order
- `add` — Storm Drain
- `add` — Toxic Boost
- `add` — Transistor
- `add` — Water Compaction
- `add` — Water Veil
- `update` — Flash Fire
- `update` — Stalwart
- `verify` — Battle Bond

## Strumenti
- `update` — Adrenaline Orb
- `update` — Assault Vest
- `update` — Choice Band
- `update` — Choice Specs
- `update` — Flame Orb
- `update` — Heatranite
- `update` — Latiasite
- `update` — Latiosite
- `update` — Mirror Herb
- `update` — Tatsugirinite
- `update` — Toxic Orb
- `update` — Weakness Policy

## Conflitti approvati dal manutentore
- **move / Crush Grip / power**: Serebii Attackdex Champions riporta Base Power 120 (massimo della scala 1-120), coerente con Eruption/Dragon Energy (150) per mostrare la mossa nel calcolatore con avviso formula speciale.
  - `showdown-champions-data`: `0`
  - `serebii-attackdex-champions`: `120`
  - Valore consigliato: `120`
- **move / Rock Slide / accuracy**: Entrambe le fonti confermano la nuova precisione al 95% (il valore precedente effettivo era 90%).
  - `showdown-champions-data`: `95`
  - `serebii-patch-1-3-0`: `Previous 85% -> New 95% (refuso sulla colonna Previous di Serebii)`
  - Valore consigliato: `95`

## Warning
- Heatranite: sprite specifico non trovato in data/sprites/items/; sarà usato il fallback del frontend.
- Mirror Herb: sprite specifico non trovato in data/sprites/items/; sarà usato il fallback del frontend.
- Tatsugirinite: sprite specifico non trovato in data/sprites/items/; sarà usato il fallback del frontend.
- Tatsugiri Curly Mega.png e Tatsugiri Droopy Mega.png in data/sprites/pokemon/artwork/ coincidono al momento con Tatsugiri Curly.png (MD5 33a9770bd4).
- Le descrizioni italiane di Special Order (Primascelta) e la nota Champions v1.3.0 di Toxic Boost (×2) sono normalizzate dai testi inglesi/annunci in assenza di flavor text PokéAPI dedicato a Champions.

## Asset mancanti
- `Mirror Herb` (`mirror-herb.png`), `Heatranite` (`heatranite.png`), `Tatsugirinite` (`tatsugirinite.png`): assenti in `data/sprites/items/`, attivo fallback frontend.
- `Tatsugiri Curly Mega.png` e `Tatsugiri Droopy Mega.png`: file presenti ma identici a `Tatsugiri Curly.png`.

## Esito validazione
- Pacchetto: `passed`
- Applicazione al database corrente: `passed`
