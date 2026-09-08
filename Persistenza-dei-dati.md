# Persistenza dei dati

La gestione della persistenza dei dati è stata progettata per garantire il salvataggio permanente dello stato di gioco e la conversazione delle statistiche delle partite vinte (nemici sconfitti e tempo di gioco).

---

## 1. Struttura dei Dati e DTO ('SaveData')

La rappresentazione dei dati da salvare è affidata alla classe 'SaveData', situata nel package 'model.persistence'.

* **Data Transfer Object (DTO):** La classe funge da contenitore di dati disaccopiato sia dalla logica di business che dalla grafica.
* **Immutabilità:** Tutti i campi ('playerName', 'timeElapsedSeconds', `defeatedEnemies`, `timestamp) sono dichiarati 'final' per garantire la sicurezza dei dati e prevenire modifiche accidentali dopo la loro creazione.

## 2. Gestione I/O

## 3. Visualizzazione dei Dati