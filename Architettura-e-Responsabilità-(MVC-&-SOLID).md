* Architettura e Responsabilità

L'architettura del software è stata progettata seguendo il pattern **MVC (Model-View-Controller)** e applicando i principi **SOLID** per garantire una netta separazione delle responsabilità, un codice pulito e l'estendibilità futura dell'applicazione.

---

## 1. Pattern MVC (Model-View-Controller)

La struttura del progetto si articola nei tre componenti principali dell'architettura MVC: 

### **Model**
* **Responsabilità:** Gestisce esclusivamente la logica di dominio, lo stato di gioco e i dati dell'applicazione.
* **Separazione delle dipendenze:** Il package del Model è completamente agnostico rispetto all'interfaccia grafica. Questo rende la logica di gioco portabile su qualsiasi altra piattaforma.
* **Classi principali:** 
    - 'Character': Classe astratta base per i personaggi del gioco.
    - 'Hero': Rappresenta il personaggio giocante, con attributi e metodi di potenziamento.
    - 'Enemy': Rappresenta le entità nemiche con statistiche , percorsi delle risorse visive e intervalli di attacco.
    - 'SaveData': Data Transfer Object (DTO) immutabile che modella i dati statistici delle partite da salvare.
    - 'SaveManager': Classe di utilità che gestisce le operazioni di lettura e scrittura sul file Json per la persistenza dei dati di gioco. 
### **View**

### **Controller**