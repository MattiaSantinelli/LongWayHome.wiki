# Architettura e Responsabilità

L'architettura del software è stata progettata seguendo il pattern **MVC (Model-View-Controller)** e applicando i principi **SOLID** per garantire una netta separazione delle responsabilità, un codice pulito e l'estendibilità futura dell'applicazione.

---

## 1. Pattern MVC (Model-View-Controller)

La struttura del progetto si articola nei tre componenti principali dell'architettura MVC: 

### **Model**
* **Responsabilità:** Gestisce esclusivamente la logica di dominio, lo stato di gioco e i dati dell'applicazione.
* **Separazione delle dipendenze:** Il package del Model è completamente agnostico rispetto all'interfaccia grafica. Questo rende la logica di gioco portabile su qualsiasi altra piattaforma.
* **Classi principali:** 
    - `Character`: Classe astratta base per i personaggi del gioco.
    - `Hero`: Rappresenta il personaggio giocante, con attributi e metodi di potenziamento.
    - `Enemy`: Rappresenta le entità nemiche con statistiche , percorsi delle risorse visive e intervalli di attacco.
    - `SaveData`: Data Transfer Object (DTO) immutabile che modella i dati statistici delle partite da salvare.
    - `SaveManager`: Classe di utilità che gestisce le operazioni di lettura e scrittura sul file Json per la persistenza dei dati di gioco. 
    - `GameMap`: Classe che gestisce la griglia 10x10, la validazione dei movimenti, le collisioni, i confini e le condizioni di vittoria. Applica copie difensive per proteggere lo stato interno (_Encapsulation_).
* **Enumeratori:**
    - `EnemyType`: Enumeratore che tiene conto di tutti i tipi di nemici presenti all'interno del gioco.
    - `CellType`: Enumeratore che tiene conto di tutti i tipi di celle (`HERO`, `HOUSE`, `HERO`,...).

### **View**
* **Responsabilità:** Gestisce la resa visiva dei componenti grafici JavaFx, i layout e l'interazione diretta con l'utente.
* **Inversione del Controllo:** Le classi della View non contengono alcuna logica di business o decisionale. Non elaborano dati ma espongono dei meccanismi di callback che delegano la gestione degli eventi esterni al Controller.
* **Classi principali:**
    - `WelcomeView`: Schermata di avvio e inserimento nome giocatore.
    - `GameView`: Rappresentazione grafica della grigia di gioco (10x10) e dei movimenti.
    - `CombatView`: Interfaccia di combattimento in tempo reale (barre vita, pulsanti d'azione).
    - `WinView`: Schermata finale per la vittoria.
    - `EndView`: Schermata finale per la sconfitta.
    - `LeaderboardView`: Tabella di visualizzazione dei punteggi e delle partite passate.

### **Controller**
* **Responsabilità:** Agisce da coordinatore (ponte) tra il Model e le View.
* **Gestione Flusso:** Intercetta gli eventi sollevati dalla View, aggiorna gli stati interni del Model, gestisce i timer di gioco (`Timeline`) e determina il passaggio tra le varie schermate (`Stage`).
* **Classi principali:**
    - `GameController`: Gestisce l'avvio dell'applicazione, il ciclo di esplorazione della mappa, il tracciamento del tempo di gioco e il passaggio tra le varie schermate.
    - `CombatController`: Gestisce il loop di combattimento temporizzato, calcolando i cooldown di attacco del nemico, gestendo gli input di attacco/difesa dell'Eroe e decretando l'esito dello scontro.

---

## 2. Principi SOLID e Design Pattern Applicativi

### **Single Responsability Principle (SRP)**
Ogni classe risponde ad un'unica responsabilità ben definita.
* `SaveManager` si occupa unicamente della persistenza su file JSON.
* `GameMap` è responsabile soltanto della logica spaziale e delle regole di posizionamento sulla scacchiera. 
* `GameView` si limita alla gestione dei componenti visivi JavaFx senza calcolare esiti o stati. 

### **Open/Closed Principle (OCP)**
L'architettura è aperta alle estensioni ma chiusa alle modifiche. 
* L'aggiunta di una nuova tipologia di nemico non richiede modifiche alle classi `Enemy`, `GameMap` o `CombatController`. E' sufficiente aggiungere una costante all'enum `EnemyType` specificando nome, HP, attacco, cooldown, colore glow e icona.

### **Liskov Substitution Principle (LSP)**
* Le classi `Hero` ed `Enemy` derivano dalla classe astratta `Character`. Entrambe possono essere utilizzate in modo polimorfico in tutti i contesti che richiedono un'entità dotata di gestione della salute e calcolo del danno.

### **Interface Segregation & Encapsulation** 
* **Copie Difensive:** La classe `GameMap` non espone mai la matrice interna originale. Il metodo `getGrid()` restituisce una copia difensiva della griglia per impedire che classi esterne modifichino lo stato della mappa senza passare dai metodi di movimento validati.
* **Disaccoppiamento tramite Callback:** L'uso dei tipi funzionali `Consumer<String>` e `Runnable` per la gestione degli eventi elimina ogni dipendenza diretta tra la View e il Controller.

### **Design Pattern Utilizzati**
* **Model-View-Controller (MVC):** Pattern architetturale primario.
* **Data Transfer Object (DTO):** La classe `SaveData` viene usata per trasferire i dati di gioco allo strato di persistenza JSON.
* **Observer / Callback Pattern:** Implementato tramite l'associazione di listener lambda (`setOnMoveListener`, `setOnPlayAgainListener`) tra View e Controller.