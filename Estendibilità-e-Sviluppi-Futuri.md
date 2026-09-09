# Estendibilità e Sviluppi Futuri

La progettazione dell'applicazione è stata guidata dall'obiettivo di garantire la massima flessibilità, facilitando sia l'integrazione di nuove funzionalità sia il futuro porting su piattaforme diverse. 

---

## 1. Meccanismi di Estendibilità del Codice

### **Introduzione di Nuovi Elementi sulla Mappa**
La mappa di gioco è rappresentata da una matrice logica disaccoppiata dalla griglia grafica `GameView`. Questo permette di inserire facilmente nuovi oggetti interattivi (es. *Casse del tesoro*, *Cura/Pozioni*, *Trappole*, *Soldi per migliorare l'equipaggiamento*):
* E' sufficiente estendere il metodo di controllo delle caselle nel Controller per gestire la nuova stringa/identificatore ed eseguire la relativa azione di gioco.

---

## 2. Portabilità su Altre Piattaforme

Il progetto rispetta i requisiti di estendibilità multi-dispositivo grazie alla rigida separazione architetturale MVC:

* **Model Agnostico:** Il pacchetto 'Model' (`Character`, `Hero`, `Enemy`, `SaveData`) non ha alcuna dipendenza dalle librerie grafiche JavaFx. Può essere riutilizzato senza alcuna modifica in:
  - Un'applicazione Web.
  - Un'applicazione Mobile Android.
  - Un'applicazione a riga di comando (CLI) per testing rapido.
* **Sostituzione delle strato View:** Poiché la View comunica con il Controller esclusivamente tramite callback/listener (`setOn...Listener`), l'interfaccia JavaFx può essere sostituita da un'altra tecnologia di frontend lasciando inalterata la logica dei controllori e delle entità.
---

## 3. Sviluppi Futuri e Release Successive

Per le versioni successive dell'applicativo sono state individuate le seguenti evoluzioni naturali:

* **Sistema di Inventario e Oggetti:** Implementazione di una classe `Item` per consentire all'Eroe di raccogliere equipaggiamenti, armi o pozioni dalla mappa.
* **Mappe Dinamiche e Livelli Progressivi:** Generazione di mappe con dimensioni variabili e ostacoli non attraversabili prima di raggiungere la Casa.
* **Persistenza su Database/Cloud:** Estensione del `SaveManager` per supportare il salvataggio dei punteggi su database remoti o database relazionali locale tramite pattern DAO.