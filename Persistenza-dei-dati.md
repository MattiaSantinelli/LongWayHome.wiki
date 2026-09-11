# Persistenza dei dati

La gestione della persistenza dei dati è stata progettata per garantire il salvataggio permanente dello stato di gioco e la conversazione delle statistiche delle partite vinte (nemici sconfitti e tempo di gioco).

---

## 1. Struttura dei Dati e DTO (`SaveData`)

La rappresentazione dei dati da salvare è affidata alla classe `SaveData`, situata nel package `it.unicam.cs.mpgc.rpg130324.model.persistence`.

* **Data Transfer Object (DTO):** La classe funge da contenitore di dati disaccoppiato sia dalla logica di business che dalla grafica.
* **Immutabilità:** Tutti i campi (`playerName`, `timeElapsedSeconds`, `defeatedEnemies`, `timestamp`) sono dichiarati `final` per garantire la sicurezza dei dati e prevenire modifiche accidentali dopo la loro creazione.

---

## 2. Gestione I/O

Le operazioni di lettura e scrittura su disco sono gestite in modo centralizzato dalla classe `SaveManager`.
* **Formato di memorizzazione:** I dati vengono serializzati e memorizzati in formato JSON.
* **Disaccoppiamento (SRP):** Il `SaveManager` si occupa esclusivamente dell'I/O. Il `GameController` invoca semplicemente i metodi di salvataggio al momento della vittoria dell'Eroe senza doversi occupare dei dettagli di formattazione o di gestione dei file.
* **Gestione degli Errori:** Le operazioni di I/O gestiscono le eccezioni in modo sicuro, garantendo che eventuali errori di scrittura non causino il blocco dell'applicazione.

### **Flusso di Salvataggio**

* Quando l'Eroe raggiunge la casella Casa, il `GameController` gestisce la vittoria.
* Viene richiamato il metodo `SaveManager.saveMatch(...)` passando il nome del giocatore, il tempo trascorso e i nemici sconfitti
* I dati vengono convertiti e scritti nel file JSON di persistenza.

---

## 3. Visualizzazione dei Dati

La schermata della classifica trasforma i dati grezzi memorizzati nei file JSON in informazioni visive per l'utente:

* **Al momento dell'apertura della Classifica** Il `GameController` richiede a `SaveManager` il caricamento di tutte le partite salvate.
* **La `LeaderboardView`** riceve la lista di oggetti `SaveData` e la visualizza all'interno di una tabella o lista formattata.