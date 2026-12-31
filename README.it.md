![Ultra Nightmare Trainers](https://coreshield.cc/img/curse/trainers/01-cover.jpg)

[English](README.md) · **Italiano**

# Ultra Nightmare Trainers

Allenatori di Cobblemon che pensano prima di muovere. A ogni turno confrontano mosse e cambi con le tue risposte migliori, guardando avanti di diversi turni, nelle lotte in singolo e in doppio.

Serve solo sul server: chi gioca non installa niente. Se giochi in singolo, mettila nel tuo gioco.

## Conoscono la tua squadra

Dal primo turno l'allenatore conosce tutti i tuoi Pokémon, le loro mosse e i loro strumenti, anche quelli che non hai ancora mostrato. È una scelta voluta: deve essere un incubo, non una sfida alla pari. Non c'è un'impostazione per toglierlo.

## Che cosa fanno

- In doppio decidono il turno dei due Pokémon insieme.
- Usano la Megaevoluzione, il fenomeno Teracristal, la Dynamax e le mosse Z quando conviene e la lotta lo permette: il Teracristal con le regole di nona generazione, la Dynamax ovunque la lotta la offra.
- Chi ha una borsa, come gli allenatori di [Radical Cobblemon Trainers](https://www.curseforge.com/minecraft/mc-mods/rctmod), si cura con le pozioni quando vale il turno.
- Vale per tutti gli allenatori di Cobblemon, senza configurare niente. Tiene conto anche di Pokémon e mosse di altre mod.
- Le squadre non cambiano: Pokémon, livelli, mosse e strumenti sono quelli scelti da chi ha creato l'allenatore, e i danni seguono le regole di sempre. I Pokémon selvatici restano come sono.
- Se qualcosa va storto, quel turno lo decide l'IA che l'allenatore ha di suo.

## Nelle nostre prove

119 lotte vinte su 120 nel gioco vero contro l’IA degli allenatori di Cobblemon al livello più alto. Tutt’e due le parti usavano squadre competitive prese a caso dalla stessa lista.

## Impostazioni

Sono in `config/ultra-nightmare-trainers.json`. Dopo una modifica scrivi `/ultranightmare reload`. `/ultranightmare` dice se la mod è accesa, quanti turni ha deciso e quanto è durato il più lento. I due comandi sono per gli operatori.

| Voce | Di base | Cosa fa |
|---|---|---|
| `enabled` | `true` | Accende o spegne la mod |
| `thinkingMillisPerTurn` | `35` | Quanto può pensare un allenatore a ogni turno, da 5 a 500 millesimi di secondo. Intanto il server aspetta: alzalo con prudenza |
| `fullDynamaxLevel` | `true` | Chi usa la Dynamax la usa al livello massimo |
| `logDecisions` | `false` | Scrive ogni scelta nel registro del server, con le probabilità di vincere che l'allenatore le dava |

## Limiti noti

- Con più lotte insieme, ogni tanto un turno supera di poco il tempo massimo.
- Alcune mosse di stato dagli effetti particolari, come Metronomo, Copione e Imposizione, le usa solo se non ha di meglio.
- Delle mosse aggiunte da altre mod guarda tipo, potenza, precisione, categoria, priorità e bersaglio, non gli effetti speciali. Abilità e strumenti aggiunti li ignora.
- I revitalizzanti nella borsa non li usa mai.
- Nelle lotte in triplo non tiene conto delle distanze fra i Pokémon. Le mischie tutti contro tutti restano all'IA originale.

## Scarica

Si scarica dalla [pagina dei file](https://github.com/KerrhinDev/ultra-nightmare-trainers/releases). Sono due: uno per Fabric e uno per NeoForge.

Servono:

- Minecraft 1.21.1
- Fabric (con Fabric API) o NeoForge 21.1
- Cobblemon 1.8.0 o più recente

## Segnalare un problema

[Apri una segnalazione](../../issues/new/choose) o scrivici su [Discord](https://discord.coreshield.cc). Se il gioco o il server si è chiuso, allega il file più recente della cartella `crash-reports`.

## Licenza

Tutti i diritti riservati. Puoi usare la mod sui server e nei pacchetti, citandola e mettendo il link alla sua pagina. Leggi [LICENSE](LICENSE). Qui ci sono i file, le novità e le segnalazioni, non il codice sorgente.

Codice e immagini sono fatti con l’aiuto dell’intelligenza artificiale e provati nel gioco.

Dati e regole delle lotte vengono da [Pokémon Showdown](https://github.com/smogon/pokemon-showdown), di Guangcong Luo e altri, con licenza MIT. Il testo completo è in [LICENSE](LICENSE).

È un’aggiunta non ufficiale fatta da appassionati. Non è legata a chi fa Cobblemon, né a Nintendo, Game Freak, Creatures Inc. o The Pokémon Company, e non è approvata da loro.
