

UniTn Finder è una web application di localizzazione dei professori e di altre figure chiave all’interno degli spazi dell’università degli studi di Trento.  L'applicazione è in fase di sviluppo dall’ottobre 2017.  Attualmente è stata rilasciata una prima release con funzionalità limitate.
Potete trovarla all'indirizzo: https://unitnfinder.herokuapp.com/
***

**L’idea**

L’idea dello sviluppo di un’applicazione che fornisca questo tipo di informazioni è nata a seguito della consultazione, sia in maniera diretta sia utilizzando un questionario online, di un campione di studenti aventi la necessità di contattare o localizzare una particolare figura all’interno dell’ente università per motivi di diversa natura.
L’applicazione è pensata per essere fruita principalmente dagli studenti, ma anche da tutti coloro che hanno bisogno di reperire informazioni come quelle che si pone come obiettivo di fornire questo strumento. 
***
**Come funziona**

Il funzionamento dell’app è basato su una chat interattiva user friendly.  L’utente chiede le informazioni di cui ha bisogno e riceve come risposta tutti i dati richiesti interagendo con il sistema.
***
**Caratteristiche**

L’obiettivo primario che si pone l’applicazione è quello di localizzare il professore all’interno delle strutture universitarie, sia in aula che in studio. 
Oltre a localizzare i professori l’app fornisce anche dati come indirizzo e-mail, numero di telefono, dipartimento di appartenenza ed eventuali altri dati messi a disposizione dai vari docenti. 
Inoltre è possibile ottenere i contatti di alcune figure chiave all’interno del polo universitario (esempio: responsabile per la didattica DISI). 
***

**Caratteristiche tecniche** 

La web application è in via di sviluppo e verrà realizzata con la seguente metodologia:
* Il front end consiste in una pagina HTML dinamica , in hosting su Heroku e organizzata come una chat con un bot, si utilizzano framework come Angular js, Bootstrap e Jquery; 
* Il back end verrà sviluppato in Node.js sfruttando il servizio di Heroku, la parte di database di MongoDB sarà invece affidata a Mongoose;
* Verranno usate API esterne messe a disposizione da Dialogflow per implementare una chat più realistica con il bot;
***

**Acceptance Strategy**

Hai mai chiesto un appuntamento ad un professore? Quante volte la risposta è stata: "mi trovi nel mio ufficio"?
Ma dove si trova il suo ufficio?? Con la nostra app puoi scoprirlo subito!! Grazie ad una mappa chiara e intuitiva avrai tutte le indicazioni necessarie.

Hai bisogno di ulteriori informazioni su un professore? Come la sua mail o il numero di telefono? Vuoi sapere che faccia ha un professore che conosci solo per nome e con cui devi parlare? La nostra app ti può dare tutte queste info senza che tu faccia alcuno sforzo.

Stai cercando urgentemente un professore e non è nel suo ufficio? Trova subito in che aula sta facendo lezione e risolvi i tuoi problemi in un attimo.

Hai mai avuto bisogno di parlare con il responsabile della didattica? O con il responsabile dei corsi?
Chi sono? Dove li trovo? Ti sei mai fatto queste domande? Hai mai perso mezza giornata per non scoprire nulla?
Allora la nostra app può risolvere i tuoi problemi in un attimo! Ricerca per ruolo e trova chi hai bisogno. 

Provala subito!
***

**Questionario**

Nel periodo dal 04-10-2017 al 17-10-2017 abbiamo somministrato un questionario tramite google form ad un campione di 83 persone, compresi alcuni professori e personale di segreteria.

La domanda era la seguente:

La nostra idea è quella di realizzare un'applicazione web che permetta agli studenti (ma non solo) di rintracciare professori o membri del personale dei quali si ha bisogno (es. il responsabile della didattica o qualcuno che svolge un particolare ruolo) all'interno delle strutture universitarie. La web application andrà fornire contatti, posizione dell'ufficio e molte altre informazioni utili. Vi sembra interessante? La usereste?
Alla fine del periodo di somministrazione abbiamo analizzato le risposte che ci sono state fornite.

![](https://lh6.googleusercontent.com/GLWYtALekiUrpKDaETkLB5BpyuIgpzCrToa8GqMPmJ9iJZghrgnwDMYBsbrFJaHQBRB_Pihk-b8t31W5gX2z=w1366-h636)

Nonostante la maggioranza degli intervistati trovasse la nostra idea molto utile, abbiamo deciso di andare più a fondo e chiedere la loro esperienza nella ricerca di una persona dell’università, che si tratti semplicemente di un professore per un colloquio oppure di una figura avente un ruolo chiave all’interno del dipartimento. Le risposte sono state quantomeno interessanti.

Abbiamo infatti scoperto che, molti di coloro che hanno trovato l’idea utile hanno anche avuto delle difficoltà all’interno di UniTn. Dai problemi più semplici come “dove posso trovare l’ufficio del professore a cui ho chiesto un colloquio?”, ai più complessi: “chi è il responsabile del mio corso di studi?”. Mentre la maggior parte di coloro che non hanno trovato utile la nostra applicazione non hanno per ora avuto problemi di questo genere.

Infine abbiamo aggiunto una sezione di suggerimenti e proposte nella quale abbiamo trovato l’indicazione di aggiungere ulteriori informazioni relative ai professori ricercati (es mappa e corsi) ed anche alcuni apprezzamenti supplementari alla nostra idea.

