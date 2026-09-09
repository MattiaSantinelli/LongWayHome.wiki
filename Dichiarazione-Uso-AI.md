# Dichiarazione sull'Uso di Strumenti di Intelligenza Artificiale

In conformità con i requisiti di trasparenza stabiliti per la valutazione del progetto, la seguente pagina documenta nel dettaglio l'impiego degli strumenti di Intelligenza Artificiale adottati durante le fasi di studio, progettazione, sviluppo e debugging dell'applicazione.

--- 

## 1. Strumenti Utilizzati e Ambiti di Applicazione

### **ChatGPT (OpenAI)**
* **Supporto Teorico e Concettuale:** Utilizzato come risorsa di affiancamento per approfondire la corretta applicazione del pattern **MVC (Model-View-Control)**, le best practice di disaccoppiamento dei componenti e la gestione degli eventi in ambiente JavaFx.
* **Generazione ai Asset Grafici:** Impiegato per la creazione delle risorse visive del gioco, tra cui gli sfondi della griglia e le illustrazioni dei personaggi (Eroe, Goblin, Gigante, Strega, Mago, Drago).

### **GitHub Copilot (Google)**
* **Autocompletamento del Codice:** Utilizzato all'interno dell'IDE per velocizzare la stesura di blocchi di codice ripetitivi (getter, setter, costruttori e strutture dati di base).
* **Efficienza di Sviluppo:** Impiegato per ridurre il boilerplate code, consentendo di focalizzare l'attenzione sulla logica architetturale e sull'applicazione dei principi SOLID.

### **Gemini (Google)**
* **Debug e Gestione Errori:** Utilizzato per analizzare stack trace, chiarire errori di compilazione/runtime (gestione import, dipendenze Gradle, eccezioni di I/O).
* **Revisione Architetturale e Refactoring:** Consultato per validare l'organizzazione dei package, la separazione delle responsabilità tra Model, View e Controller, e l'impostazione della persistenza dei dati (JSON).
* **Bozze Algoritmiche:** Impiegato per la stesura iniziale della logica dei timer di combattimento (`Timeline`), della gestione dello stato di gioco e del sistema di lettura/scrittura della classifica (`SaveManager`).

---

## 2. Dichiarazione di Responsabilità e Controllo Umano

L'Intelligenza Artificiale è stata impiegata esclusivamente con funzione di **supporto, affiancamento e ottimizzazione del flusso di lavoro**.

* **Analisi Critica:** Nessun blocco di codice generato degli strumenti di AI è stato integrato acriticamente. Ogni soluzione suggerita è stata analizzata, compresa e revisionata nei dettagli. 
* **Test e Integrazione:** Il codice è stato testato, modificato e adattato manualmente dall'autore del progetto per garantire la piena aderenza alle specifiche del corso (struttura del package, vincoli MVC, conformità ai principi di progettazione software). 
* **Titolarità del Progetto:** La comprensione profonda della logica di dominio, dell'architettura e delle scelte implementative rimane interamente in capo all'autore del progetto. 