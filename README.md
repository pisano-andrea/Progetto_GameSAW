# Progetto_GameSAW
Un progetto creato come presentazione per l'esame di SAW all'università di Genova al corso di Informatica. Il progetto è un web game in stile rogue like che prende le caratteristiche di un deck builder

## Deck Tower - Game Design Document (Versione 0.1)
Introduzione
Deck Tower è un gioco roguelike single-player a turni sviluppato come applicazione web utilizzando HTML, CSS, JavaScript e PHP.
L'obiettivo del giocatore è scalare una torre composta da una sequenza di combattimenti contro nemici sempre più complessi. Ogni run è unica e richiede al giocatore di costruire un mazzo di carte sempre più efficiente, sfruttando le sinergie tra le carte ottenute durante il percorso.
La filosofia del gioco non è quella di trovare semplicemente la carta più forte, ma di costruire un "motore" (engine) capace di creare turni molto potenti attraverso combinazioni di carte e gestione delle risorse.

## Filosofia del Gameplay
Deck Tower si basa su tre principi fondamentali.
## 1. Progressione permanente
Le statistiche del giocatore sono permanenti.
Tra una run e l'altra il giocatore può migliorare il proprio personaggio spendendo le monete ottenute durante le partite.
Le statistiche migliorabili sono:
Attacco
Difesa
Queste statistiche vengono lette all'inizio della run e rimangono invariate fino al termine della partita.
Durante una run non è possibile modificarle.

## 2. Progressione della Run
Durante la run il giocatore può modificare esclusivamente il proprio mazzo.
Ogni combattimento permette di ottenere nuove carte che potranno essere aggiunte al deck.
L'obiettivo della run è costruire un mazzo sempre più efficiente e creare sinergie tra le carte ottenute.

## 3. Le Build emergono naturalmente
Il gioco non impone build predefinite.
Le build nascono dalla combinazione delle meccaniche e delle carte raccolte durante la partita.
Ogni run può quindi svilupparsi in modo completamente diverso.

# Sistema di Combattimento
Il combattimento è completamente a turni.
Ogni turno è composto da:
Turno del giocatore
Turno del nemico

# Turno del Giocatore
Il giocatore possiede un numero limitato di Azioni.
Valore iniziale:
3 Azioni
Le Azioni rappresentano la principale risorsa del gioco e sono concettualmente equivalenti al "mana" di altri giochi di carte.
Ogni carta possiede un costo in Azioni.
Il turno termina quando il giocatore termina le proprie Azioni oppure decide volontariamente di passare il turno.

Mano
La mano del giocatore contiene sempre:
3 Carte
Ogni volta che una carta viene giocata:
viene rimossa dalla mano
viene inserita negli scarti
viene immediatamente pescata una nuova carta
La mano non si svuota mai.

Mazzo
Il mazzo iniziale è composto da:
6 Carte Attacco
6 Carte Difesa
3 Carte Strategia casuali
Quando il mazzo termina:
gli scarti vengono mescolati
diventano il nuovo mazzo

Nemico
Ogni nemico dichiara l'azione che eseguirà nel turno successivo.
Il giocatore può quindi pianificare le proprie mosse osservando l'intenzione dell'avversario.
Le intenzioni possono essere, ad esempio:
Attacco
Difesa
Cura
Buff
Debuff

# Tipologie di Carte
Esistono tre categorie principali.
# Carte Rosse
Carte offensive.
Generalmente infliggono danni oppure concludono una combo.

# Carte Blu
Carte difensive.
Permettono principalmente di ottenere Scudo oppure proteggersi dagli attacchi nemici.

# Carte Verdi
Carte strategiche.
Non hanno come obiettivo principale quello di infliggere danni, ma quello di modificare le regole del turno.
Ad esempio:
ottenere Azioni aggiuntive
ridurre il costo delle carte
duplicare effetti
cercare carte nel mazzo
preparare combo future
Le carte verdi rappresentano il cuore strategico del gioco.

# Filosofia delle Carte
Una carta non viene valutata solamente per la sua forza individuale.
Ogni carta deve possedere un ruolo preciso all'interno di una possibile strategia.
Una carta può:
generare valore immediato
preparare una combo
abilitare una build
modificare le regole del turno
fungere da finisher
L'obiettivo del giocatore è trovare le migliori sinergie possibili tra le carte del proprio mazzo.

# Sistema di Tag
Ogni carta appartiene ad una categoria grafica (Rosso, Blu o Verde), ma possiede anche uno o più Tag.
I Tag rappresentano le meccaniche del gioco e permettono la creazione delle sinergie.
Esempi di Tag:
Attack
Shield
Combo
Rotation
Draw
Discard
Finisher
Action
Buff
Debuff
Critical
Le carte possono reagire ai Tag piuttosto che ai nomi delle singole carte.
Esempio:
"La prossima carta con il tag Attack costa 1 Azione in meno."
oppure
"Ogni volta che giochi una carta con il tag Shield ottieni 1 Azione."
Questo sistema permette di creare build ibride senza vincolare il giocatore ad una strategia unica.

# Filosofia delle Build
Le build non sono predefinite.
Nascono naturalmente dalla combinazione delle meccaniche presenti nel mazzo.
Una build può avere:
un Core (strategia principale)
uno o più Supporti (strategie secondarie)
Esempio:
Core:
Shield
Supporto:
Rotation
Supporto:
Action
Finisher:
Conversione dello Scudo in Danno
Le build devono poter essere combinate tra loro.
L'obiettivo è incentivare il giocatore a sperimentare strategie differenti ad ogni run.

# Progressione
Al termine di ogni combattimento il giocatore ottiene una ricompensa.
La ricompensa consiste nella possibilità di aggiungere nuove carte al mazzo.
Le statistiche del personaggio rimangono invece invariate fino al termine della run.

# Progressione Permanente
Al termine della run il giocatore ottiene Monete.
Le Monete possono essere utilizzate nello Shop per migliorare permanentemente il proprio personaggio.
Gli upgrade influenzeranno esclusivamente le run future.

# Obiettivo del Progetto
L'obiettivo di Deck Tower non è creare un semplice gioco di carte.
Il focus del progetto è offrire un sistema strategico in cui il giocatore costruisce, turno dopo turno, un motore capace di generare potenti combinazioni di carte.
La soddisfazione del gameplay deriva dalla scoperta di sinergie, dalla costruzione del mazzo e dalla pianificazione delle proprie mosse, rendendo ogni run diversa dalla precedente.


