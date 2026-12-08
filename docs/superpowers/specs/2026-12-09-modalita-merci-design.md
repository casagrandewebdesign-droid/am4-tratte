# Modalità Merci — design breve

## Perché
Federico ha 5 A350F da risistemare e 15 posti liberi in hangar. Vuole che l'app calcoli da sola le tratte merci migliori dall'hub, come già fa per i passeggeri.

## Cosa (deciso con Federico)
- In alto due icone: ✈️ **Pax** e 📦 **Merci**. La scelta cambia aerei, calcolo e schede; l'app ricorda l'ultima modalità.
- In Merci: solo aerei cargo (43 del database abc8747/am4), A350F tra "I miei".
- Ogni scheda tratta mostra **Large %** e **Heavy %** da impostare nel gioco, prezzi $/lb, domanda in lbs, durata, CI, voli/giorno, aerei sulla tratta, profitto netto/giorno.
- Tratte merci segnabili come "usate" sul Google Sheet, come le pax: la domanda merci usata viene scalata (separata da quella pax).
- I 5 A350F attuali non vengono registrati: si ripianificano da zero.

## Approcci
- **Scelto: tutto nella stessa pagina** con interruttore Pax/Merci. Hub, durata, prezzi, impostazioni e foglio condivisi.
- Scartato: pagina separata per le merci (impostazioni e salvataggio doppi).

## Come
- Nuovo file `data/cargo.json` (stesso formato di `aircraft.json`).
- Domanda merci ricavata dai dati pax già presenti: Large = round(Y/2)×1000 lbs, Heavy = J×1000 lbs.
- Configurazione come abc8747/am4 (`calc_l_conf`): prima Large (cap×0,7×(1+training L)), il resto Heavy. Calcolata sulla domanda piena, come per le pax.
- Prezzi ottimali, CO₂ cargo, carburante, A-check e disponibilità con le formule di abc8747/am4 già usate dall'app.
- Impostazioni nuove solo in Merci: training Large/Heavy (0–6), riempimento merci % (default 99, modificabile).
- Foglio Google **invariato**: per le righe merci y = Large %, j = Heavy %, f = 0; la colonna "aereo" (chiave `cg_…`) distingue merci da pax.
- Nessuna modifica alla modalità Pax.

## Lasciato al costruttore
Stile delle icone e dei riquadri Large/Heavy, coerente con l'app.
