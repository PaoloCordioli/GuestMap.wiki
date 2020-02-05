## DOCUMENTO DI SPECIFICA DEI REQUISITI SOFTWARE
1. Introduzione <br>
1.1 Propositi <br>
1.2 Obiettivi <br>
1.3 Riferimenti <br>
1.4 Panoramica <br>
1. Descrizione generale <br>
2.1 Funzionalità del prodotto <br>
2.2 Caratteristiche utente <br>
2.3 Vincoli generali <br>
2.4 Assunzioni e dipendenze <br>
1. Requisiti specifici <br>
3.1 Requisiti di interfaccia esterna <br>
&nbsp;&nbsp;&nbsp;&nbsp; 3.1.1 Interfaccia utente <br>
&nbsp;&nbsp;&nbsp;&nbsp; 3.1.2 Interfaccia hardware <br>
&nbsp;&nbsp;&nbsp;&nbsp; 3.1.3 Interfaccia software <br>
3.2 Requisiti funzionali <br>
&nbsp;&nbsp;&nbsp;&nbsp;3.2.1 Eliminazione di un messaggio <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br>
&nbsp;&nbsp;&nbsp;&nbsp;3.2.2 Aggiunta di un messaggio <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.1 Introduzione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.2 Input <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.3 Elaborazione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.4 Output <br>
3.3 Requisiti di prestazione <br>
3.4 Vincoli di progetto <br>

>### 1. Introduzione
>>**1.1 Propositi**
Il proposito di questo documento è quello di specificare i requisiti di una webapp “GuestMap” per facilitarne la realizzazione e la validazione. Questo documento è redatto seguendo le indicazioni contenute nel documento “IEEE Recommended Practice for Software Requirements Specifications” avente riferimento IEEE Std 830-1993.
 >>**1.2 Obiettivi**
 >>Realizzazione di una WebApp che consenta all’utente di usufruire dei seguenti servizi:
 >>1. l’utente deve poter visualizzare la mappa.
 >>2. l’utente deve poter accedere alle proprie coordinate GPS.
 >>3. l’utente deve poter lasciare un messaggio.
 >>4. l’utente deve poter leggere I messaggi già presenti.
>
>>**1.3 Definizioni, acronimi ed abbreviazioni**
Nessuno.
>
>>**1.4 Riferimenti**
Utilizzo della libreria “Leaflet”([https://react-leaflet.js.org/](https://react-leaflet.js.org/) ) e “Bootstrapt” ([https://getbootstrap.com/](https://getbootstrap.com/) ). <br>
>>**1.5 Panoramica**
La restante parte di questo documento contiene una descrizione dettagliata e approfondita delle funzionalità richieste dalla webapp “GuestMap” secondo gli obiettivi espressi al punto 1.2.
>### 2. Descrizione generale
>>**2.1 Prospettive del prodotto**
La webapp “GuestMap” non è parte e non deve integrarsi in alcun sistema software, essendo un sistema completamente autonomo.
>
>>**2.2 Funzionalità del prodotto**
>>La web app “GuestMap” deve:
>>- Far visualizzare la mappa all’utente.
>> - Accedere alle coordinate GPS dell’utente.
>> - consentire all’utente di creare messaggi.
>> - salvare I messaggi che l’utente lascia.
>
>>**2.3 Caratteristiche utente**
All’utente non è richiesta nessuna capacità particolare.
>
>>**2.4 Vincoli generali**
Nessuno.
>
>>**2.5 Assunzioni e dipendenze**
Nessuna dipendenza o assunzione.
>### 3. Requisiti specifici
>> **3.1 Requisiti di interfaccia esterna**
>>>**3.1.1 Interfaccia utente** <br>
La webapp “GuestMap” deve essere dotata di un’interfaccia amichevole,con visualizzazione della mappa,marker,pop-up e bottoni. <br>
**3.1.2 Interfaccia hardware** <br>
La webapp “GuestMap” non deve interfacciarsi con nessun sistema hardware. <br>
**3.1.3 Interfaccia software** 
La webapp “GuestMap” non deve interfacciarsi con nessun sistema software. <br>
**3.1.4 Interfaccia di comunicazione** 
La webapp “GuestMap” non richiede l’uso di una particolare interfaccia di comunicazione . <br>
>>***3.2 Requisiti funzionali*** 
>>>**3.2.1  Eliminazione di un messaggio** <br>
>>>>**3.2.1.1 Introduzione** 
>>>>Consentire all'utente di eliminare un messaggio. <br>
>>>>**3.2.1.2 Input** 
>>>>L'utente clicca sul pulsante per l'eliminazione. <br>
>>>>**3.2.1.3 Elaborazione** 
>>>>Il messaggio viene eliminato dalla mappa. <br>
>>>>**3.2.1.4 Output** 
>>>>Al momento del click sul pulsante di eliminazione l'utente non vedrà più il messaggio che voleva eliminare.
>>> 
>>>**3.2.2  Aggiunta di un messaggio**  <br>
>>>>**3.2.2.1 Introduzione** 
>>>>Consentire all'utente di aggiungere un messaggio. <br>
>>>>**3.2.2.2 Input** 
>>>>L'utente digita il messaggio e clicca sul pulsante per aggiungerlo. <br>
>>>>**3.2.2.3 Elaborazione** 
>>>>Il messaggio viene aggiunto sulla mappa. <br>
>>>>**3.2.2.4 Output** 
>>>>Al momento del click sul pulsante di aggiunta il messaggio sarà visibile sulla mappa.
> 
>>**3.3 Requisiti di prestazione** 
Non sono richiesti tempi di risposta particolarmente rapidi.<br>
>>**3.4 Vincoli di progetto** 
Nessuno.