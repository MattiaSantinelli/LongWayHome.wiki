# Estendibilità e Sviluppi Futuri

La progettazione dell'applicazione è stata guidata dall'obiettivo di garantire la massima flessibilità, facilitando sia l'integrazione di nuove funzionalità sia il futuro porting su piattaforme diverse. 

---

## 1. Meccanismi di Estendibilità del Codice

### **Introduzione di Nuovi Elementi sulla Mappa**
La mappa di gioco è rappresentata da una matrice logica disaccoppiata dalla griglia grafica 'GameView'. Questo permette di inserire facilmente nuovi oggetti interattivi (es. *Casse del tesoro*, *Cura/Pozioni*, *Trappole*, *Soldi per migliorare l'equipaggiamento*):
* E' sufficiente estendere il metodo di controllo delle caselle nel Controller per gestire la nuova stringa/identificatore ed eseguire la relativa azione di gioco.

---

## 2. Portabilità su Altre Piattaforme

---

## 3. Sviluppi Futuri e Release Successive