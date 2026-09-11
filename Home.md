# **Wiki di LongWayHome**

**Long Way Home** è un videogioco RPG a griglia 2D sviluppato in Java e JavaFX. 
Il gioco offre un'esperienza di esplorazione e sul combattimento all'interno di una mappa da gioco (10x10). Lo scopo del giocatore è quello di guidare l'Eroe attraverso un bosco spettrale per ritrovare la strada di casa, affrontando diverse creature magiche lungo il percorso.

---

## **1. Meccaniche di gioco**
* **Mappa esplorabile (10x10):** La generazione della mappa da gioco è randomica e completamente diversa partita per partita, il posizionamento delle creature avviene in maniera dinamica ad eccezione dell'eroe, di un mago (posizione 8x8), dei draghi e dell'obiettivo finale.   
* **Combattimento Eroe VS Nemici:** Durante gli scontri, gestiti da un ciclo temporizzato `Timeline`, l'Eroe può scegliere di attaccare o di difendersi dagli attacchi automatici dei nemici (sventati ogni n secondi).
* **Varietà di Nemici:** Presenza di tipologie distinte di nemici (goblin, giganti, streghe,...) ciascuno con statistiche di attacco, punti vita, frequenza d'azione e glow visivo. 
* **Difficoltà progressiva:** Il giocatore deve agire con decisione e velocità poiché ogni 30 secondi di gioco le creature della mappa potenziano le loro caratteristiche (HP vita e punti danno).
* **Progressione dell'eroe:** Per bilanciare la sfida, ogni 3 nemici sconfitti l'Eroe ottiene un potenziamento automatico delle proprie caratteristiche.
* **Classifica e persistenza JSON:** Il salvataggio dei dati della partita nel file Json avvengono solo in caso di vittoria del giocatore. La classifica ordina i giocatori prima per nemici sconfitti (in ordine decrescente) e poi per tempo impiegato (in ordine crescente).
* **Controlli per movimento:** All'interno del gioco sono stati sviluppati diversi controlli per curare il movimento dell'Eroe; è possibile muoversi sulla mappa di gioco attraverso le frecce direzionali o con i tasti WASD.

---

## **2. Requisiti Architetturali**
Il progetto è stato sviluppato in conformità con i requisiti del corso di *Metodologie di Programmazione/Modellazione della Conoscenza*, adottando:

* **Pattern MVC (Model-View-Controller):** Separazione netta delle responsabilità. Il Model non deve dipendere da JavaFx, la View gestisce solo l'interfaccia grafica ed espone le callback, mentre il Controller coordina il flusso di gioco.
* **Principi SOLID:** Progettazione orientata all'estendibilità e al rispetto di tutti i principi.
* **Interfaccia grafica e Persistenza:** Presenza di una UI modulare sviluppata in JavaFx con codice grafico presente sia all'interno di un foglio CSS (per riutilizzare stili a elementi diversi) che inline alle View per l'interazione dell'utente e di un sistema di salvataggio/caricamento permanente dei dati (tramite classifica).
* **Estendibilità Future Release:** Architettura predisposta per facilitare l'integrazione di nuove funzionalità e la portabilità su più dispositivi.
* **Gestione delle Consegne e Build System:**
    - Package obbligatorio: `it.unicam.cs.mpgc.rpg<matricola>`.
    - Progetto gestito tramite Gradle con supporto ai comandi `./gradlew build` e `./gradlew run` da qualsiasi terminale.
    - Repository GitHub pubblico contenente il codice sorgente.
