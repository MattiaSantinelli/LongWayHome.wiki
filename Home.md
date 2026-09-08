# **Wiki di LongWayHome**

**Long Way Home** è un videogioco RPG a griglia 2D sviluppato in Java e JavaFX. 
Il gioco offre un'esperienza di esplorazione e sul combattimento all'interno di una mappa da gioco (10x10). Lo scopo del giocatore è quello di guidare l'Eroe attraverso un bosco spettrale per ritrovare la strada di casa, affrontando diverse creature magiche lungo il percorso.

# Meccaniche di gioco
* **Mappa esplorabile (10x10):** La generazione della mappa da gioco è randomica e completamente diversa partita per partita, il posizionamento delle creature avviene in maniera dinamica ad eccezione dell'eroe, di un mago (posizione 8x8), dei draghi e dell'obiettivo finale.   
* **Combattimento Eroe VS Nemici:** Durante gli scontri, l'Eroe può scegliere di attaccare o di difendersi dagli attacchi nemici (sventati ogni n secondi).
* **Difficoltà progressiva:** Il giocatore deve agire con decisione e velocità poiché ogni 30 secondi di gioco le creature della mappa potenziano le loro caratteristiche (HP vita e punti danno).
* **Progressione dell'eroe:** Per bilanciare la sfida, ogni 3 nemici sconfitti l'Eroe ottiene un potenziamento automatico delle proprie caratteristiche.
* **Classifica e persistenza JSON:**
* **Controlli per movimento:**

# Requisiti Architetturali

